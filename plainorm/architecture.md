# Current Plainorm architecture

Status: implemented behavior, unless explicitly identified as a research question.
The shared ambition belongs to the [Normcode-family blueprint](blueprint.md);
[current syntax](language.md) and the [Meta-one operational reference](reference/meta-one.md)
have separate roles. Nothing in the execution machinery alone establishes reliable
understanding, knowledge reuse, or transfer between speakers.

## Core: compile and execute

[`core/compiler.py`](../core/compiler.py) links declarations and plans into immutable
objects containing source locations. Names, roles, outputs, and definition cycles
are checked before execution. Linked call sites share the same compiled lemma
body. A plan is executed against a host-supplied vocabulary and primitive functions;
a planner or model is not required to execute authored source.

[`core/calculations.py`](../core/calculations.py) parses and evaluates the limited
pure expressions in `require` and `=` definitions. It is an internal part of the
language implementation, not a separate planning system.

[`core/runtime.py`](../core/runtime.py) walks linked statements. Each run has its own
bindings and trace. Lemma calls get local frames, subject blocks restore their
previous subject, and judgement results must be booleans. Only declared results
escape a lemma. Primitive implementations own world effects. A failure preserves
completed effects and diagnostic records; it is not a transaction rollback.

A host links definitions with `compile_definitions` or `compile_definition_set`,
compiles a plan with `compile_plan`, and invokes `run` with bindings, primitive
functions, and known subjects. Primitive functions receive the subject first and
role arguments by keyword. The [sample fixture](../tests/support/world.py) shows
this contract without a model. [`core/execution_record.py`](../core/execution_record.py)
records call identity, arguments, results, writers, timing, and model requests;
[`core/flow.py`](../core/flow.py) carries authorized control transfers.

## Packages and implementation boundaries

[`core/packages.py`](../core/packages.py) discovers and validates package manifests;
[`core/domain_loader.py`](../core/domain_loader.py) resolves public names and links
component declarations. The [package schema](../domains/README.md) is the authority
for manifest fields and path validation. Every language component has one
unconditional `declaration` entry and optional dependent extensions. `entry` names
the Python factory and is distinct from the language declaration.

Meta-one is one package under `domains/meta_one/`:

- `components/` owns the turn, channel, conversation, external events, prompts,
  settings, observation, and flow declarations and their implementations.
- `support/` contains shared Meta planning, assessment, configuration, and corpus logic.
- `ui/` presents the package and its Language Center.

The logical names `meta-turn`, `meta-channel`, etc. are independent of physical
Python paths. `meta-1` remains a package alias. The CLI and Canvas use the same
loader, and workspace settings remain in `.plainorm/integrate.json`.

[`external/`](../external) owns llama.cpp HTTP and executable-process adapters.
Meta chooses what to ask and how to interpret a reply. The adapters transport
requests and responses; the compiler and runtime do not generate plans.

## Meta: plan, admit, execute, review

Natural-language input enters through `accept chat` and `conduct turn`.
`formulate plan` retrieves eligible corpus examples, calls `think`, and fills
explicit slots. Supplied Plainorm enters through `accept plainorm` and proceeds
to admission without generating a plan first.

The receiver's grants are frozen for the turn. `execute plan` checks the proposed
operations, structure, and explicit constraints before invoking a checked plan.
Model intent review is optional; its default predicate passes, so admission is not
proof of semantic correctness. A failed check cannot execute the rejected plan.
The driver and submitted plans have different vocabularies and authority.

`perform plan` produces reports; `process reports` consumes them in order. After
pending delivery is exhausted, the progress assessor extracts requirements and
reviews actual reports. Bounded deterministic checks can veto a positive model
judgement. Outcomes include done, continue, ask, incomplete, and denied. A model
stop, valid syntax, or successful tool receipt does not independently prove the
original request was satisfied. Scripted tests can inject decisions and therefore
do not measure autonomous completion reliability.

The channel coordinator owns turn IDs, receiver snapshots, status, and continuation.
The conversation adapter owns public history and the pending clarification address.
The external-event adapter owns receipts for incoming source/events. Settings and
prompt components manage the same scoped configuration used by the turn host.
See [operating Meta-one](reference/meta-one.md) for commands and configuration.

## Model context in a turn

Planning, slot filling, assessment, and planned chat read a snapshot of the same turn context at the time of each call. The current input, receiver name and current intent accompany every view. A task with an explicit goal also carries that goal. Each primitive still supplies its own task inputs, such as the draft to fill or the evidence to assess. The default view includes the turn's prior decisions and reports, supplied conversation and external observations, and eligible chat messages. Other live turns are isolated. Each assessment sees the report just executed, and the following planner sees the assessment and its next intent.

A permitted plan can call `! modify context("progress")` to keep reports and decisions while omitting conversation history, or `! modify context("goal")` to omit both. The current message remains available on a resumed request. `! load context() -> context` reads the selected snapshot. `! modify context("default")` restores the full view. A selection lasts through subsequent rounds and addressed resumes of the same turn. A new turn starts with the default view. Selection changes the model's view and leaves stored evidence and receiver permissions intact.

The chat trace records selected views and actual adapter inputs. With local archiving enabled, each exchange is written to disk, including its source context. These archives can contain conversation text. Chat context overflow is visible as a model failure. A narrower view must be explicitly selected.

## Watch subscriptions

Meta-externals binds event programs from the admission snapshot. A controller can reach a subscribed operation without querying the channel. Only trusted controller runs receive the call watches. The ordered consumer in Meta-turn runs the selected delivery program on its own pending queue item.

In Meta-settings, `watch.enabled` on `meta-turn! report` and `meta-turn! reject plan` controls observation. Both default to true. These observers return evidence and publish grades for the trace. An alarm alone never blocks or revokes a receipt. The progress reviewer checks actual reports independently. Trusted notice provenance, plan authorization and the execution stall detector remain mandatory.

The same key on `meta-watch! corrective watch report` opts into task report correction. It defaults to false, including in workspaces with older observational settings. In `settle delivery`, an enabled policy and a positive rule alarm trigger the corrective lemma. It blocks an unpublished candidate or revokes a specific published receipt, then requests correction. Currently the supported rule is report length. Without a report observer, opted-in correction evaluates the rule locally before publication. With an observer and host option `deferred_audit=True`, `watch reporting grading` waits for confirmation of the originating receipt before grading. Settlement joins that same observer. Only successful `publish grade` calls generate Canvas alarms. The separate `corrective watch execution` supervisor owns timeouts and scoped takeover.

Workspace choices persist, channel changes last for the host session, and `hub.open_turn(..., watch_overrides={"meta-watch! corrective watch report": True})` opts in for one turn. Admission freezes these choices across later exchanges and timeout recovery. Generated plans cannot invoke watchers or publication primitives directly. Run `python3 -m experiments.probes.watch_modes` for a comparison with scripted continuations and a deliberately permissive reviewer.

Reproduce four permission refusals with `python3 -m experiments.probes.turn_triage --watch-matrix`. Use `--permission-pair` for a separate synchronized concurrency test. These experiments require no model.

## Rejection notices

The authored `reject plan` lemma takes the rejection decision. A retry returns control for replanning without a public notice. On a final refusal the lemma invokes `deliver notice`, which calls `report`, `register report` and `publish report` once. Its trusted output is restricted to the recorded rejection reason, even when the receiver cannot execute any proposed action. No planner or conversation model is invoked to explain the refusal. The original plan never enters execution.

Failed triage invokes `! reject plan` once. With the rejection subscription enabled, the runtime dispatches the [external fork](../domains/meta_one/components/externals/reject.plainorm) at this call site. Its first branch forwards the original operation exactly once. Only this branch's result escapes to the caller. The other branch runs `meta-watch! watch reject`. The fork records the triggering line, subscription snapshot, scheduled source and argument writers. With monitoring disabled there is no fork. Both receive the same compiled candidate and triage verdict. The watcher reads the failed condition through its recorded writer and publishes a `plan.structure`, `plan.authorization` or `plan.intent` grade with `phase="rejection"`. The source is the judgement call. No report, emitter or receipt is required. A retry can therefore have an alarm without a notice. These grades record the admission verdict and do not independently validate its semantics.

The external port binds subscriptions once per turn. When observation is on, task reports and rejection notices share the same [report event](../domains/meta_one/components/externals/report.plainorm). When watched, `accept report` and `watch reporting grading` are sibling calls. The event and candidate value both come from the same `report` invocation. When observation is off, task candidates can still use a private length check if correction is enabled. The ordered consumer dispatches the selected delivery program. Its `rejection.reason` grade checks the notice against the recorded reason and targets the report call. Task-specific length constraints do not apply. Use `--no-watch-notice-reports` (legacy spelling `--no-watch-rejections`) or the host option `watch_rejections=False` to skip notice monitoring. This notice-only override leaves both other policies unchanged. Canvas uses the explicit cause on a confirmed receipt to link user delivery to the admission grade. Historical report-based grades retain their original meaning.

Run `python3 -m experiments.probes.turn_triage --permission-pair` without a model to compare the two policies. The instrumented probe holds the notice branch before emission until the rejection grade is published. Its timing includes the rendezvous. Normal execution imposes no order between siblings.

The sink and the public reports carry `purpose="rejection"`. These notices are excluded from cumulative task reports, task evidence and automatic chat history sent to the model. Earlier confirmed task reports remain intact. A failed sink acknowledgement is a publication error and never triggers an automatic resend. A final permission refusal yields `denied`. A final structure or intent refusal yields `incomplete`. Run `python3 -m experiments.probes.turn_triage` for five recorded admissions.

## Evidence and evaluation

Reports, publication receipts, grades, and progress decisions have distinct IDs
and provenance. Trace records expose the exact executed source and model inputs.
A report can be withdrawn from the local active ledger while its earlier receipt
remains in history. An external action or delivered message cannot be erased by
rewinding a local trace. Packed display only collapses the view; it never skips
execution or recording.

`experiments/` owns independent task labels and evaluation. Normal runtime modules
do not import experiment runners. Canvas demonstrations live in `examples/demos/`.
Historical benchmarks and sealed traces remain evidence for their recorded source
versions, not for a changed implementation. See the [experiment protocol](../benchmarks/evolve/README.md).

## Benchmark before changing the representation

Measure compilation time (parsing and linking), peak memory, and execution time on an already compiled plan. Use a short inspection plan as the baseline, repeated calls to one lemma to measure sharing and frame costs, and a loop of cheap deterministic primitives to expose interpreter overhead. Consider a more compact format only if a measured cost matters to an intended workload. Compare any candidate on the same plans, fixtures, and inputs, checking that results and traces agree.

## Concurrent execution and interruption

The following details describe the installed protocol. Voice input and broader
cancellation proposals are kept [separately](proposals/concurrency.md).

## Implemented statement groups

The interpreter accepts `&[! read($x) -> a, ? ready($y) -> b]` and the multiline form below. Each branch is a single primitive, judgement or lemma call. Multiline calls are indented and comma separated. The first and last lines have matching indentation.

After intent approval, `execute plan` starts two branches in Plainorm.

```plainorm
&[
    ! perform plan(plan=$compiled) -> evidence,
    ! process reports($input) -> reviewed
]
! commit decision($reviewed, $evidence) -> decision
```

Execution returns its last candidate and can finish before review. The consumer lemma loops with `* ? next report()`, settles each candidate in emission order, and handles normal completion without a report. Each settlement is provisional. The external port snapshots `watch.enabled` on `meta-turn! perform plan` at admission. When enabled (the default), the runtime appends the [external branch](../domains/meta_one/components/externals/execution.plainorm) to this group after validating the parallel effects. Disabling it leaves both authored branches intact. A permanently blocked call can then wait indefinitely.

The trace preserves the authored group, the subscription in `branch_watch`, the optional branch source in `scheduled_plan`, and each branch interval. At `joined_at_ms` all branches have returned. `commit decision` verifies the group and writers, then selects the consumer's `$reviewed` unless an authorized takeover replaced the producer. `decision_join` identifies the group and `returns.writer` identifies the chosen call. A failed group skips the commit. Run `python3 -m experiments.probes.execution_watch` to compare the same external plan with a fast or delayed read under both subscription settings.

### Scope of a flow override

An override changes which plan runs next at a particular point in the execution. A normal join has no replacement plan. Archived calls named `override decision` performed the same result commit as `commit decision`. Their recorded source remains unchanged.

The draft operation `override(replacement)` selects source before execution. The active operation `override flow(target, replacement)` transfers execution at a live call. The [Meta-flow subdomain](../domains/meta_one/components/flow/declaration.plainorm) defines two lemmas. `corrective watch execution` waits for the stall detector and selects a scoped takeover. `route decision` handles replan, resume, request next plan or wait. Neither is granted to generated plans.

The default scope is `perform plan`. Configure `--timeout-scope "execute plan"` or pass `timeout_scope` to the turn host to change it. Both paths use the current round, even with a one-round budget. The host resolves the target relative to the execution supervisor and verifies the live group, owning caller, timeout signal and output contract. Recovery receives a copy of the timeout signal. A bounded recovery grant also permits the installed `recover remainder` lemma when the fixture explicitly declares a retryable, independent read. The read must be the outstanding penultimate call with its result passed directly to the final report. The old worker must release execution within one idle interval capped at one second. Without a live planner, an eligible read and a released worker, the fallback is diagnosis. A retry cannot recursively replan another retry. Generated plans cannot request takeover. User-defined targets and effects require separate authorization and are outside this implementation.

For `perform plan`, the targeted call runs the replacement and returns the replacement result. After the join, the commit verifies the transfer and adopts the producer's replacement result. For `execute plan`, the interpreter unwinds the old parallel group. Branch runners exit without merging bindings or running the original commit. The enclosing invocation executes the replacement body and returns its decision to its own caller. A missing grant, invalid output contract or conflicting transfer fails closed.

The recovery frame retains the original input, confirmed receipts and progress ledger. If the first review omitted a pending item, the unreported read supplies a new ledger entry and its recorded arguments. This inference comes from the admitted plan. It does not imply the model correctly understood every requirement. The new planner sees only the read and report operations. `? preserves remainder` verifies the action, resolved arguments and data dependency, excluding duplicate deliveries. The normal permission, intent, per-report and progress checks still apply. The nested execution shares the original round clock, call IDs, receipt registry and delivery sink. Its checked proposal uses a separate handle. Run `python3 -m experiments.probes.report_reconnect` to record a transient failure with each scope. The first read waits for cancellation. The second calls the live settings fixture.

The override call records `takeover` with round-local detector, requester, group and target IDs, retained receipt IDs and replacement source. The target records `replaced_by` and the output writer. Unwound scopes record `unwound_by` and outstanding external calls record `discarded_by`. A cancelled group has a drain time and no successful join timestamp. Confirmed publications survive either path. Revocation is a separate action.

### Report events

The installed report event program runs once per successful candidate emission within the active execution. The producer supplies the round, report call index and emission number. The local external port validates the event and returns the candidate value. The port is unavailable to submitted plans. It opens no new turn or network connection.

```plainorm
&[
    meta-externals! accept report($event) -> evidence,
    meta-watch! watch reporting grading($input, $candidate) -> grade_id
]
```

The external port selects the event and delivery programs from the turn policy once at link time. The emission records the entry source and selected delivery handler. No setting is polled for each report. Ordered consumption invokes `meta-turn! dispatch delivery`, which runs the bound Plainorm program and records the triggering call and source. Without correction, the program invokes settlement directly. The corrective program handles a length alarm before delivery or an outstanding alarm after publication. An external reference grade is always observer-only.

The consumer reads `received evidence` and `received check` and passes both to `settle delivery`. Each read points to its original writer in the event program. An execution with no candidate skips the event program and can still invoke `check finished` to handle a tool continuation or an incomplete response. A blocked candidate goes directly to correction.

For a publishable candidate, `settle delivery` registers the receipt first. The same two branches settle each receipt.

```plainorm
! register report($evidence) -> receipt
&[
    ! check finished(input=$input, evidence=$evidence) -> decision,
    ! publish report($receipt) -> published
]
if ? audit deferred($check):
    ! join report watch($receipt) -> grade_id
```

The first and later emissions all submit the same event program. With monitoring on, the first branch admits the specific event and releases the producer. Its sibling receives the original candidate from the same source call and publishes a grade. Neither branch takes an input from its sibling. For a deferred grade, the observer waits for confirmation of its own receipt. Settlement proceeds as soon as the event is accepted and the deferred check is ready. It joins the same observer before applying correction. A failed publication releases the waiter without confirming a receipt. With monitoring off, the program wakes the producer and evaluates a local rule only if correction is enabled. Only the independent, opt-in corrective watch can block or revoke a task report on an alarm. A final emission has no work left to resume. Explicitly safe actions such as local assignment and registered reads may run during grading. Writes, unclassified steps and further reports wait for admission and collection. A blocked candidate prevents further effects.

Collection snapshots the active receipts and releases the producer while the model reviews the snapshot. The next emission can start grading immediately. Its registration and ledger changes wait for the preceding settlement. The host drains outstanding events before returning the final decision.

Each event group and external entry has the emitting report as its trace parent. Subsequent plan actions record that report's call index in `continued_from`. Canvas compares their round-clock intervals with the watcher and shows the first overlapping action. The separate `report_overlap` field measures the previous completion check against the new watcher. Either intersection can be empty.

The report consumer waits on a condition for an emission, execution end or failure. Only subscribed executions start a supervisor. Each report triggers its own external event. The independent `? execution stalled()` judgement waits on producer progress. The existing `report_timeout` option (CLI `--report-timeout`, default 30 seconds) bounds inactivity while execution can advance. A completed primitive resets the clock. A candidate awaiting collection pauses the clock. Collection restarts it even while cumulative assessment is still in progress. Producer completion stops it. On expiry the detector records `detected_at_ms` and fences the producer immediately. The supervisor waits for in-flight settlement before choosing and invoking the replacement. Receipt IDs are captured after the consumer drains. The trace therefore distinguishes detection, receipt settlement and takeover. Grading, publication and assessment have separate latency and require their own adapter deadlines. Timeout fences subsequent Plainorm steps and receipts, seals the old record and retains confirmed publications. An in-flight callback can keep running and hold the session lock. Its effects cannot be undone. The installed override runs the scoped replacement in the same round. It records outstanding calls, prior receipts and the deadline, then yields incomplete. Only explicitly retryable reads can repeat. Run `python3 -m experiments.probes.report_stream` with the local 0.5B server to record consecutive reports, a controlled stall at each scope and a synchronized concurrency probe. The probe requires a real assignment and the first grader to reach a barrier together. Its intervals include synchronization and cannot measure speed.

Each child receives a private copy of the starting variable scope and inherits the subject and host context. Output bindings merge only on success, keeping the exact child writer identities. Duplicate output names and sibling input dependencies fail compilation. The host supplies `parallel_effects` as an operation-to-resource mapping. An explicit None permits concurrent use. A named exclusive resource may be used in only one sibling. Unclassified effects fail before execution. A lemma inherits its leaves' effects unless the host provides an explicit contract for the whole operation. The runtime defaults to two nested groups. The trusted turn driver allows three to include parallel settlement inside the supervisor. Meta reserves its internal turn grants for authored control flow. Mounted prompt and settings reads can also run in parallel.

Groups contain 2–8 calls, with a maximum runtime depth of two groups. One branch uses the caller thread and the rest use worker threads. The host waits for all started calls, including on failure. Callbacks must provide their own timeouts. External effects survive failed joins. The flat primitive trace lists siblings in source order. The detailed trace includes call IDs, branch numbers, relative times, common wall-clock overlap, and join status. Overlap includes waiting and is not a speedup measurement.

## Chat admission during execution

The web composer and external event form both run `meta-externals! accept chat($source, $event_id, $input) -> receipt`. The coordinator reserves the turn and pins the conversation receiver. Input is data. A new request has no inferred goal at admission. A repeated event returns the same receipt. Conflicting content is rejected. The CLI waits for the reply. The web composer releases after admission and displays active inputs. At most eight exchanges can be in flight in one conversation.

An eligible interruption addresses the running turn and exchange. The external call runs on the same clock and receives its own call index. Admission leaves the turn running. The receipt records the event ID and identifies the turn receiving the input. Repeated event IDs resolve to the same receipt. After yield or with `/new`, ordinary admission rules apply.

During a single eligible planning or reply call, the listener reserves the checkpoint and waits for the external ingress program to return the receipt. The original call records the receipt reference and time. The [installed arbitration plan](../domains/meta_one/components/turn/arbitrate.plainorm) then runs inside that execution.

```plainorm
&[
    ! await think($current) -> settled,
    meta-conversation! handle interruption($incoming, $context, $scope) -> override
]
```

The first branch joins the original model invocation by call ID. The second prepares the new message and calls the model with the public context snapshot. A replacement requires a replacement verdict and a nonempty quote from the incoming text. Quotation verifies provenance only. Uncertainty or a failed model review preserves the old reply. If no takeover is requested, the two branches join before reporting. The [second branch](../domains/meta_one/components/conversation/interruption.plainorm) evaluates the judgement and calls override flow inside its conditional. This primitive fences the old producer, releases the wait on the first branch and discards uncommitted bindings. The provider may continue computing. Its late response cannot reach the interpreter or publish a report. After the two branch runners exit, the interpreter replaces the active root body with `formulate plan($incoming)` followed by `execute plan($incoming, $draft)`. The old producer and supervisor drain first. The replacement uses the same turn, exchange, driver, receiver, publication registry, round budget and call index sequence. The old proposal stays on the triggering call. The new proposal receives a distinct handle and goes through normal triage. The interrupted draft is never added to public history. Committed reports survive. Both chat events resolve to the same result and one archive.

If the old plan is kept, the queued input receives a separate execution after the predecessor settles. Its ingress includes the original receipt and the later delivery address. Use the result's address to locate that execution. A message admitted before a clarification cannot implicitly answer that clarification.

Outside a single eligible think, inputs queue in order using `prepare next`. Concurrent calls, recovery, and completed effects are protected. A timeout or failure may preempt arbitration. The scheduler cannot force an adapter to return. Trusted hosts can still request either explicit policy. Run `python3 -m experiments.probes.auto_interruption` for live inference. Use `--delay-ms 400` to withhold the first response at the adapter after model generation. The probe records that delay separately. The trace stores the arbitration source, receipt, binding references, trigger and replacement source. It distinguishes the time the port closed, the first replacement call, and the provider return if observed by archive time. The scheduler and port implementation are host primitives. The probe checks source correspondence for the executed calls of this scenario only.

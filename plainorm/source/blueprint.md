# Normcode family blueprint · Plainorm 朴诺

Research and design blueprint shared by Normcode, Simnorm (approximately 2.0),
and Plainorm (approximately 3.0). These are design generations. Examples below
illustrate the ambition; [Language](language.md) and [Architecture](architecture.md)
define current support, and the [experiment ledger](../benchmarks/evolve/ledger.md)
records the available evidence.

The six chapters follow one line of inquiry: why this medium is needed, how its
language works, how people and speakers act through it, how understanding grows,
how it travels, and how those claims can be tested.

- [1 Shared purpose and lineage](#1-shared-purpose-and-lineage)
- [2 Language foundations](#2-language-foundations)
- [3 Acting with people](#3-acting-with-people)
- [4 Knowledge accumulation and improvement](#4-knowledge-accumulation-and-improvement)
- [5 Cooperation and transmission](#5-cooperation-and-transmission)
- [6 Evidence, open questions, and development](#6-evidence-open-questions-and-development)
- [Appendix A Design provenance](#appendix-a-design-provenance)

## 1 Shared purpose and lineage

This chapter states the common ambition and locates Plainorm within the Normcode series.

### 1.1 Purpose

Plainorm is proposed as a shared, extensible language of thought and action—a new medium of reflection in which different forms of intelligence can exercise, develop, and transmit practical understanding. In this medium, intelligences reflect problems and solutions in expressions, act through uttering those expressions, and crystallize knowledge from their consequences.

Unlike natural languages, Plainorm does not yet have an established human practice. Its potential as a medium of reflection remains to be developed and tested through use.

### 1.2 One blueprint, successive generations

Normcode, Simnorm, and Plainorm belong to the same Normcode language series and
pursue the same blueprint: an expressive medium through which intelligences can
act, examine results, develop practical understanding, and transmit it to others.
They are successive approaches to that ambition, not three unrelated blueprints.

The project author's current positioning is Normcode as the original generation,
Simnorm as approximately **Normcode 2.0**, and Plainorm as approximately
**Normcode 3.0**. These numbers describe design generations, not package release
versions, compatibility guarantees, or measured capability improvements.

This repository develops the Plainorm generation independently. Its syntax and
implementation can change while the shared research questions remain. Examples
in this blueprint illustrate the design ambition; the [current language reference](language.md)
and [architecture](architecture.md) identify what this repository implements.
The [experiment ledger](../benchmarks/evolve/ledger.md) records the available evidence.

## 2 Language foundations

This chapter connects expression, the speaker that uses it, and the shared structures that make domain work possible.

### 2.1 Expression as action

#### 2.1.1 The Lean inspiration

The inherited Simnorm blueprint asks whether expression and transformation can be joined for practical work in a way inspired by formal mathematical languages such as Lean. The ambition is that working in the language participates in solving the problem. A solution is something one can express and put into operation within the medium.

For Plainorm, the relevant space includes the state of a job and its world: a repository and a requested repair, a simulated vehicle and an inspection objective, or a collection of evidence and a question to resolve. An operation can change the external world, the speaker's available understanding, or the expression of what to do next.

The analogy does not supply mathematical guarantees for physical or software tasks. A well-formed expression may perform a mistaken repair. A sensor may miss an object. A test may cover too little. Execution and observed consequences determine practical success; syntactic validity alone cannot establish it.

#### 2.1.2 Connection to reflection

This project is a practical continuation inspired by the author's account in [Chapter 2, “The specular self-image and the experience of reflection,” of *What It Means for Us to Entitle AI Superintelligence*](https://geoguansin.github.io/entitle-ai-superintelligence/en/02-the-experience-of-reflection.html). The chapter examines how a subject experiences applying intelligence through a medium that brings the activity, expectations, possibilities for action, and their transformation together. Its account extends beyond mirrors to activities such as programming.

Plainorm takes an engineering direction from that account: provide an expressive medium connecting the problem as understood, the desired change, available operations, and feedback from acting. This is a design interpretation, not an identification of runtime state with experienced self-image.

The chapter distinguishes an impression of intelligence from evidence of actual ability and leaves AI subjective experience unsettled. Plainorm likewise requires no claim about AI consciousness. Its research remains self-contained: define executable expressions, observe their consequences, and test whether they improve coordination, task performance, and reuse. The philosophical connection motivates the design; it does not substitute for its evaluation.

#### 2.1.3 Practical understanding

The project asks whether an expressive medium can make practical understanding more available: easier to exercise in a particular situation, to examine when something goes wrong, to develop through experience, and to take up from another intelligence. A coding agent, a vision system, a planner, and a person may contribute different abilities. The language should let those abilities participate in intelligible work without requiring that every participant become the same kind of intelligence.

The agentic harness, human participation, recursive self-improvement, and cooperation among speakers follow from this ambition. They are ways the medium may work. Installing those capabilities is not by itself evidence that the medium improves practical understanding.

#### 2.1.4 What an utterance does

An utterance here is an executable expression put into operation by a speaker. It need not be vocal speech. A primitive's agency comes from the function to which its fixture binds it. Merely writing a verb name does not create the ability it names.

For example:

```plainorm
! read file(path="app.py") -> source
! think(input=["Identify where saving and display updates are ordered", $source]) -> analysis
```

The first operation obtains material from the world. The second contributes an interpretation through an intelligence-bearing operation. That interpretation becomes available to subsequent work, but it is not automatically established as fact. Another expression may inspect a test or run an experiment to examine it.

Generating a proposed plan is also an operation, with a result that changes what the speaker can do next. It is distinct from executing that plan: a proposed file edit has not yet changed the file. The language must preserve that distinction while giving both acts an explicit form.

#### 2.1.5 Plan, execution, and trace

The expression identifies the intended operations before execution. The runtime executes those operations, with their declared arguments and control structure. Results, bindings, observations, and errors attach to their particular executions afterward.

A loop may execute the same written step several times. A lemma may expand into other steps. A repair may produce a new plan. These events need identities that distinguish a written node from a particular execution, connect expansions to their callers, and let an evaluator identify exactly which event it is discussing.

The trace is therefore an expression enriched by execution evidence. Text, syntax trees, and stored records may be different representations, but their relationships must remain recoverable. An explanation added afterward must not silently substitute a different plan for the one that actually ran.

For example, when `meta-settings! get setting(primitive=$primitive, key=$mode_key) -> mode` runs, its trace entry retains the written line alongside the resolved key `retrieval.mode` and the value bound to `$mode`. The following `report` has its own invocation with that value as input. The enclosing turn then runs `check finished`. A continuation starts a new planning round. In a recorded exchange, the round and call index identify an invocation, and its parent index leads back to the caller even when two callers share a compiled lemma body.

### 2.2 Speaker, form, and agency

Three questions organize the design.

**Speaker:** who participates in the language, and what makes one participant distinct from another?

**Form:** what can be expressed, how are expressions composed, and what must different domain vocabularies share?

**Agency:** what happens when an expression is uttered, what world or state is transformed, and how can its consequences be judged?

These questions belong together. A notation without a functioning speaker cannot perform work. A collection of capabilities without shared form cannot reliably communicate expressions. Execution without a connection to its consequences cannot support the intended evaluation and improvement.

#### 2.2.1 A speaker and its fixture

A speaker combines sources of intelligence with fixtures that make its expressions meaningful and executable. Sources may include language models, vision systems, search algorithms, scripts, planners, or embodied controllers. A fixture provides the grammar interface, registered operations, state, world connections, and execution records through which those capabilities participate.

Several intelligence components can contribute to one speaker. A simulated inspector might use a language model to interpret the request, a vision system to inspect images, and a path planner to move a vehicle. If these share one fixture instance and reference space, they are one speaker for this design.

Several speakers have distinct execution contexts and exchange work. Counting models or mounted domains is not enough to establish that there are multiple agents.

#### 2.2.2 Connecting intelligence sources

A fixture can call an intelligence component from an expression, or accept structured output from a component and turn it into a proposed expression. In the first direction, an operation such as `! classify(...)` invokes a vision model and binds its result. In the second, a planning model proposes work that must be parsed and checked before execution. The same component can participate in both directions.

The adapter between a component and a fixture must preserve what is known: inputs, output, errors, and relevant observations. It must distinguish a model's account of a world from observations obtained through the world connection. A model saying that a command succeeded cannot replace the command's recorded outcome.

This is the architectural role occupied by normsdk in the Simnorm design. Plainorm needs a corresponding integration boundary, without assuming that the old implementation has been copied. Translating an external agent's records into Plainorm for analysis may be useful, but it must remain distinguishable from that agent having actually planned and executed through Plainorm. A reconstructed trace cannot establish native language use by itself.

### 2.3 Form and the language family

Plainorm retains four foundations from Simnorm. **C** combines expressions through order, conditions, and loops. **Q** judges. **V** acts. **O** carries values, roles, names, and references.

The structure is explicit, while domain vocabulary can borrow readable words. A name such as `observe` suggests its purpose, but its registered implementation determines what it does. The language is quasi-formal: enough structure to parse, execute, compare, and evaluate expressions without requiring an axiomatic account of every practical object.

The structural notation uses `!`, `?`, `*`, `if`, `&`, `@`, and `:=`. `%[domains]` identifies explicit primitive membership, and `@ $subject:` grounds a block in a subject. Natural-language words supply the vocabulary, while a small set of readable controls such as `break`, `next round`, and `not` remains. Plainorm uses one canonical spelling for each construct; compactness is a design choice whose effects on comprehension and generation reliability still need testing.

#### 2.3.1 Borrowing from natural languages

Plainorm can borrow its vocabulary from Chinese, English, or other natural languages. The borrowed words bring familiar meanings and ways of understanding an activity. A Chinese-speaking participant can recognize what `读文件`, `观察`, or `超过` calls for without first replacing those concepts with English labels. The words contribute to the medium's intelligibility; they are not merely decorative names.

For example, the intended multilingual form allows these corresponding expressions:

```plainorm
! read file(path="app.py") -> content
? exceed(target=$round, threshold="2") -> over_budget
```

```plainorm-extension
! 读文件(路径="app.py") -> 内容
? 超过(目标=$轮次, 阈值="2") -> 超出预算
```

The vocabulary changes while the imperative and judgement markers, argument roles, reference structure, and output bindings keep the same form. Definitions and domain membership can likewise be expressed with borrowed vocabulary:

```plainorm-extension
读文件(路径) -> 内容 := %[编码]
概述文件(路径) -> 摘要 :=
    ! 读文件(路径=$路径) -> 内容
    元! 思考(输入=["概述这个文件", $内容]) -> 摘要
```

These are illustrative multilingual extensions. Fixtures must supply the `编码` and `元` domains and their operations. The definition belongs to `编码` and explicitly calls `思考` in `元`. The current syntax proposal retains the source English identifier rules as an initial compatibility profile; Unicode identifiers and their validation still need specification. English is not a requirement of the broader blueprint.

Borrowing meaning does not make unrestricted natural-language prose executable. The structure identifies which operation is invoked, which values fill its roles, and how work continues. A fixture gives the operation its concrete agency. Primitives can have context-sensitive, domain-specific meanings without requiring a complete formalization of ordinary language.

Nor does translation alone establish implementation equivalence. If `读文件` and `read file` expose the same primitive, their operation identity and role mapping must be declared. If they name different operations, similar wording must not conceal that difference. A Chinese domain ID is not automatically an alias for an English one. This lets vocabularies grow from different linguistic practices while preserving interpretable execution and communication.

#### 2.3.2 Imperatives and judgements

```plainorm
! read file(path="app.py") -> content
? is(target=$route, proposition="achieved") -> finished

if $finished:
    ! send(content="The requested work is complete")
```

`!` introduces an imperative and `?` introduces a judgement. Their distinction concerns their role in the language. An imperative may return a boolean; that alone does not make it a Q expression. Conversely, using a judgement to choose a branch does not make the judgement itself a world-changing command.

The inherited `is` judgement compares normalized first words. It is not general equality. The syntax proposal preserves that specific behavior for compatibility rather than hiding it behind `==`. Future qualifiers need explicit definitions and implementation contracts.

A condition can invoke a judgement directly:

```plainorm
if ? exceed(target=$round, threshold="2"):
    ! send(content="The attempt budget has been reached")
```

This example illustrates conditional expression, not a complete policy for stopping work. Such a policy also needs a control or a terminating operation.

Multiple checks can guard one block. Assuming `$finished` and `$verified` are bound flags:

```plainorm
if $finished & $verified:
    ! send(content="The result has been verified")

if not $finished:
    ! send(content="Further work is needed")
```

`&` between conditions denotes short-circuit conjunction in the proposal. Statement-position `&[...]` runs concurrent calls with an implicit join. `[...]` groups values. Loop controls use the same condition keyword, for example `break if $finished`, without a block colon.

#### 2.3.3 Values and references

```plainorm
! think(input=["Explain the failed check", $test_result, $source]) -> explanation
```

The text is a literal; the other two values are references. Their content and origin matter. `test_result` should refer to an actual observation, not to a sentence asserting that testing occurred.

A shared spelling is not a shared referent. Two speakers may both have a value named `source` while referring to different repositories. Transmission must carry enough context to resolve that difference. The language's reference forms provide a place to express such relations; they do not solve identity across worlds merely by naming something.

#### 2.3.4 Definitions and primitives

The proposed definition forms are:

```plainorm-definition
read file(path) -> content := %[coding]
think(input) -> output := %[meta]
? is(target, proposition) := %[meta]
```

An empty right-hand side is also a primitive declaration, inheriting the package's default domain:

```plainorm-definition
wait() :=
```

The owning fixture must supply a matching implementation. A declaration cannot create an ability by itself. A derived imperative instead has an indented body:

```plainorm-definition
summarize file(path) -> summary :=
    ! read file(path=$path) -> content
    meta! think(input=["Summarize the file", $content]) -> summary
```

Calling the named expression reuses its structure:

```plainorm
coding! summarize file(path="app.py") -> overview
```

A lemma is a reusable named expression. The word does not certify a mathematical proof of task success. Naming an expression and establishing its usefulness are separate acts.

#### 2.3.5 Domains and shared vocabulary

```plainorm-definition
observe(target) -> observation := %[sensing, drone, robotics]
sensing? visible(target) := %[sensing, drone, robotics]
```

Each declaration defines one primitive in `sensing` and exposes that same identity in several domains. Any listed mounted domain can expose it. The declarations do not request repeated executions or select between different implementations. `%[...]` is the primitive declaration marker; an empty right-hand side remains the short form for membership in the defining domain alone.

A domain adds vocabulary and its connection to a world. Coding and flight can share the same expression structures while using different actions and judgements. Adding a domain does not require founding a second control language. Several domains can be mounted for one speaker, and several speakers can use the same domain.

Membership defines a language interface. Fixtures still supply resources, world state, lifecycle behavior, and implementations. Shared operations need stable identities; conflicting implementations cannot be resolved just by loading one last.

Optional prefixes let a speaker choose explicitly between domains:

```plainorm
simulation! move(target=$position)
robot! move(target=$position)
```

These are alternative selections, not a suggestion to perform both actions. Their matching names need not mean the same operation or affect the same world. A top-level `! move(...)` is valid only when it resolves to one available operation identity. Conflicting bindings within the same domain are rejected; distinct bindings in different domains can coexist and be selected explicitly.

A lemma has a defining domain too. In `coding! summarize file`, the unqualified `! read file` refers to the definition's `coding` vocabulary, while `meta! think` crosses domains explicitly. The caller's domain cannot silently rebind the body. Domain prefixes identify which operation or judgement is intended; substantive disagreement between their results still needs evidence and interpretation.

#### 2.3.6 Subjects and the agency of a particular entity

Domain selection tells us which operation is intended. Subject grounding tells us whose situation or agency the expression concerns. An object passed as an argument can be different from both:

```plainorm
@ $drone:
    simulation! move(target=$waypoint)
    simulation! observe(target=$building) -> observation
```

The subject is the drone, the operations belong to simulation, and the building is the object observed. Subject references must be bound to entities or execution contexts the fixtures recognize. A subject block does not turn an arbitrary value into an agent.

Nested blocks temporarily select another subject and restore the enclosing one on exit. A lemma keeps its defining domain while inheriting the active subject: the same inspection expression can be used through different simulated drones without changing the meaning of its operation names. The fixture checks compatibility before executing, and the resulting evidence identifies which subject participated.

Subject grounding does not itself create a new speaker or send a message. One speaker can control several simulated entities. Delegation to another speaker remains an explicit protocol with its own execution context and responsibility. The [syntax proposal](archive/language-proposal.md#13-subjects-and-grounding) specifies defaults, restoration on failure, suspension, and resumption.

#### 2.3.7 Who extends the language

Founding a domain means defining its vocabulary, supplying implementations, and establishing how its operations participate in the common structures. A speaker composing a plan can use the vocabulary available to it; inventing a plausible verb name does not silently extend that vocabulary.

An architect or an authorized improvement process can propose a new definition. It becomes available through explicit loading and validation, with an identifiable version. Changes to the shared grammar require their own compatibility decisions. These rules let a language grow while retaining the ability to say what a particular speaker could understand and do at a particular time.

Framework authors contribute natural-language guidance. Knowledge accumulation contributes candidate expressions. Evaluation contributes evidence for retaining or revising them. These are different ways of developing the medium, and their effects should not be confused with changing a primitive's implementation.

The [current language reference](language.md) describes executable syntax. The [archived language proposal](archive/language-proposal.md) preserves the broader notation design, legacy comparisons, and migration discussion. All blueprint code is illustrative proposed Plainorm. Its domain operations require fixtures that remain to be built; references supplied by the surrounding situation are stated in the accompanying prose. Extension ideas are identified separately.

## 3 Acting with people

This chapter follows one speaker through planning, execution, feedback, and human participation. The coding repair is a worked case of that process.

### 3.1 The agentic harness in the language

The meta fixture organizes how a speaker receives a purpose, forms the next expression, executes it, and decides how to continue. It should be possible to inspect this organization in the same language as domain work.

A conceptual set of interfaces is:

```plainorm-definition
read request(message) -> goal := %[meta]
formulate plan(goal, feedback?) -> plan := %[meta]
structure check(plan) -> verdict, problems := %[meta]
continue(next) -> result := %[meta]
assess progress(goal, evidence) -> route, explanation := %[meta]
```

These interfaces explain roles; they are not a claim that the current repository implements them. `read request` establishes a usable account of the purpose and constraints. `formulate plan` proposes a plan. `structure check` checks its language structure and declared interfaces. `continue` executes it. `assess progress` considers the result in relation to the goal.

A model may contribute to interpretation, composition, or an open-ended assessment. The runtime remains responsible for declared control flow, binding, budgets, execution identities, and error handling. A progress statement must not override recorded evidence merely because it says the work is done.

#### 3.1.1 Refining a plan before executing it

Assume `$goal` is already established, and the preceding interfaces are available:

```plainorm
* with feedback:
    ! formulate plan(goal=$goal, feedback=$feedback) -> plan
    ! structure check(plan=$plan) -> verdict, problems
    ? is(target=$verdict, proposition="ok") -> valid
    break if $valid
    break if ? exceed(target=$round, threshold="2")
    next round(feedback=$problems)

if $valid:
    ! continue(next=$plan) -> result

if not $valid:
    ! send(content=$problems)
    ! wait()
```

The loop refines a proposed expression; it does not execute a structurally rejected one. Because the budget check follows proposal and checking, this particular expression allows a third attempt. It makes the stopping rule visible rather than relying on an unspecified number of retries inside a model call.

A structural check cannot establish that a plan solves the task. The world must still answer when the accepted plan runs.

#### 3.1.2 Inner loops and further thought

An inner loop continues an expression that is already written. An enumerated loop can inspect several files:

```plainorm
* file in ["app.py", "storage.py"]:
    ! read file(path=$file) -> content
    ! think(input=["Locate saving behavior", $content]) -> notes
```

Each execution needs its own trace record; the final `notes` binding alone is not a collection of all results.

An open loop begins with `*:` or `* with name:`. It runs one round and stops on normal completion unless `next round` or `skip round` advances it. These two controls currently preserve separate legacy kinds even though the source interpreter advances immediately for both.

Sometimes observations require a newly composed expression rather than another iteration of the old one. The outer harness can ask `formulate plan` for that expression with updated evidence. Its progress should remain connected to the same goal and the work already performed. Replanning must not automatically repeat completed side effects.

### 3.2 Worked case of a coding repair

Consider a program in which pressing Save leaves an old value on the screen. The task initially appears as a discrepancy between what is happening and what ought to happen. Investigation may turn it into a more specific problem: the display reads the value before persistence completes. That understanding suggests a change, a way of testing it, and circumstances under which the explanation could be wrong.

Plainorm should let the speaker work through these changing expressions of the problem. Its purpose is larger than recording the final instruction to edit a file. An inspection, a hypothesis, an experiment, and a revised course of action can all participate in the activity. The resulting record should make it possible to distinguish discovering a cause from guessing a patch, and completing an edit from resolving the fault.

The medium is useful if an intelligence can do something with this understanding: pursue a check, revise an interpretation, communicate the relevant relation to another speaker, or reuse it when an analogous problem appears. Repeating a correct-sounding explanation is not sufficient evidence of that use.

In this repair, the purpose is to make the displayed value reflect a completed save without breaking existing behavior. The public acceptance conditions should be established before changes: reproduce the stale display, verify the corrected sequence, and check relevant unaffected behavior.

Suppose a coding fixture provides these illustrative interfaces:

```plainorm-definition
inspect save(path) -> diagnosis := %[coding]
propose repair(diagnosis, feedback?) -> patch := %[coding]
apply patch(patch) -> change := %[coding]
run checks(path) -> status, evidence := %[coding]
```

`inspect save` and `propose repair` may use models or other analysis tools. `apply patch` changes the workspace. `run checks` obtains results from the test environment. For this example, completed checks return `pass` or `fail` as status; failure to launch the checks is an execution error. This distinction allows a failed test to become usable feedback rather than aborting the chain as an infrastructure failure.

The following plan is illustrative, assuming the path is known and these interfaces are mounted:

```plainorm
! run checks(path="app.py") -> status, evidence
? is(target=$status, proposition="pass") -> passed

if not $passed:
    * with feedback:
        ! inspect save(path="app.py") -> diagnosis
        ! propose repair(diagnosis=$diagnosis, feedback=$feedback) -> patch
        ! apply patch(patch=$patch) -> change
        ! run checks(path="app.py") -> status, evidence
        ? is(target=$status, proposition="pass") -> passed
        break if $passed
        break if ? exceed(target=$round, threshold="1")
        next round(feedback=$evidence)
```

The plan makes at most two repair attempts. Each attempt inspects the current file, so the second proposal can account for the first change. The expression does not promise that every proposed patch will be useful. A real fixture must define patch validation, workspace isolation, and what happens if applying a change fails.

Several distinctions now become inspectable. Did the investigation obtain relevant evidence? Did the proposed patch address that evidence? Did the edit actually occur? Did the check run against the changed workspace? Did passing checks cover the original purpose? A final `passed` flag cannot answer all these questions alone.

If the initial checks already pass while the stale display is still reproducible, the test may be inadequate. That calls for examining the verification mechanism, not announcing completion. If a check process never starts, changing the repair hypothesis does not resolve that execution failure. If the patch applies correctly but the behavior remains wrong, the evidence may challenge the hypothesis itself.

The value of the medium is that these distinctions remain connected to particular expressions, results, and versions. The next speaker can receive more than a patch and a claim that it works.

### 3.3 HILP and human participation

The user is part of the working process. They can clarify what counts as success, provide access to material, resolve ambiguity, inspect consequences, or redirect the goal. Human participation need not mean approving every operation or writing formal expressions.

A speaker without a meta fixture can still participate by receiving Plainorm from another speaker. It may have a narrow role, such as inspecting images, without understanding the original human request in natural language. The relevant purpose and constraints must nevertheless arrive in a form it can act on.

In the Save case, a genuine ambiguity might be whether the interface should update optimistically before persistence completes. The speaker can explain the competing interpretations and ask for the intended behavior:

```plainorm
! send(content="Should the display update immediately, or only after saving succeeds?")
! wait()
```

Here `send` and `wait` are meta operations whose fixture implementations handle the human-facing interaction and yielding. The next message must be related to the retained goal and evidence. It is not simply a fresh, contextless request.

A human clarification may refine an existing objective. A genuinely changed objective should be recorded explicitly so earlier evidence is not presented as satisfying new requirements. The exact user-interface protocol remains to be specified, but goal identity and the distinction between clarification and replacement are architectural requirements.

A wait for a person is also different from a suspended computation after an error or a budget limit. The runtime should expose what it is waiting for and what can be resumed. “Continue” must not ambiguously mean redoing all work, answering a question, and resuming a partially executed plan.

Human-facing explanations should connect intention, action, and evidence. A useful report says what changed and what established its effect, and identifies what remains unresolved. It should allow the person to participate through understanding the work, rather than merely accepting an agent's confident conclusion.

## 4 Knowledge accumulation and improvement

This chapter distinguishes retaining useful understanding from changing the mechanisms that guide future work, and connects both to evidence.

### 4.1 Knowledge and practical reuse

Execution leaves material that can help later activity. Plainorm distinguishes several roles for that material.

A **span** is a portion of executed expression together with its bindings, observations, and outcome. It records an event. A **conjecture** is a candidate reusable expression or pattern retained with conditions and evidence. A **lemma** is a named derived expression that can be invoked through a declared interface. A **framework** is informal guidance used by an intelligence-bearing operation, such as instructions for interpreting a request or composing a repair.

These categories do not establish validity by naming it. A failed span remains useful evidence. A retained conjecture may fail outside its supported conditions. A named lemma may execute correctly while being inappropriate for a particular task. A helpful framework does not become an executable expression merely because it contains instructions.

In the current Meta corpus, a single call linked to a declared lemma is a **lemma** reference. Every other linked example is a **conjecture**, including a new composition of several lemmas. Its constituent calls keep their own identities in the execution trace. Retrieval, execution and a successful outcome do not register a new declaration. To reuse an entire composition as a lemma, give it a name, an interface and a Plainorm body in its defining domain.

#### 4.1.1 From one repair to reusable understanding

The Save case should not produce the universal rule “move every display update after saving.” Some interfaces deliberately provide optimistic updates. The useful retained understanding may be conditional: when the interface promises confirmation of durable state, display refresh must account for persistence completion and failure.

A reusable expression would need parameters for the relevant operation and checks, together with evidence about where the pattern applies. The original task's private file paths or incidental object names should not be mistaken for its general mechanism.

A later speaker might use the expression as a worked example while composing a fresh plan. If the conditions, available operations, and parameter bindings can be checked sufficiently, it might instead instantiate the expression directly. Those are different uses: retrieving an example does not imply executing it.

#### 4.1.2 Accumulation and less repeated invention

An integration operation can consult retained expressions from the mounted domains. Retrieval proposes useful material; compatibility and applicability checks determine whether that material can be used.

A proposed direct-use path must check the required domain vocabulary, operation signatures, relevant world conditions, available references, and recorded basis for reuse. If those conditions cannot be established, the material may still guide composition but should not be presented as a validated ready-to-run solution.

The hypothesis is that accumulated practical knowledge can reduce repeated composition and unnecessary model calls while maintaining or improving task performance. Fewer calls alone do not demonstrate better understanding: blindly replaying an unsuitable expression can be cheap and wrong. Evaluation must examine both reuse and its consequences.

### 4.2 Recursive self-improvement

The improvement loop uses execution evidence to change the system that performs future work. It can revise reusable expressions and frameworks, fixture implementations, or evaluation machinery. Its recursive aspect is that the mechanisms used to propose and assess improvements can also be improved.

The first design places adopted changes between runs. Each run has identifiable versions of the speaker, host, domains, knowledge, and evaluators. This makes it possible to ask which change caused an observed difference. Editing a running system without preserving those identities would make the explanation much harder.

The [Meta-one evolution ledger](../benchmarks/evolve/README.md) implements an initial controlled experiment. It separates watcher and grader diagnosis from changes to corpus examples and to prompts or executable policies. Each comparison preserves its order, parent, evaluated inputs, version identities and evidence. A useful change must survive independent evaluation. An unadopted change remains inspectable. Human approval and rollback belong between runs.

#### 4.2.1 A bounded improvement cycle

1. Collect executions and outcomes for defined tasks.
2. Use evaluators to locate a recurring mechanism and identify the relevant spans. If the evaluator cannot see the issue, improve and validate that evaluator first.
3. Propose a change to the identified layer and state what observable failure it should reduce.
4. Check that the change takes effect on that mechanism, then evaluate usefulness on independent tasks and check regressions.
5. Retain or reject the change with its evidence and version history.

For the Save example, a planner might repeatedly check only that an edit exists. The improvement could teach the relevant framework to request a behavioral check. If the system already requests that check but the adapter runs it against stale files, a framework rewrite targets the wrong cause. If the evaluator misses both situations, its observation or attribution machinery needs work before its verdict can guide adoption.

Improving the evaluator itself requires validation. A new indicator must not simply agree more often with its own author. It needs cases showing that it detects the intended issue and avoids known false positives. The task's acceptance criteria remain fixed during a comparison even when the evaluator's diagnostic coverage changes.

Retaining successful expressions is related but distinct. It grows the available knowledge without necessarily revising the mechanism that chooses or executes it. Both accumulation and deliberate change should be measurable in subsequent activity.

## 5 Cooperation and transmission

A community consists of several speakers that can exchange expressions and the context needed to use them. The recipient may have different models, different fixtures, and access to a different world. Shared form makes communication possible; the meanings and references still need to agree sufficiently for the task.

### 5.1 A simulated inspection community

Imagine a person requesting inspection of equipment in a simulated yard. A main speaker interprets the request and coordinates the job. A navigation speaker controls movement. A vision speaker inspects observations. The latter two need not have a natural-language conversation interface.

The main speaker can send navigation an inspection route and vision a target criterion. Navigation returns the locations actually reached and failures encountered. Vision returns findings tied to the relevant observations. The main speaker relates these results to the user's requested coverage and decides whether more work is needed.

This is a community only when these are distinct speakers with their own execution contexts. Combining the same components inside one fixture instance remains a single speaker, even if that speaker mounts several domains.

### 5.2 Expressions that can be taken up

Consider this candidate inspection vocabulary:

```plainorm-definition
move to(point) -> arrival := %[simulation]
observe(target) -> observation := %[simulation]
classify(observation, criterion) -> verdict := %[vision]
report(finding, evidence) := %[meta]
```

A receiver with these domains could take up a task expression such as:

```plainorm
* point in ["north gate", "loading bay"]:
    ! move to(point=$point) -> arrival
    ! observe(target=$point) -> observation
    ! classify(observation=$observation, criterion="equipment requires inspection") -> verdict
    if ? is(target=$verdict, proposition="yes"):
        ! report(finding=$point, evidence=$observation)
```

This is an example of a task body a speaker might receive, not a definition of the transport protocol. The location names require an agreed map or reference context. The observation is a result of a particular visit, not a timeless fact about the place. The qualifier `is` must also be available through the receiver's meta vocabulary.

A message must identify the expression, its dialect and required vocabulary, its task context, and the references needed to execute it. A reply should identify the requested work, what actually ran, the results, and unresolved portions. This allows the next speaker to use evidence rather than treating any plausible reply as completion.

Transmission succeeds in the stronger practical sense when the recipient can use or adapt the understanding to further activity. Delivering a string or reproducing an explanation demonstrates less. Experiments should separate transport success, interpretation, execution, and useful transfer.

### 5.3 Delegation is a relationship

A speaker can coordinate one task and serve as a specialist in another. Delegating and reporting are relations between utterances and responsibilities, not permanent ranks of intelligence. A recipient should know which parts of the work it owns and which conclusions it is merely contributing evidence toward.

A coordinating speaker must not silently turn partial evidence into completion of the whole objective. Visiting the north gate does not establish that the loading bay was inspected. A vision report without a linked observation does not establish that a vehicle was actually there.

### 5.4 Incoming work during current work

A recipient may already be executing an expression when another arrives. The design must specify whether to interrupt, wait until a yield, or run work concurrently. These choices have consequences for continuation, world state, ownership, and evidence.

An interrupt requires a record of what was stopped and what remains. Waiting requires a queue and a visible acceptance point. Concurrent work requires distinct execution identities and a policy for shared resources. These are protocol questions still to be designed; the blueprint does not treat the language's value groups or loop notation as an implemented concurrency mechanism.

The policy and its decisions should be inspectable and connected to language-level events. Operational scheduling still requires an implementation; the requirement is that it not silently change the meaning of the work attributed to a speaker.

### 5.5 A complete activity across the capabilities

The simulated inspection brings the pieces together.

The person asks for a yard inspection and specifies what matters. The main speaker expresses the goal, obtains the relevant map, and identifies available domain capabilities. If “equipment requiring inspection” is ambiguous, it asks the person to clarify before treating a guessed criterion as settled.

It composes work for the navigation and vision speakers. The recipients check whether they can interpret the vocabulary and references. They execute the accepted work and return results connected to their observations and execution identities.

Suppose one area cannot be reached. The main speaker records incomplete coverage and considers an alternative. It may ask the person for permission to omit that area if the choice changes the requested outcome. It does not describe the inspection as complete merely because all received messages were successfully parsed.

The resulting record contains the purpose, the expressions, the actual visits, the observations, the returned findings, and any unresolved obligations. An evaluator can ask whether required coverage occurred and whether each finding has adequate support. It can distinguish a poorly chosen route from navigation failing to follow it, or a classification error from an observation never having been obtained.

A useful pattern may be retained for a similar yard, with conditions about its map and inspection criteria. A recurring failure can guide an improvement to route composition, a fixture adapter, or an evaluator. Another speaker can later take up that pattern with a different map and demonstrate whether the understanding travels.

The same structure can organize coding work. Files replace locations; behavioral checks replace inspection observations; a repair proposal replaces a route adjustment. The commonality lies in the relations between purpose, expression, action, evidence, and further understanding. It does not require pretending that different worlds have identical operations.

## 6 Evidence, open questions, and development

This chapter defines what would count as success, how to test it, what remains unsettled, and the progression toward stronger evidence.

### 6.1 Evaluation and the meaning of success

Plainorm needs to distinguish several questions that a single score can conceal.

**Was the expression well formed?** Its syntax, names, signatures, and references must be interpretable.

**Was the operation carried out?** The fixture must record what actually happened, including errors and uncertainty. A successful model response is not necessarily a successful world action.

**Did the result satisfy the task?** The evidence must address the relevant purpose and constraints. Running a test and passing a test are different events; passing an insufficient test still may not establish completion.

**Where did a failure arise?** The speaker may have proposed unsuitable work, the implementation may have failed to perform the requested action, or the evaluation may lack the evidence needed to judge either.

#### 6.1.1 Judgements inside work and evaluation of work

A Q expression can decide whether to take a branch. A task can include its own checking operations. Neither removes the need to examine whether the final work meets the agreed criteria.

An external evaluator, when present, reads the execution and world evidence against independently maintained acceptance conditions. It should not leak hidden answers into the speaker's plan or allow the speaker to change the acceptance criteria. Tasks without an external evaluator still need honest internal checking; their records should make that evaluation boundary explicit.

Evaluation should identify the expressions and executions that support its findings. Missing evidence is a distinct result, not a reason to invent an observation. A grader that claims a file was never checked should be able to say which required check is absent and what execution records it searched.

#### 6.1.2 Expression failure and implementation failure

Suppose the plan checks a service before starting it. That is a problem in the proposed expression or its reusable pattern. Suppose the plan starts it correctly, but the process adapter reports success after the process has already exited. That is a problem in the implementation and its evidence. Suppose the process is healthy but the evaluator looks at an unrelated port. That is an evaluation problem.

These failures can produce similar final symptoms. Repairing the wrong layer may leave the cause untouched. Plainorm should support attribution to a specific expression, implementation, or evaluator, along with the evidence and uncertainty behind that attribution.

### 6.2 Research dimensions and experiments

The [empirical validation plan](Empirical-validation.md) turns these questions into proposed task-success benchmarks, model and harness comparisons, new-domain construction trials, improvement studies, and user research. It is a study design, not evidence that the claims have been achieved.

The inherited blueprint distinguishes Express, Embody, Eval, and Evolve. They remain useful dimensions for investigating this medium, rather than a substitute for its central thesis.

**Express** concerns what the language and accumulated knowledge make available: whether speakers can formulate useful work, compose it, and reuse it. Investigate invalid expressions, inappropriate reuse, composition effort, and model calls alongside task outcomes.

**Embody** concerns whether implementations perform what their expressions require. Investigate execution failures, fidelity to arguments, quality of observations, and agreement between reported and actual world state.

**Eval** concerns whether the system can tell what happened and where a problem lies. Investigate coverage, missed issues, false positives, and attribution against independently checked cases.

**Evolve** concerns whether changes reliably improve subsequent work. Investigate targeted failure rates, independent-task performance, regressions, and the cost of obtaining a useful improvement.

These dimensions interact. A better observation function may make an evaluator more effective; a more precise evaluator may expose defects previously hidden. Experiments should test such interactions rather than assume improvements are independent.

#### 6.2.1 Initial experiments

A **representation experiment** compares the same task and capabilities under different expression formats, holding model and runtime behavior fixed where possible. Measure syntax and reference errors, task success, and cost. This isolates the benefit, if any, of the simpler notation.

A **continuation experiment** interrupts a task with a clarification or an execution failure. Check whether the speaker retains the goal, uses completed work, and resumes without repeating unintended effects.

A **transfer experiment** lets one speaker produce an expression and its context, then asks another to use or adapt it on a related task. Compare completion, additional information needed, errors, and effort with a baseline handoff. Mere message delivery is not the endpoint.

An **accumulation experiment** compares fresh composition with example-guided and validated direct reuse. Test novel as well as familiar cases, so reduced model use does not conceal loss of adaptability.

An **improvement experiment** takes one identified failure mechanism through a versioned change and independent evaluation. Include a case where the initial evaluator is inadequate, so the claim of recursive improvement reaches the improvement machinery itself.

For human participation, examine whether people can understand the task state, correct an interpretation, and continue the work. Confidence or perceived fluency should be recorded separately from objective task outcomes and from evidence of what participants could actually do.

### 6.3 What the design commits to and leaves open

The initial commitments are a shared expression structure, explicit primitive and derived definitions, domain-specific agency, identifiable executions, and evidence connected to the work being judged. Practical understanding and its transmission are research ambitions to be demonstrated, not properties guaranteed by choosing this notation.

Several questions remain open:

- What information must accompany an expression for another speaker to use it correctly across different worlds and implementations?
- How should domain compatibility, versioning, and shared primitive identity be established beyond matching names?
- What evidence is sufficient to promote a successful episode into knowledge that can be reused directly?
- How should open-ended judgements expose uncertainty, disagreement, and unavailable evidence?
- How should derived judgements handle effects and uncertainty beyond the currently implemented boolean-returning lemmas?
- How should a community choose between interrupting, queuing, and concurrent execution, and how should it resolve responsibility for shared work?
- When does feedback revise the understanding of an existing goal, and when does it establish a new goal with different acceptance criteria?
- Which benefits come from the language, its implementations, accumulated knowledge, or the surrounding models and interfaces?

The project should preserve these questions as research questions until examples, implementations, and evaluation give grounds for more specific commitments.

### 6.4 First implementation and development path

This is the original research progression, not a checklist of features still absent from the current checkout. Implemented milestones are recorded in Architecture; evidence for the wider claims belongs in the experiment ledger.

The initial development path began with the execution grammar, canonical renderer, and definition loader described in the [language proposal](archive/language-proposal.md). The compiler and package loader now implement a subset; the canonical renderer remains a design objective. Implement one meta fixture and one small domain with deterministic operations before making claims about general agent behavior. Every new syntax construct needs a defined operational meaning and an execution record that supports inspection.

Next, demonstrate one complete task with a human clarification, a continuation, and independently checkable results. Implement retention and reuse on a deliberately bounded task family, then evaluate a single improvement between versioned runs.

Introduce a second speaker through a minimal delegation-and-return protocol with explicit context. Demonstrate useful transfer before adding concurrent execution or broad domain coverage. A second domain can then test whether the common language survives a different kind of world.

This path develops the proposed medium through practice. Its success should be judged by whether intelligences can exercise, develop, and transmit practical understanding through uttering its expressions, and whether the resulting work supports the knowledge claimed from it.

The [README](../README.md) describes the repository's actual state. The [provenance](#appendix-a-design-provenance) records the Simnorm sources and the relationship to the author's work on reflection. The present document carries the shared Normcode-family blueprint into Plainorm; inherited implementation details remain reference points rather than completed Plainorm capabilities.

## Appendix A Design provenance

The Plainorm repository was established as an independent project on 2026-12-01, within the Normcode series described above.

Its philosophical motivation also connects to the author's [Chapter 2 on the experience of reflection](https://geoguansin.github.io/entitle-ai-superintelligence/en/02-the-experience-of-reflection.html). The [blueprint](#212-connection-to-reflection) explains this practical continuation and distinguishes it from the chapter's claims about subjective experience.

Its initial language proposal comes from the locally developed `docs/simplified-syntax-proposal.md` in the Simnorm workspace. That proposal includes the agreed imperative and judgement markers, loop notation, definitions, empty primitive bodies, and explicit domain membership. It was an uncommitted design document at the time of copying, not a document claimed to exist in the upstream commit.

The implementation used to explain legacy behavior is [GEOGUANSIN/simnorm-cli-20261016 at 29d347fead2418837c6c8d64e1cf379251bd4033](https://github.com/GEOGUANSIN/simnorm-cli-20261016/tree/29d347fead2418837c6c8d64e1cf379251bd4033). Source links in the [language proposal](archive/language-proposal.md) point to that revision.

At the initial transfer, only design material and illustrative expressions were brought into this repository. The Simnorm parser, interpreter, fixtures, tests, experimental data, and credentials have not been copied. References to existing execution behavior in that initial proposal describe Simnorm. Current Plainorm support is documented separately in the language reference.

The copied proposal was developed as Plainorm's design document and is now retained as a historical comparison. It is not a symlink or an automatically synchronized view of the parent repository's proposal.

Subsequent Plainorm revisions adopt optional `domain!` and `domain?` prefixes, `%[...]` for primitive membership, `if` for conditions and loop guards, and `&` for ordered conjunction. Old Simnorm examples remain labelled historical comparisons; these newer choices belong to Plainorm's evolving design.

Subject grounding uses `@ $subject:` with explicit scoped execution semantics, developing the old family's grounded-expression idea. It remains distinct from domain selection and delegation to another speaker.

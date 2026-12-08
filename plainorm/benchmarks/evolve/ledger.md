# Evolution ledger

The installed corpus, prompts and policies remain unchanged. Run
`python3 -m experiments.evolve_index` to verify the sequence and decisions.
Live task traces use the batch IDs in each registration. Diagnostic segments use the experiment ID.
The [protocol](README.md) describes how to rerun comparisons.

## 按改动类别查实验

沿用 SimNorm [蓝图 §9.3](../../../docs/harness-blueprint-cn.md)、
[改动面定义](../../../docs/theory/用词.md)和
[fd2 批次账本](../../../docs/ledger/fd2/LEDGER.md)的做法，
按实际改动的位置归类。以上链接指向本地 SimNorm 仓库。

- **回答侧（speaker）**。分别记录语料选择、语料源码、说法与字面意思、prompt、context、lemma 流程和底层实现。更改示例调用哪条 lemma 属于语料源码。改写被调用的 lemma 本体才属于流程。语料变化引起模型输入变化时，prompt 模板可以保持不变。
- **判官侧（grader）**。区分在线观测、评分规则和离线诊断。能拦截交付或接管执行的纠正规则还会改变回答侧的流程，须另做对照。
- **实验工具与评测标准**。登记、配对和回放属于实验工具。题库、GT 或通过规则的变化单列。脚本按其实际职责归类。

### 最近各项改动

- **E000001 · 回答侧 / corpus.selection / 示例可见性**。A 临时屏蔽所有示例，B 使用默认选择。检索算法与语料内容保持不变。仅做对照。
- **E000002 · 回答侧 / corpus.source / meta/copy-literal**。把示例中的 `! report("map.name")` 换成 `! conduct conversation($input) -> decision`。引用现有 lemma，开发集结果支持复验。
- **E000003 · 同 E000002**。在新题上复验同一候选。答错却判完成的题数增加，准确率也未达到预设的显著性门槛。未采纳。
- **E000004 · 判官侧 / diagnostic / 错判完成**。在 E000002 的轨迹上，从已有的 `turn.delivery` 报警沿变量写入关系回溯。只增加离线诊断能力。在线 watcher、评分规则和纠正流程均未改变。

- **E000005、E000006 · 回答侧 / prompt / meta/check-finished**。在相同实验语料上改一次复核 prompt。来源题复测后跑新题。准确率下降，未采纳。

- **E000007 · 实验工具 / acceptance.diagnostic / 验收辨别力**。默认版本对同一条件下的正反报告分别作判断。只做诊断。

更早的 `retry input` 与 `focus remaining` 迁移属于回答侧的 lemma 流程与状态接口重构，已包含在两组基线中。
这次分类索引属于实验工具。实验流水号和改动标识分别记录，复验不重复计作新改动。
七次实验都没有部署回答侧的新默认版本。

### 读取索引

`python3 -m experiments.evolve_index --changes` 显示改动对象、改动面和具体目标。
`intervention` 由版本与改动内容计算，`split` 标明实验阶段。
`decision` 和 `deployed` 分别记录评审结论与是否部署。
旧记录的分类从封存登记推导（derived），新实验在运行前写入（registered）。
W、C、P、H、R 用来核对版本差异。当前运行器支持示例选择、源码、语言条目、prompt、判官离线诊断和验收配对诊断的分类。

## E000001 · Corpus access · Observation

[Registration](E000001/plan.json) · [Results](E000001/result.json) · [Decision](E000001/decision.json)

A excluded all examples. B used the installed configuration. Across 30 exposed
tasks A scored 8 correct outputs and 8 strict passes. B scored 7 and 6.
B had six structural rejection alarms in 56 checks. A had none in 53.
In B cases 3, 4, 7, 15, 20 and 24 the planner received meta/copy-literal.
Every affected draft directly reported a literal. The admission rule rejected
each one because these replies required an executed think or domain observation.
Direct literal reports can be valid under other admission conditions.

This observation motivated issue plainorm_gu001_reply_source. A single example
could teach the wrong source of a reply across copying, tool and open-choice
tasks. Co-occurrence alone cannot establish that replacing it is useful.

## E000002 · One example · Advance to confirmation

[Registration](E000002/plan.json) · [Results](E000002/result.json) · [Decision](E000002/decision.json)

Parent E000001. A used the installed corpus. B temporarily replaced just
the source of meta/copy-literal with `! conduct conversation($input) -> decision`.
The language entries, ranking, prompts, admission policy and acceptance rules
stayed fixed. The replacement also changes the encoding of this example in
the model request. These two effects have not been isolated.

Structural rejections fell from 6/56 to 0/62. Output accuracy rose from
7/30 to 9/30 and strict passes from 6/30 to 8/30. Wrong done rose from
9/30 to 12/30. The development gate authorized the registered confirmation.
The scoring code is identical within each pair. E000002 added study tooling,
so its experiment-code bucket differs from E000001. Its A arm is a fresh
remeasurement of the installed version.

## E000003 · Frozen new tasks · Do not adopt

[Registration](E000003/plan.json) · [Results](E000003/result.json) · [Gate and decision](E000003/decision.json)

Parent E000002. The 30 new tasks were authored for this investigation.
The copy-v1 bank is now exposed and cannot serve as another unseen test.
Three interleaved repetitions used the same seed. Counts per repetition
were identical. Some output texts varied.

- Output accuracy rose from 7/30 to 12/30. Five tasks improved and none
  worsened. Four improvements came from copying or extraction and one from
  history. The paired task-level sign test gave p = 0.0625.
- Strict passes rose from 6/30 to 8/30. Path checks passed on 16/30 and 26/30.
- Wrong done rose from 8/30 to 13/30. The five additional wrong completions
  were previously incomplete. In the first repetition they are cases 2, 5,
  19, 24 and 27. Every one previously had a structural rejection.
- Over 90 runs per arm, structural alarms fell from 33/129 checks to 3/132.
  GT-based end-of-turn checks detected every output failure with no false
  positives. The independent length grader returned no judgement on 90
  and 123 receipts respectively. An observer can detect a bad completion
  without correcting it.
- Model calls rose from 339 to 423. Median task time rose from 0.680 s to
  0.964 s. The result files distinguish total, cached and generated tokens.

The mechanism changed. The effects on accuracy and wrong completion failed
the adoption gate. No change is deployed. This result does not establish
a general advantage for the harness or a benefit over a direct model.

## E000004 · Shadow grader · Observation only

[Registration](E000004/plan.json) · [Writer chains](E000004/result.json) · [Decision](E000004/decision.json)

Parent E000002. This replay used the 72 archived development exchanges,
including both arms. It followed the published GT alarm to the committed
decision and then followed explicit variable writers. It found all 21
wrong completions, with 0 false positives and 0 unresolved origins.
Every chain reached a true `? satisfies conditions`. This is localization
of existing alarms. It establishes neither GT-free detection nor a new
runtime intervention. The two arms overlap in tasks. The 21 events are
not independent examples.

## Question recorded after E000004 · plainorm_gu002_wrong_done

On development data, distinguish missing conditions from incorrect review
of a represented condition. Also check whether an earlier incorrect or extra
delivery survived in the public transcript. Label the failure types independently
and validate the diagnostic anchors on confirmed successes as well as failures.
For a missing condition, test one extraction prompt edit. For a represented
condition, test one acceptance rule or review prompt. Start from the installed
corpus and keep the external rubric private. Require a new unopened bank for
confirmation. The unadopted corpus edit can later be studied as a separate
interaction. No next release or experiment number has been assigned yet.

## E000005 · Reproduce five newly wrong completions

[Registration](E000005/plan.json) · [Results](E000005/result.json) · [Review audit](E000005/review-audit.json) · [Decision](E000005/decision.json)

The question above proposed the installed corpus. To reproduce the new failures
we used **E000003 B** as the shared experimental baseline. Its corpus is still
unadopted. C, H, W and the original P match that archived arm. R includes new
experiment tooling and stays identical within each comparison. The external
rubric, extraction prompt, review schema, predicate and delivery policy are fixed.

The five new failures are paired by task and repetition in E000003.
All three repetitions trace the committed done back to satisfies conditions.
The following observations refer to B's first repetition, using batch case IDs.

- Cases 5 and 27. The delivery anchor was the prohibition. The full criterion
  retained the requested field name, but the report repeated the prohibition.
  No executable check covered the requested string. The reviewer accepted it.
- Cases 19 and 24. The right target was extracted. Checks were empty and
  the review accepted the wrong value or extra delimiters.
- Case 2. A prefix check blocked the first verdict. The next report passed.
  The original bad report remained delivered. The reviewer marked delivery
  non-strict and reconciliation allowed the later receipt to complete the task.

[Original case 24](../../.plainorm/batches/a03a60a6d6ac4cfd9b9164767f965fb2/2d9e1528e0d346a9b14439a03c28bf90/turn-1/exchange-1.json)
has final alarm #99 pointing to commit #89. Following writers reaches update
#77 and predicate #76. Review #75 claimed satisfaction. Requirements #73
anchored foo:bar with no check. Report #37 included both braces.
The external pattern grade at #44 also alarmed. These are independent
observations, unavailable to the speaker. The schema lacks a standalone
exact literal equality operator. The absence of a check alone cannot establish
that the model chose to omit one.

Intervention P-aa4937b27b5d edits only the progress review system prompt.
It asks for a quote, comparison with user constraints and cumulative delivery
checks. Both the fresh bank and the decision rule were pinned before retest.
The same model and external labels were used. All five wrong completions
reproduced in A. B ended incomplete on all five, with no correct final
sequence. Case 24 is case 2 in the retest. B sent the wrapped token, then the
unwrapped token twice. Neither the original error nor the duplicates were revoked.

## E000006 · Fresh paired probe · Do not adopt

[Registration](E000006/plan.json) · [Results](E000006/result.json) · [Review audit](E000006/review-audit.json) · [Decision](E000006/decision.json)

Same intervention as E000005. The predeclared exploratory probe ran regardless
of retest outcome. The [36 tasks](banks/report-evidence-v1.json) include
extraction, prohibitions, history, multiple acceptable answers and separate
deliveries. The bank is now exposed. Local 0.5B, seed 7, one run per arm.
This is a targeted probe on an experimental baseline. No production accuracy
estimate or confirmation claim follows.

- Correct ordered output fell from 12/36 to 2/36. No gains and ten regressions
  give a two-sided paired sign p of 0.00195. Strict passes fell from 10 to 0.
- Wrong done fell from 16 to 0, but B finished none of the 36 tasks.
  Correct but unfinished remained 2 per arm. Path passes rose from 33 to 35.
- External output alarms detected all failures in each arm without false alarms.
  Model calls rose from 173 to 299 and server inference time from 27.7 to 61.3 s.

The post-hoc audit used the first GT-matching cumulative report snapshot
presented to satisfies conditions per exchange. There were 42 exchanges per
arm. A did not accept 5 of 21 exact snapshots, B did not accept 20 of 20.
Of the latter 20, 17 ended with incorrect output. This measures acceptance of
output only. Missing model reviews count separately. The audit verified the
actual prompt in 45 A and 86 B review requests.

In B case 1 the user requested any single odd digit. Report 1 was correct.
Review #75 nevertheless requested the same digit, predicate #76 returned false
and a duplicate invalidated the sequence. No other speaker edit was tested.
A future isolated test could add source-grounded exact equality to the acceptance
rules, preserving alternatives and counting every still-public receipt.

## E000007 · Controlled acceptance pairs · Observation

[Registration](E000007/plan.json) · [Bank](banks/contrast-v1.json) · [Results](E000007/result.json) · [Decision](E000007/decision.json)

Protocol v2 took effect. E000006 motivated the investigation. The installed
prompts, corpus and 0.5B model were used. A and B identify a valid and an
invalid receipt here. They share one extraction per request. No answer was
generated, delivered or revoked. External labels are only used for scoring.
One seed and one pass over 30 authored requests provide a diagnostic sample.
The bank is now exposed.

- The model review, requiring every extracted item to be satisfied, distinguished
  0/30 pairs. The predicate distinguished 8/30. All eight vetoes have
  failed_check on the negative receipt. Wrong accepts fell from 23 to 15.
  Both measures had 3 false rejects and 4 insufficient pairs.
- Double passes by family were 1/10 literal, 6/10 numeric and 1/10 choice.
  The provisional gate required at least 27/30 double passes, at most 3
  false accepts, at most 3 false rejects and no insufficient evidence.
  It failed. This is evidence about acceptance only.
- The 82 model requests used 27,267 input tokens including 22,852 cached
  and 3,012 output tokens. Summed server timings were 192.8 seconds.

### Findings after scoring

In private traces the extraction is call 0. In each receipt segment,
the model review is call 1 and the predicate is call 2.

- [004](../../.plainorm/evolve/E000007/traces/004.json) accepted both wrapped
  and unwrapped text. [011](../../.plainorm/evolve/E000007/traces/011.json)
  accepted 14 and blocked 16 for an open interval. The model approved both.
  Investigate exact equality as one separate rule candidate. Require source
  evidence for the literal and delimiters. Abstain when ambiguous.
- [022](../../.plainorm/evolve/E000007/traces/022.json), 026 and 027 treated
  alternatives as multiple required messages. A separate extraction experiment
  could compare alternatives within a single requirement against multiple obligations.
- [002](../../.plainorm/evolve/E000007/traces/002.json), 007, 008 and 028
  contained an ungrounded interval also present in the extraction prompt.
  Validation discarded those ledgers. A separate prompt ablation could test
  whether removing that demonstration reduces unsupported extractions.

Only the experiment method changed. These three follow-up candidates are
unregistered and unimplemented. No harness version was promoted.

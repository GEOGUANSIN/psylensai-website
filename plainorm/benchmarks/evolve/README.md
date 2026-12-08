# Meta-one accuracy experiments

The [blueprint](../../docs/blueprint.md#42-recursive-self-improvement) motivates this
sequence. The subject is the executable harness with a fixed local 0.5B model.
A better observer improves diagnosis. A claim of improved answers requires
a separate live comparison. The first experiments compare versions of Plainorm.
A claim of superiority to direct chat would require a new matched reply-only
comparison on compatible tasks with a declared cost budget.

## 实验与记录规则 · v2

从 E000007 开始生效。E000001 至 E000006 保留当时的规则与结论。
规则实现在 [evolve_policy.py](../../experiments/evolution/evolve_policy.py)，
本地记录用 `python3 -m experiments.evolution.evolve_index --deep --changes` 核验。

### 先决定要回答哪一个问题

1. **看得见吗**。用已有 trace 对照独立标签，检验 watcher 的漏报、误报和信号来源。没有证据记 insufficient。评分报警和改变执行流程分开研究。
2. **能分辨吗**。用 contrast 固定输入、设置与提取的条件，只替换实际报告。每题至少有合格与不合格两个版本。记录模型复核和 Plainorm 判断，两个都判对才计一对成功。单侧放行或单侧拒绝都不能证明识别能力。
3. **能答得更好吗**。只有完整在线配对实验可以回答。依次观察目标机制、最终公开报告序列、严格通过、执行路径、结束状态和成本。撤回的报告保留 trace，公开序列按最终有效报告评分。
4. **能推广吗**。开发集通过门槛才准用新留出集确认。实际部署另立版本与回滚记录。观察、配对诊断、原题复测和探索实验均不能直接获得部署资格。

### 每次登记与复核

- 提案写明问题编号、原始证据、共性、假设、改动对象、改动面、具体目标和不变项。脚本按用途分类。GT、可接受答案集合与标签留在评分侧。任何给模型的示例都要检查是否混入题目或答案。
- 运行前保存 E 序号、父实验、上一份登记与父决策指纹、改动标识、规则版本、任务和评分指纹、抽样与预算。确认实验与开发实验使用同一候选。题库、默认版本和实验基线必须区分。失败、负结果和中断都占编号。
- 运行后封存测量、原始调用和结果。决策必须有理由、下一步、时间、检查结果和未部署标志。事后新增指标单列诊断，不能替换预先登记的主指标。目录创建后不覆盖，未测完或未复核不允许推进。
- 自动检查覆盖内容指纹、已登记输入的精确重复、单一改动、阶段及数值门槛。相似题、独立来源、标签正确性、模型是否实际见到改动、回归与成本是否可接受仍需人工审核。公开账本不复制私有对话。

### 进入下一阶段的门槛

- 当前可用于推进的回答侧机制指标是 `wrong_done` 和 `structure_alarm_rate`。提案用 `mechanism` 指定。新增机制先实现计数与校验。没有结构检查机会，不能宣称结构报警率下降。
- 开发阶段要求机制发生率下降，输出准确率上升，严格通过与路径通过不降，错判完成与答对未完成不增，GT 评分无漏报和误报。通过后仍需明确的 confirm 决策。额外的人工门槛只能收紧条件。
- 确认阶段至少 30 个新输入、3 次配对重复。沿用上述门槛，按独立题目做双侧配对符号检验，要求 p < 0.05。达标只获得人工评审资格。一次结果不能代表多次搜索的总体显著性。
- 配对诊断暂定双判正确至少 90%，错放和误拒各不超过 10%，证据不足为零。阈值用于发现问题，不能推导线上准确率。每题分别贡献一个正例和一个反例。证据不足计入总题数，不当作正确拒绝。

## Index

See [decisions and next questions](ledger.md). The sequence begins at E000001.
Earlier benchmark files are historical measurements. Their code and settings
were not preregistered by this runner. Scripted mechanism tests never enter the
live accuracy numerator.

Run `python3 -m experiments.evolution.evolve_index --changes` for the edited object,
surface and target. The intervention fingerprint groups repeated tests of the
same edit. Registrations before this field existed are classified on read.

## What can change

- W covers watchers, grader definitions and their subscriptions. This is Eval.
  Start by replaying fixed traces in shadow mode. Use independent labels and
  report detection, misses, false alarms, opportunities, insufficient evidence
  and verified source anchors. Replays cannot improve the archived answers.
  Corrective interventions are separate live experiments with a new hypothesis.
- C covers corpus sources, language entries and selection. This is Express and
  practical reuse. A conjecture can suggest a plan. Only an executed call to a
  declared lemma demonstrates reuse. Check actual planning references, draft,
  execution and outcome before promoting anything.
- P covers model prompts and the policy expressed by scripts or lemmas.
  This connects Express to Embody. Inspect the actual model request and outcome.
  This runner supports temporary edits to one installed prompt. Changes to
  executable scripts require separately frozen source versions and review.
  Until that isolation exists, executable source hashes are held fixed under H.
- H fixes the rest of the host and domains. R fixes the benchmark instructions,
  tasks, acceptance and scoring code. Changes to R require a fresh baseline.
  Content hashes cover files and effective settings. Technical buckets are
  conservative. Mixed runtime and grading files remain pinned in H.

## Reproducible sequence

An experiment number identifies an attempt. The parent names the experiment
that motivated it. The prior registration digest links chronological neighbours
even on different branches. The two arms have independent version hashes.
The installed arm is the one with an empty change. A new sequence number
does not mean a better or adopted release. Exclusive file creation protects
the ordinary runner against overwrites. A registration without a finished
measurement or result is incomplete and must never contribute a score.
The local audit record has no external tamper protection.

Each live registration precedes inference and includes the hypothesis, target,
ordered task and rubric hashes, versions, model file digest, budget, receiver,
sampling defaults, arm order and batch IDs. Preserve the private source zip
and trace archives under .plainorm. The source zip includes effective settings.
Do not publish it without reviewing workspace overrides. The recorded file
hash identifies the supplied model file. The endpoint confirms the model name
but cannot attest to the loaded bytes. Record the server build and backend
before attempting cross-machine comparisons.

The full address is experiment, arm, repetition, task hash, batch, case,
session, turn, exchange, round, source call and publish-grade call. A step
number gives measurement order. Case numbers are local to a batch.
Calls are zero-based and reports are one-based. Cross-arm pairing uses the
hash of the ordered messages plus repetition and verifies the rubric.
A decision writer chain identifies how an outcome was committed. It does
not by itself identify the first causal error.

## Adoption protocol

1. Collect task outcomes. Keep expected reports and accepted alternatives on
   the observer side. Observation cannot silently rewrite the answer or the
   task score. If evidence is insufficient, improve W on fixed traces first.
2. Verify a repeated mechanism at published alarms across independent inputs.
   Register one surface, one hypothesis, one target, a fixed unseen bank and
   decision thresholds before testing a candidate. Never put answer keys or
   special cases in a prompt, script or corpus entry.
3. Pair the installed and candidate arms with the same sampling settings and
   budget. Interleave their order. Primary accuracy is ordered report matching
   for every exchange of a task. Also report strict success, path, wrong done,
   mechanism counts, grader coverage, regressions, tokens, latency and exposure.
4. Only a development signal can open the registered confirmation bank.
   Use fresh sessions and three repetitions. Compare at task level with a
   two-sided paired sign test over non-tied tasks. Identical-seed repetitions
   check repeatability. They do not triple the independent sample size.
   The bank is spent after registration for confirmation. A new candidate
   needs fresh cases. Exact hashes prevent literal reuse in this sequence.
   Review related templates manually. Selected families and a single seed
   constrain generalization.
5. A human reviews the predeclared gate and all regressions. Keep negative
   findings, declining changes that fail the gate. No experiment deploys
   changes or silently updates the official metric. Record any deployment
   and its rollback version as a separate release event.

## Commands

Run from the Plainorm directory. Use a new bank and proposal for a new
confirmation. The historical proposals are templates. For a v2 candidate, supply a fresh bank and an explicit mechanism.

```sh
python3 -m experiments.evolution.evolve --weights /tmp/plainorm-qwen-0.5b-q4.gguf
python3 -m experiments.evolution.evolve --weights /tmp/plainorm-qwen-0.5b-q4.gguf --proposal /path/to/new-proposal.json
python3 -m experiments.evolution.evolve_score benchmarks/evolve/E000002
python3 -m experiments.evolution.evolve_watch E000002
```

Live runs and shadow replays allocate new indices. Scoring can verify an
existing result without replacing it. The [copy proposal](copy-probe.json)
is an example of a temporary channel override. For a prompt comparison
choose P, set field to prompts, and select the actual name and operation.
Verify exposure in the trace. Silence from a disabled or inapplicable grader
is never evidence of correctness.

## Exploratory probes on an archived corpus

A source_retest can pin a prior corpus arm as the common baseline for a
prompt comparison. An empty A edit then means that archived baseline.
A fresh_probe runs the same candidate on an unopened bank committed before
the retest, regardless of the source score. It is exploratory and cannot
approve deployment. The [source](review-source.json) and
[fresh](review-fresh.json) proposals record this design. Reuse of an exposed
fresh bank is blocked. To verify the archived runs without a model, use
`python3 -m experiments.evolution.evolve_review benchmarks/evolve/E000006` and
`python3 -m experiments.evolution.evolve_index --changes`. E000005 supports the same
offline audit. Source archives must be available locally.

## Diagnostic and decision commands

For a new pair bank use the [contrast-v1](banks/contrast-v1.json) format.
The model sees only the request and one receipt at a time. The runner executes
the extraction and review segments of assess progress in isolated turn state.
No model plans or publishes an answer. The semantic measure requires that the
review mark the list complete and satisfy all extracted obligations. The
predicate adds the runtime acceptance checks. An invalid ledger or malformed
review makes the pair insufficient. The raw predicate is preserved even then.

The commands below illustrate a new investigation. Substitute the actual
parent, unused bank and assigned experiment ID.

```sh
python3 -m experiments.evolution.evolve_contrast --weights /tmp/plainorm-qwen-0.5b-q4.gguf --bank new-pairs.json --parent E000007
python3 -m experiments.evolution.evolve_policy EXXXXXXX observation --reason "Verified finding" --next "Next hypothesis"
python3 -m experiments.evolution.evolve_index --deep --changes
```

The decision writer recomputes eligibility and refuses to overwrite a decision.
Deep verification rechecks local measurement archives and snapshots and
rescores live tasks and contrast segments. Shadow records verify the source
measurement and result links. Each contrast trace lives in
`.plainorm/evolve/<experiment>/traces/<task>.json`. Labels in these private
files identify the segments only after inference. Version the policy before
changing any gate. Retain the old checker and decisions for earlier records.

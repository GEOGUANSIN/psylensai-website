# Plainorm 朴诺

Plainorm is the latest generation of the **Normcode language series**. Normcode,
Simnorm (approximately 2.0), and Plainorm (approximately 3.0) pursue one shared
blueprint: a language through which intelligences can act, examine consequences,
accumulate practical understanding, and pass it on. These are design generations,
not software release numbers or claims of improved performance.

This repository implements the Plainorm compiler, runtime, and Meta-one harness.
Execution and traceability are implemented; reliable task completion, knowledge
reuse, and transfer between speakers remain research claims to test.

## Start here

- [Blueprint](docs/blueprint.md): the shared ambition, Normcode lineage, and research questions.
- [Empirical validation](docs/Empirical-validation.md): proposed success-centered benchmarks, comparisons, and research sequence.
- [Language](docs/language.md): syntax and semantics supported by the current implementation.
- [Architecture](docs/architecture.md): compiler, runtime, packages, Meta planning, and execution boundaries.
- This README: setup, entry points, and repository navigation.

For detailed operation, use the [Meta-one reference](docs/reference/meta-one.md).
For evidence, use the [benchmark register](benchmarks/README.md) and
[experiment ledger](benchmarks/evolve/ledger.md). The [archived language proposal](docs/archive/language-proposal.md)
and [future concurrency proposals](docs/proposals/concurrency.md) are not the current language specification.

## Run locally

The Python code uses the standard library. Python 3.9.6 is verified in this checkout.
From the repository root:

```sh
python3 -m venv .venv
.venv/bin/python plainorm canvas meta-one --port 8766
```

Open [Meta-one](http://127.0.0.1:8766/canvas/meta-one/) or
[the conversation page](http://127.0.0.1:8766/canvas/meta-conversation/).
Natural-language planning requires a local llama.cpp server on port `8767`;
`PLAINORM_LLAMA_PORT` overrides it. The server owns the model weights.
The Canvas and scripted examples can be used without live inference.

Run a deterministic turn without a model:

```sh
./plainorm turn "Read retrieval mode" --domain meta-settings --bind 'primitive=meta-turn! formulate plan' --bind mode_key=retrieval.mode --script domains/meta_one/support/corpus/read-retrieval-mode.plainorm
```

This verifies the execution path; its fixed scripted decision is not evidence of
model understanding. See the [Meta-one reference](docs/reference/meta-one.md#run-a-meta-turn)
for live turns, conversations, configuration, and replay controls.

## Run the tests

```sh
python3 -m unittest discover -q
```

Use `python3 -m unittest discover -s tests/language -t .` for language tests;
substitute `tests/harness` or `tests/research` for those suites.

## Repository layout

- [`core/`](core): compiler, runtime, expressions, execution records, and package loading.
- [`domains/`](domains/README.md): domain package schema and the Meta-one implementation.
- [`external/`](external): model service and executable-command adapters.
- [`experiments/`](experiments/README.md): runners, probes, evaluation, and research tooling.
- [`benchmarks/`](benchmarks/README.md): protocols and recorded evidence.
- [`examples/`](examples): source examples, demos, and historical traces. Design examples may require uninstalled fixtures; use Language for current syntax.
- [`tests/`](tests): language, harness, and research-tool checks.
- [`plainorm`](plainorm) and [`canvas_host.py`](canvas_host.py): CLI and local web host.

Plainorm is an independent Git repository, with remote
[GEOGUANSIN/plainorm](https://github.com/GEOGUANSIN/plainorm). It can run outside the
Simnorm workspace. `.venv/` and local settings, models, and traces under `.plainorm/`
are ignored by Git. Source lineage is recorded in the [blueprint appendix](docs/blueprint.md#appendix-a-design-provenance).

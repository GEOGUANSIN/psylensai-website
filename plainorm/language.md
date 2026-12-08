# Current Plainorm language

Status: the executable subset in this checkout. The [Normcode-family blueprint](blueprint.md)
sets the ambition; the [archived proposal](archive/language-proposal.md) includes
additional syntax and Simnorm comparisons that are not implemented here.
This reference follows [compiler.py](../core/compiler.py),
[calculations.py](../core/calculations.py), and [runtime.py](../core/runtime.py).
Package installation is described in the [domain schema](../domains/README.md).

## Declarations and calls

Each installed language component has a `declaration.plainorm` entry. It declares
primitive signatures and defines lemmas. Package metadata assigns its default
domain; `%[domain]` explicitly identifies a primitive's single owning domain.
A primitive has no Plainorm body and is implemented by the host.

```plainorm
report(evidence) := %[sample]
read value(key) -> value := %[sample]
? ready(value) := %[sample]
```

The examples on this page use a small illustrative `sample` fixture. Its signatures
can be compiled, but calls to its primitives require host implementations.
`!` calls an imperative; `?` calls a judgement. `$name` reads a binding;
`-> name` binds a result. A qualified call selects a domain explicitly.

```plainorm
sample! read value(key="status") -> value
sample? ready($value) -> ready
sample! report($value)
```

Use positional or named arguments. The signature determines the required roles;
a call must supply each role once. Ordinary call arguments are double-quoted
JSON strings or `$references`. Numeric, record, and list values can travel through
bindings, but are not general inline literals in calls.

Operation names currently use lowercase English words separated by spaces,
underscores, or hyphens. Variable names use ASCII letters, digits, and underscores,
and cannot start with a digit. Domain names begin with a letter. Statements are
line-oriented, indentation uses spaces, and empty lines are ignored. The current
parser has no general comment syntax or multiline raw-string syntax.

## Lemmas

A lemma is a named Plainorm body. Its parameters supply local bindings and its
result names the value exported to its caller. Calls inside a lemma resolve in
the defining domain first; otherwise they must be unambiguous or qualified.
Direct and indirect recursive definitions are rejected.

```plainorm
read and report(key) -> value :=
    ! read value($key) -> value
    ! report($value)
```

The body runs with its caller's subject. Local result bindings stay in the lemma
frame; only declared outputs escape. Primitive effects on the external world are
not undone when the frame exits or a later step fails.

## Judgements and conditions

A judgement returns a boolean. A primitive judgement declares no named output in
its signature; its standalone call must bind the boolean. A judgement lemma names
its boolean result and may also name additional condition outputs.

```plainorm
if ? ready($value):
    ! report($value)
if not $ready:
    ! report("not ready")
```

A condition is either one judgement call or a boolean binding, optionally negated
with `not` for a binding. There is no general inline compound condition grammar.
A non-boolean result is an error, not a truthiness conversion.

Judgement lemmas may expose a tuple such as `(ready, valid, allowed)`. A single
binding consumes the primary verdict; tuple binding must name all outputs in
order. Additional outputs must be boolean when evaluated. A condition not reached
is exported as null and cannot be used as a boolean flag.

A judgement's name does not establish its correctness. The runtime enforces the
result type; the fixture or lemma determines what was actually checked.

## Pure expression definitions

A definition may contain optional `require` lines followed by exactly one `=`
result expression. This form is available to ordinary and judgement lemmas.

```plainorm
? finished(decision) -> result :=
    require $decision.route in ["done", "continue"]
    = $decision.route == "done"

response text(response) -> text :=
    = $response.message.content
```

The initial `=` means **return this expression's value**. `==` tests equality.
The first example checks an already-produced status; it does not independently
verify that a task was completed correctly. The second returns a field's value.

Expressions read declared parameters and nested dictionary fields. They support:

- Strings, booleans, nonnegative integer literals, and parameter references.
- Type-sensitive scalar equality (`==`) and integer comparison (`>`).
- Nonempty-list testing (`!= []`) and joining a list of strings with a literal separator (`join`).
- String containment (`contains`) and string membership (`in`, `not in`) in literal string choices or dictionary keys.
- Short-circuit boolean `and`, a fresh empty list `[]`, and flat records with unique string keys.

Missing fields, failed requirements, or incompatible types fail the call. Expressions
do not invoke Python `eval`, arbitrary functions, models, or file operations.
Expression syntax is limited to these definition bodies, not arbitrary arguments.

## Loops and subject blocks

`*` repeats an indented body while a judgement or boolean binding is true:

```plainorm
* ? ready($value):
    ! read value("next") -> value
```

This is the implemented conditional-loop form. Enumerated loops, `break`,
`continue`, and carried-value forms from the historical proposal are not supported.
Termination depends on the body and host controls; Meta's round budget is not a
general bound on every authored loop.

`@ $subject:` selects a known host subject for its nested body. Exiting the block
restores the prior subject. Domain selection and subject selection are separate.

```plainorm
@ $worker:
    ! report($value)
```

## Concurrent call groups

`&[...]` groups two to eight independent calls, including lemma and judgement
calls. This is concurrency syntax, not a general value-list expression.

```plainorm
&[
    ! read value("left") -> left,
    ! read value("right") -> right
]
! report($left)
```

Branches cannot bind the same output or consume a sibling's output before the
join. The host must declare safe parallel effects. Successful branches merge
bindings after the join; a failed group does not commit them. Completed external
effects are not rolled back. Scheduling, cancellation, and trace details are in
[Architecture](architecture.md#implemented-statement-groups).

## What is outside this language contract

Model planning, prompt selection, receiver grants, report acceptance, retries,
and completion decisions belong to the Meta package. They use Plainorm and trusted
host operations; they are not syntax provided by the compiler.

Multilingual operation identifiers, general arithmetic, nested call expressions,
raw multiline literals, arbitrary list arguments, multiple primitive memberships,
and recursive lemmas are not supported by the current compiler. Legacy design
examples must not be treated as executable acceptance tests. Inspect actual
component [declaration entries](../domains/meta_one/package.json) for installed operations.

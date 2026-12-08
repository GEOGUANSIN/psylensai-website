# Archived Plainorm language proposal

Historical design comparison, originally drafted 2026-12-01. This is not the current executable specification. Normcode → Simnorm (approximately 2.0) → Plainorm (approximately 3.0) share one blueprint; this document records one stage of that evolution. Use the [current language reference](../language.md) for supported syntax.

Draft for discussion, 2026-12-01. Plainorm (朴诺) is an independent language project developed from the Simnorm simplification proposal. The [runtime architecture](../architecture.md) identifies the subset implemented for the inspection example.

The [research blueprint](../blueprint.md) proposes Plainorm as a shared medium of reflection in which different forms of intelligence can exercise, develop, and transmit practical understanding. Intelligences reflect problems and solutions in expressions, act through uttering those expressions, and crystallize knowledge from their consequences. Plainorm's potential remains to be developed and tested through use; it does not yet have an established human practice.

This document specifies notation in service of that thesis. Expressions must retain the references and conditions needed to act, the evidence needed to revise understanding, and enough context for another speaker to take up and adapt the work. The harness, human participation, recursive self-improvement, and multiple-agent capabilities share this foundation.

Use `!` for imperatives, `?` for judgements, `*` for loops, `if` for conditions, `&` for conjunction, `@` for subject grounding, and `:=` for definitions. `%[domains]` declares explicit primitive membership; an optional domain prefix selects an operation, as in `simulation! move(...)`. Positional and named arguments, quoted text, references, and indented blocks keep the rest readable. Retain Simnorm's C/Q/V/O model, registered verbs, deterministic execution, and the connection between expressions and execution records.

The execution syntax covers every construct accepted by the source Simnorm repository's **simnorm-en v0** parser and its signature reader. The definition syntax additionally introduces primitive declarations and authored lemma bodies; extensible judgement declarations need a registry that the current English runtime does not yet have. The broader blueprint describes additional forms; those have their own section below, with provisional spellings and explicit implementation boundaries. “Complete” here does not mean that every historical dialect has identical semantics.

## Simnorm sources and compatibility target

- [Current English specification](https://github.com/GEOGUANSIN/simnorm-cli-20261016/blob/29d347fead2418837c6c8d64e1cf379251bd4033/domain_packages/meta_en_fixtures/externals/language/spec.md)
- [Parser and syntax tree](https://github.com/GEOGUANSIN/simnorm-cli-20261016/blob/29d347fead2418837c6c8d64e1cf379251bd4033/domain_packages/meta_en_fixtures/externals/language/parser.py)
- [Signature reader](https://github.com/GEOGUANSIN/simnorm-cli-20261016/blob/29d347fead2418837c6c8d64e1cf379251bd4033/domain_packages/meta_en_fixtures/externals/language/signature.py)
- [Interpreter](https://github.com/GEOGUANSIN/simnorm-cli-20261016/blob/29d347fead2418837c6c8d64e1cf379251bd4033/domain_packages/meta_en_fixtures/externals/engine/interpreter.py)
- [Simnorm expansion records](https://github.com/GEOGUANSIN/simnorm-cli-20261016/blob/29d347fead2418837c6c8d64e1cf379251bd4033/domain_packages/meta_en_fixtures/functions/_theorems.py)
- [Broader blueprint](https://github.com/GEOGUANSIN/simnorm-cli-20261016/blob/29d347fead2418837c6c8d64e1cf379251bd4033/docs/harness-blueprint.md), especially sections 3.1–3.3
- [Separate normsdk parser](https://github.com/GEOGUANSIN/simnorm-cli-20261016/blob/29d347fead2418837c6c8d64e1cf379251bd4033/infra/normsdk/language/parser.py), which accepts a different, tolerant subset

References to the current parser, interpreter, runtime, or loader below describe the pinned Simnorm source, not an existing Plainorm implementation. See [provenance](../blueprint.md#appendix-a-design-provenance) for the origin of this design.

When documentation and implementation differ, migration must preserve the active interpreter's behavior and identify the discrepancy. Any behavioral cleanup should be a separate decision.

Examples marked `simnorm-old` are complete expressions accepted by the current English parser, although references may require an enclosing scope and illustrative verbs such as `echo` require registration. `plainorm` examples are proposed syntax. Signature and broader-family examples are labelled separately.

## 1. The overall shape

Old:

```simnorm-old
::(read file: {app.py}.<path> | {content}) @'
::(think: &[{list the routes this file defines}, %{content}].<input> | {routes}) @'
::(send: %{routes}.<content>)
```

New:

```plainorm
! read file(path="app.py") -> content
! think(input=["list the routes this file defines", $content]) -> routes
! send(content=$routes)
```

The four foundations remain:

- **C:** line order, `if`, `*`, and loop controls combine expressions.
- **Q:** `? qualifier(...)` evaluates a judgement, both standalone and inside conditions.
- **V:** `! verb(...)` invokes a registered primitive or named lemma.
- **O:** literals, references, groups, argument roles, and output bindings carry values.

## 2. Steps and argument roles

### No arguments or output binding

Old:

```simnorm-old
::(wait)
```

New:

```plainorm
! wait()
```

The `!` marker and parentheses are mandatory. `! wait()` and `! stop()` remain registered operations with their existing effects; they are not new grammar constructs.

### Arguments without an output binding

Old:

```simnorm-old
::(read file: {app.py}.<path>, {1}.<start>, {40}.<lines>)
```

New:

```plainorm
! read file(path="app.py", start="1", lines="40")
```

A positional argument takes its role from the declaration order. For `get setting(primitive, key)`, these calls bind the same two roles:

```plainorm
meta-settings! get setting($primitive, $mode_key) -> mode
meta-settings! get setting($primitive, key=$mode_key) -> mode
meta-settings! get setting(key=$mode_key, primitive=$primitive) -> mode
```

Positional arguments precede any named arguments. Supply each required role exactly once. The trace retains the written expression and records resolved inputs by role. Omitting an output binding does not suppress execution, observations, or tracing.

The quoted numbers are intentional: old literals contain text. This revision introduces no implicit conversion of `"40"` into a numeric object. Verbs and judgements retain their existing conversions.

### Outputs without arguments

Old:

```simnorm-old
::(list dir | {tree})
```

New:

```plainorm
! list dir() -> tree
```

### Multiple outputs

Old:

```simnorm-old
::(structure check: %{next}.<plan> | {verdict}, {problems})
```

New:

```plainorm
! structure check(plan=$next) -> verdict, problems
```

Bindings keep their existing positional correspondence with declared output roles. This does not introduce tuple destructuring. The compatibility implementation must retain the current fallback behavior when an output role is absent; stricter output validation would be a separate change.

## 3. Names and references

### Literal text versus a reference

Old:

```simnorm-old
::(echo: {content}.<text>) @'
::(echo: %{content}.<text>)
```

New:

```plainorm
! echo(text="content")
! echo(text=$content)
```

`"content"` is text; `$content` looks up a binding. Strings never interpolate `$name` automatically.

### Names containing spaces or hyphens

Old:

```simnorm-old
::(adjust and continue: %{next intent}.<next intent> | {continued state})
```

New:

```plainorm
! adjust and continue(`next intent`=$`next intent`) -> `continued state`
```

Use bare identifiers matching `[a-z][a-z0-9_]*` for bindings and roles. Backtick quoting preserves any other currently legal name, including spaces and hyphens. Backticks quote identifiers, not text values. Do not silently rename `next intent` to `next_intent`: that could break live references and external consumers.

Verb names keep the existing lowercase word syntax, including spaces and hyphens. A whole verb name may also be backtick-quoted. The leading `!` or `?` already distinguishes an operation from a control keyword. Quoting does not bypass registry lookup or broaden the English runtime's permitted name repertoire.

These restrictions describe the initial English compatibility profile, not the limits of Plainorm's intended vocabulary. The [blueprint's natural-language borrowing principle](../blueprint.md#231-borrowing-from-natural-languages) includes Chinese operation names, roles, bindings, and domain names. Its multilingual examples require an extension specifying Unicode identifier rules and explicit mappings when differently named interfaces expose the same primitive; translating a name does not automatically create an alias.

## 4. Text values and raw text

### Ordinary literals

Old:

```simnorm-old
::(echo: {a {nested} value}.<text>)
```

New:

```plainorm
! echo(text="a {nested} value")
```

Double-quoted strings follow JSON string escaping: `\"`, `\\`, `\n`, `\r`, `\t`, and Unicode escapes. Braces have no syntactic significance inside them. `""` represents the old empty literal `{}`.

### Raw literals and multiline code

Old:

```simnorm-old
::(echo: «def show():
    print("{")
».<text>)
```

New:

```plainorm
! echo(text="""def show():
    print("{")
""")
```

Triple-double-quoted strings are raw: no escape processing, interpolation, indentation removal, or implicit trimming. Every character between the delimiters is content, including the final newline in this example. The closing delimiter is the first subsequent `"""`.

If the payload contains that delimiter, use an escaped ordinary string. Any text can be represented that way. An old literal and an old raw literal resolve to the same kind of text value; preserve original quoting as source metadata where needed for faithful rendering, rather than treating it as a new runtime value type.

### Expressions passed as data

Old:

```simnorm-old
::(apply: «::(send: {hello}.<content>)».<body>, {user message}.<event>)
```

New outer syntax, preserving the embedded old program exactly:

```plainorm
! apply(body="""::(send: {hello}.<content>)""", event="user message")
```

The body is still data until the receiving verb executes it. A converter must not rewrite arbitrary strings because they resemble programs. Migrating an embedded body to `! send(content="hello")` requires a known program-valued role and an explicit dialect contract at that entry point. Stored lemma expansions, generated plans, `apply`, and `continue` must all participate in that contract.

## 5. Groups

Old:

```simnorm-old
::(think: &[{summarize}, %{content}, &[{background}, %{notes}]].<input> | {summary})
```

New:

```plainorm
! think(input=["summarize", $content, ["background", $notes]]) -> summary
```

`[…]` lowers to the existing `Group` node. It preserves order and nesting. It does not launch parallel actions, deduplicate items, or choose one alternative.

The current parser requires at least one item in a group. Keep that restriction for this compatibility revision; support for `[]` would be a small but separate grammar extension. A nonempty group can still resolve to an empty list if all its references are unbound.

## 6. Sequences and formatting

Old:

```simnorm-old
::(echo: {first}.<text>) @' ::(echo: {second}.<text>)
```

New:

```plainorm
! echo(text="first")
! echo(text="second")
```

Statements run in source order. A failed step stops the remaining chain according to the existing runtime. A newline terminates a statement only outside parentheses, lists, and strings.

Long calls may span lines:

```plainorm
! think(
    input=["summarize", $content],
    framework="analysis"
) -> summary
```

Blocks use four spaces per level; tabs in structural indentation are rejected. Blank lines are ignored. Literal indentation remains literal content. No semicolon alias is needed in the initial proposal.

## 7. Judgements

Every imperative starts with `!`; every judgement invocation starts with `?`, including inside a condition. The marker expresses its grammatical role, not whether its English name sounds like a judgement. For example, `! structure check(plan=$plan)` invokes an operation that produces results, while `? is(target=$verdict, proposition="ok")` evaluates a qualifier. A verb can return a boolean without becoming a Q expression.

Judgements used as conditions omit the result binding; standalone judgements bind one boolean. Checking an already bound flag, as in `if $finished:`, does not invoke another judgement and needs no `?`.

### The is judgement

Old:

```simnorm-old
<is: %{route}.<target>, {achieved}.<proposition> | {finished}>
```

New:

```plainorm
? is(target=$route, proposition="achieved") -> finished
```

Preserve the exact existing meaning: `is` compares normalized first words. It is not general equality. For example, a route beginning `achieved` can match `"achieved"` even if it contains more words. Replacing this with `==` would misrepresent the current semantics.

### Numeric judgements

Old:

```simnorm-old
<exceed: %{round}.<target>, {2}.<threshold> | {over}>
@' <below: %{round}.<target>, {5}.<threshold> | {under}>
```

New:

```plainorm
? exceed(target=$round, threshold="2") -> over
? below(target=$round, threshold="5") -> under
```

These retain strict numeric comparison after the existing text-to-number conversion. Failed conversion returns false. A standalone judgement binds exactly one result. The initial predicate vocabulary remains `is`, `exceed`, and `below`.

## 8. Conditions

`if` introduces a conditional block; `&` combines its checks. Keep spaces around `&` for readability. These marks do not imply parallel execution. `[...]` remains a value group, and `not` negates a flag. `@` introduces a subject block, not a condition. There is no `and` alias for conjunction.

### Positive flag

Old:

```simnorm-old
[::(send: {done}.<content>)] @<%{finished}>
```

New:

```plainorm
if $finished:
    ! send(content="done")
```

### Negated flag

Old:

```simnorm-old
[::(send: {still working}.<content>)] @<not: %{finished}>
```

New:

```plainorm
if not $finished:
    ! send(content="still working")
```

### Inline judgement

Old:

```simnorm-old
[::(send: {budget reached}.<content>)] @<exceed: %{round}.<target>, {2}.<threshold>>
```

New:

```plainorm
if ? exceed(target=$round, threshold="2"):
    ! send(content="budget reached")
```

### Several conditions on one body

Old:

```simnorm-old
[::(send: {ready}.<content>)] @<%{ready}> @<not: %{finished}>
```

New:

```plainorm
if $ready & not $finished:
    ! send(content="ready")
```

`&` preserves ordered, short-circuit evaluation of the existing check list. It does not introduce a general expression evaluator. In this revision, `not` applies only to a flag reference, as in the old grammar; general predicate negation and `or` are not added.

### Nested conditions and multi-step bodies

Old:

```simnorm-old
[[::(echo: {first}.<text>) @' ::(echo: {second}.<text>)] @<%{inner}>] @<%{outer}>
```

New:

```plainorm
if $outer:
    if $inner:
        ! echo(text="first")
        ! echo(text="second")
```

Keep the nesting and its evaluation order. There is no core `else` in this revision. Two separate old conditions must not automatically become mutually exclusive branches, because the first body might change a binding checked by the second.

## 9. Loops

### Enumerated loop

Old:

```simnorm-old
*[{file} %= &or[{a.py}, {b.py}]].(
  ::(read file: %{file}.<path> | {content})
)
```

New:

```plainorm
* file in ["a.py", "b.py"]:
    ! read file(path=$file) -> content
```

Inside this old loop header, `&or[…]` is an enumeration, not nondeterministic choice. The listed values are resolved before iteration. The loop moves to the next value after its body finishes normally.

The list must be syntactically nonempty and explicit. `* file in $files:` is not a compatibility spelling: the current AST stores a list of value expressions, and a reference to a list is not automatically expanded into that list's elements. Defer that extension.

### Open loop without a carried variable

Old:

```simnorm-old
*[].(::(echo: {once}.<text>))
```

New:

```plainorm
*:
    ! echo(text="once")
```

`*:` runs once and ends if its body reaches the end normally. Another round requires an explicit loop control. It is not an implicit `while true`.

### Open loop with a carried variable

Old:

```simnorm-old
*[{feedback} %= __].(
  ::(integrate: %{goal}.<summary>, %{feedback}.<feedback> | {next})
)
```

New:

```plainorm
* with feedback:
    ! integrate(summary=$goal, feedback=$feedback) -> next
```

`with feedback` declares the existing open-loop variable, initialized to the empty string on entry. It does not introduce a general initializer. The old `__` marks an open domain; it is not a null value or a hole to fill.

### Round number and nesting

Old:

```simnorm-old
*[].(::(echo: %{round}.<text>))
```

New:

```plainorm
*:
    ! echo(text=$round)
```

`$round` retains the 1-based counter. Both open and enumerated loops are currently capped at 50 rounds. Nesting does not create a fresh scope in the current interpreter: an inner loop can overwrite the shared `round` binding, and that binding is not automatically restored on exit. Preserve this behavior during syntax migration; improving loop scoping is a separate runtime change.

## 10. Loop controls

### Unconditional break

Old:

```simnorm-old
*[].([/])
```

New:

```plainorm
*:
    break
```

`break` exits the nearest loop immediately.

### Conditional break

Old:

```simnorm-old
*[].([/ @<%{finished}>])
```

New:

```plainorm
*:
    break if $finished
```

The suffix `if condition` maps directly to a conditional `Control` node. Write `break if $finished`; the suffix has no trailing colon. Although an `if` block containing `break` can behave the same, automatically adding that block changes AST shape and trace structure.

### Advance immediately to the next round

Old add-round spellings:

```simnorm-old
*[].(+{})
@' *[].([+])
@' *[].([+{} @<%{more}>])
```

New:

```plainorm
*:
    next round
*:
    next round
*:
    next round if $more
```

Old skip spellings:

```simnorm-old
*[].(-{})
@' *[].([-])
@' *[].([- @<%{more}>])
```

New:

```plainorm
*:
    skip round
*:
    skip round
*:
    skip round if $more
```

**Implementation finding:** the active interpreter handles both `+` and `-` by immediately raising the same next-round signal. Both skip the rest of the body; both request a new round in an open loop; neither appends extra values to an enumerated loop. Their trace wording and `Control.kind` differ.

Retain two readable spellings initially: `next round` maps to `+`, and `skip round` maps to `-`. This preserves structural identity and trace distinctions. A later language revision could merge them after checking consumers.

Keep the descriptive loop controls `next round` and `skip round`. `! continue(next=...)` remains the meta verb for executing a plan; the `!` marker makes that distinction explicit.

### Carrying a value into the next round

Old:

```simnorm-old
*[{feedback} %= __].(+{feedback %= %{problems}})
@' *[{feedback} %= __].([-{feedback %= %{problems}} @<%{retry}>])
```

New:

```plainorm
* with feedback:
    next round(feedback=$problems)
* with feedback:
    skip round(feedback=$problems) if $retry
```

At most one carried binding is allowed, matching the current AST. Evaluate it at the control, assign it for the next round, and retain the current behavior of substituting an empty string for an unbound carry reference. The old implementation allows the carried name to differ from the header variable; the new parser should not silently forbid that. In an enumerated loop, the next domain value still overwrites the iteration variable.

### Several conditions on a control

Old:

```simnorm-old
*[].([/ @<%{finished}> @<exceed: %{round}.<target>, {2}.<threshold>>])
```

New:

```plainorm
*:
    break if $finished & ? exceed(target=$round, threshold="2")
```

The same condition-list grammar applies to `break`, `next round`, and `skip round`. Controls outside loops retain the existing invalid-control behavior. A control whose condition is false falls through to the next statement.

## 11. Primitive declarations and derived definitions

Write an imperative declaration as a bare name and interface followed by `:=`. Invocation uses `!` or `domain!`. An empty right-hand side declares a primitive implemented by the fixture. An indented body defines a derived imperative, or lemma. Definitions are loaded separately from executable plans; running a plan cannot register new primitives merely by emitting declarations.

### Imperative primitives

Old signature:

```simnorm-signature-old
::(read file: <path>!, <start>?, <lines> | <content>)
```

New primitive declaration:

```plainorm-declaration
read file(path, start?, lines?) -> content :=
```

An unmarked input is required in a declaration. A trailing `?` means optional. The converter must read the old marker: old `!` becomes an unmarked required input; old `?` **and old unmarked roles** both become optional inputs. Copying the old absence of a marker literally would reverse its meaning.

No inputs or outputs:

```simnorm-signature-old
::(wait)
```

```plainorm-declaration
wait() :=
```

Multiple outputs and a spaced role:

```simnorm-signature-old
::(assess progress: <request>!, <intent>?, <done>? | <ledger>, <next intent>, <route>)
```

```plainorm-declaration
assess progress(request, intent?, done?) -> ledger, `next intent`, route :=
```

These examples assume fixture-implemented operations. An old signature alone does not tell a converter whether an operation is primitive or derived: inspect its registry entry and retain an existing lemma expansion as a definition body.

Output roles have no optional markers. No arrow means no declared output roles. The arrow on a declaration names its output interface; on an invocation it chooses local names for the returned values:

```plainorm-definition
read file(path) -> content :=
```

```plainorm
! read file(path="app.py") -> source
```

Here `content` is the declared role and `source` is the caller's binding. This does not rename the operation's interface.

### Judgement primitives

The current English runtime has no qualifier declaration syntax. Its three hardcoded judgements become these proposed declarations:

```plainorm-definition
? is(target, proposition) :=
? exceed(target, threshold) :=
? below(target, threshold) :=
```

Each qualifier returns one truth value, so its declaration has no output arrow. At an invocation, that boolean may be named or used directly as a condition:

```plainorm
? exceed(target=$round, threshold="2") -> over_budget
if ? exceed(target=$round, threshold="2"):
    ! send(content="Budget reached")
```

A leading `?` marks the operation as a judgement; a trailing `?` on a declaration parameter marks that parameter as optional. Position distinguishes the two uses. The invocation grammar accepts named values, not parameter declarations.

A qualifier registry would bind each declaration to a fixture implementation. The syntax permits registered qualifier names using the same name rules as verbs, but the initial execution profile still provides only `is`, `exceed`, and `below`. The `!` and `?` namespaces are distinct: a judgement and an imperative may share a spelling without changing each other's role.

### Empty bodies and explicit primitive membership

An empty right-hand side declares a primitive in its defining domain:

```plainorm-definition
read file(path) -> content :=
meta? exceed(target, threshold) :=
```

The domain prefix can be omitted when a package supplies a default domain:

```plainorm-definition
read file(path) -> content :=
```

An explicit nonempty `%[...]` list supplies primitive domain membership:

```plainorm-definition
read file(path) -> content := %[coding]
meta? exceed(target, threshold) := %[meta]
```

A declaration with no indented body is primitive. Blank lines do not change that decision: inspect the next nonblank line's indentation, or end-of-file. An indented body after a bare `:=` is a derived definition; `:= %[...]` cannot have an indented body. Empty bodies never mean “do nothing.” A declaration must match a fixture implementation; missing implementations fail definition loading. Declarations do not import code or generate implementations.

Omitting `:=` makes the expression an invocation, provided it uses invocation arguments. `! read file(path)` without `:=` is invalid because a reference in a call is written `$path`; it is not an implicit declaration. `wait() :=` declares, while `! wait()` invokes.

The canonical forms are empty `:=` and `:= %[domains]`. The earlier draft's `primitive` keyword and `primitive(...)` spelling are retired, not additional aliases. A bare `%` and an empty `%[]` are invalid.

### Domain membership and defining domain

Imperative declarations accept a bare name, `! name`, or `domain! name`. The defining domain comes from the explicit prefix, a single membership entry, or the enclosing package. For example, `! report(evidence) := %[meta-turn]` declares the primitive and `! report($mode)` calls it when its name is unique. A judgement declaration can carry a domain before `?`. The list after `:=` identifies where that primitive is exposed:

```plainorm-definition
observe(target) -> observation := %[sensing, drone, robotics]
sensing? visible(target) := %[sensing, drone, robotics]
```

Here one primitive is defined in `sensing` and exposed in three domains. It is available through any listed domain that is mounted. This does not require all three domains, mount the others automatically, select between implementations, or execute the operation repeatedly. Fixture dependencies remain part of the mounting contract.

Definition loading resolves the defining domain in this order:

1. Use an explicit domain prefix when present.
2. Otherwise, a single-entry `%[...]` list supplies the defining domain as well as membership.
3. Otherwise, use the enclosing package's default domain. If none exists, report a missing defining domain; never pick the first entry of a multiple-domain list.

With no membership list, the primitive is exposed in its defining domain only. With a list, that list is the complete exposure set and must include the defining domain. A prefix that is absent from its own membership list is an error. This keeps a definition's qualified name usable rather than creating a hidden owner namespace.

Domain IDs are case-sensitive. Bare IDs match `[A-Za-z][A-Za-z0-9_-]*`; backticks quote other exact IDs allowed by the package registry. The names in these examples are illustrative and must be registered. They do not become aliases for existing repository IDs automatically. Unknown IDs and repeated IDs within a membership list fail definition loading. A domain ID is not a runtime reference or an argument passed to the implementation.

The loader can collect definitions into domain vocabularies. This defines language interfaces; fixtures still supply functions, world state, resources, and lifecycle behavior. Naming a domain does not create those facilities.

Each operation has a stable identity supplied by its owning package, with its defining domain and kind recorded. Exposing the same identity through several domains registers its implementation once, provided its signature and implementation binding agree. Distinct identities may have the same name in different domains; two distinct bindings to the same kind and name within one domain are a loading conflict. Deduplication does not merge unrelated world state or resource ownership.

### Optional domain qualification at use

Put the domain before the operation marker:

```plainorm
simulation! move(target=$position)
robot! move(target=$position)
finance? valid(target=$transaction) -> accepted
```

Qualification also applies to inline judgements. Assuming the transaction reference and approval flag are already bound:

```plainorm
if finance? valid(target=$transaction) & $approved:
    finance! submit(transaction=$transaction)
```

Qualification selects that domain's binding, including a declared exposure of a shared primitive. The domain must be available in the execution context; the qualifier is not a request to mount it automatically.

At top level, an unqualified call resolves against the available mounted vocabulary. Zero candidates is an unknown operation. One distinct operation identity is valid, even if several domains expose it. Several distinct identities are ambiguous and require a prefix. Never choose by load order or ask a model to infer which binding was meant.

```plainorm
! move(target=$position)
```

The last example is invalid if both `simulation` and `robot` expose different `move` operations in that context. Name resolution uses the kind (`!` or `?`) as well as the name; an imperative and a judgement sharing a spelling do not conflict.

Inside a derived definition, first look in the definition's own domain. If it has no such name, a unique declaration in the linked definition set can be called with `!`. Qualify competing candidates explicitly. Resolve body references when the definition set is linked, after all of its declarations are collected, and retain the resolved identities with its version. Missing or ambiguous dependencies fail linking. This lexical rule concerns operation names; it does not change the existing scopes for `$value` references.

Domain qualification identifies which judgement is applied; it does not decide which conclusion is right if two domains disagree. Conflicting results still require task evidence and an explicit decision process.

### Derived imperatives

Define a lemma by giving its signature an indented Plainorm body:

```plainorm-definition
summarize file(path) -> summary :=
    ! read file(path=$path) -> content
    meta! think(input=["summarize", $content]) -> summary
```

Input roles become bindings available to the body. The body binds its declared output roles, which are exported through the existing lemma mechanism. The declaration does not run the body; invoking the name does:

```plainorm
coding! summarize file(path="app.py") -> overview
```

Keep the existing lemma scope, output extraction, failure propagation, expansion identity, and execution budgets. A definition is an authoring form for a registry entry, not a new scheduler or automatic promotion of a conjecture to an accepted lemma. Duplicate definitions of the same kind and name within one defining domain fail loading rather than silently replacing an entry. The lemma retains that defining domain when called from elsewhere; cross-domain primitive exposure lists are not added to derived definitions in this revision.

Derived judgement bodies are deferred: their result-binding and effect rules need a separate design. For this proposal, `? ... :=` declares primitive qualifiers only; an indented body on a qualifier declaration is rejected. Types, defaults, allowed-value enumerations, and general assignment statements are also outside this revision.

## 12. Lemmas and a complete control-flow example

A lemma is called with the same syntax as a primitive. Registry membership determines whether it executes a function or expands into another expression.

Old:

```simnorm-old
::(start reply: {hello}.<message> | {state})
```

New:

```plainorm
! start reply(message="hello") -> state
```

The current runtime stores lemma signatures and expansions in Python records; its parser has no lemma-definition production. The proposed definition loader lowers `name(parameters) -> outputs :=` plus an indented body into those same registry records. That loader is new work, separate from translating executable expressions. Trace annotations such as `$= expand` are not executable definition syntax.

Here is the live `adjust and continue` expansion, reformatted from its stored expression.

Old:

```simnorm-old
*[{feedback} %= __].(
  ::(integrate: %{next intent}.<summary>, %{feedback}.<feedback> | {next}) @'
  ::(structure check: %{next}.<plan> | {verdict}, {problems}) @'
  <is: %{verdict}.<target>, {ok}.<proposition> | {structure ok}> @'
  [/ @<%{structure ok}>] @'
  [/ @<exceed: %{round}.<target>, {2}.<threshold>>] @'
  +{feedback %= %{problems}}
) @'
[::(continue: %{next}.<next> | {continued})] @<%{structure ok}> @'
[::(wrap up honestly: %{problems}.<where stuck>,
  {the plan kept failing the structure check, so nothing was run}.<why stopped>)] @<not: %{structure ok}>
```

New:

```plainorm
* with feedback:
    ! integrate(summary=$`next intent`, feedback=$feedback) -> next
    ! structure check(plan=$next) -> verdict, problems
    ? is(target=$verdict, proposition="ok") -> `structure ok`
    break if $`structure ok`
    break if ? exceed(target=$round, threshold="2")
    next round(feedback=$problems)

if $`structure ok`:
    ! continue(next=$next) -> continued

if not $`structure ok`:
    ! wrap up honestly(
        `where stuck`=$problems,
        `why stopped`="the plan kept failing the structure check, so nothing was run"
    )
```

Keep the position of the budget check: since it occurs after integration and checks whether the round exceeds two, this expression can attempt a third round. Turning it into a two-iteration loop would change behavior.

## 13. Subjects and grounding

A subject identifies the entity or execution context in which an expression is grounded. It is separate from the domain that selects an operation and from the objects passed in its arguments.

The separate normsdk parser represents a subject and a body:

```simnorm-family-old
:<drone:(::(observe))
```

Plainorm uses a reference to an explicitly bound subject:

```plainorm
@ $drone:
    simulation! observe(target=$building) -> observation
```

Here `$drone` identifies the subject, `simulation` selects the operation's domain, and `$building` supplies the target. The host or a preceding operation must bind those references. This is an illustrative correspondence, not an automatic translation of the legacy parser's subject string: migration must establish which actual subject it denotes. Grounding adds semantics beyond the active English runtime, which has no equivalent node.

### Selecting a subject

The header accepts one reference, including a quoted reference name such as `$` followed by a backtick-quoted identifier. It does not accept a string label, a group, a domain ID alone, or a bare `@:`. Resolve the reference once on block entry. Rebinding the variable inside the body does not change the subject already selected for that block.

The resolved value must identify a subject recognized by the fixture environment. An unbound or invalid reference fails before the body executes. Do not guess a subject from a similar name or silently substitute the current speaker. The subject-less legacy `:<:(...)` requires an explicit migration decision about its ambient context; it does not acquire an implicit meaning through a bare `@:`.

For example, assuming both drone references and waypoint references are supplied:

```plainorm
@ $drone_a:
    simulation! move(target=$north_gate)

@ $drone_b:
    simulation! move(target=$south_gate)
```

These blocks execute in order. They do not create parallel work or new speakers.

### Scope and restoration

The active subject is scoped execution context supplied to imperatives, judgements, and their derived calls. It is not an undeclared extra named argument, and it does not change name resolution or create a new scope for `$value` bindings.

```plainorm
@ $drone_a:
    simulation! move(target=$north_gate)
    @ $drone_b:
        simulation! move(target=$south_gate)
    simulation! observe(target=$north_gate) -> observation
```

The final observation uses `$drone_a` again. On every block exit, restore the enclosing subject, including exits caused by failure, `break`, `next round`, `skip round`, or termination. An ordinary inner subject block never permanently changes the host's default subject.

When work is suspended, save the subject-context stack with the continuation. Unwind the active host context while suspended, and restore the saved stack when resuming. Subject handles require stable identities and compatible restoration support; if a subject cannot be restored, report that limitation instead of selecting a different entity.

### Fixture compatibility and defaults

A fixture specifies whether an operation requires a subject, which subject kinds or world bindings it accepts, or whether it is subject-neutral. This belongs to operation implementation metadata; the present signature syntax adds no subject parameter or type annotation. Check compatibility before an imperative acts or a judgement evaluates. A qualifier/subject mismatch is an execution error, not a false judgement result.

Outside an explicit block, use the host's declared default subject when one exists. A subject-required operation without a compatible active/default subject fails. A subject-neutral operation may execute without one. Inheriting a subject never grants another domain's capabilities or implicitly mounts its implementation.

### Lemmas keep their domain and inherit their subject

```plainorm-definition
inspect(target) -> observation :=
    ! move(target=$target)
    ! observe(target=$target) -> observation
```

```plainorm
@ $drone:
    simulation! inspect(target=$building) -> finding
```

The lemma retains its lexically linked `simulation` operations while inheriting the caller's active subject. Its body can introduce a nested subject block explicitly; on return, the caller's subject is restored. Cross-domain calls inherit the same subject context, subject to the called operation's compatibility rules.

### Evidence and delegation

Execution records retain the active subject's stable identity alongside the operation/domain identity, argument bindings, and execution identity. Subject-neutral work records its context explicitly, including absence of a subject. A result about one drone must not be attributed to another merely because both ran the same expression.

Grounding is local execution context. It does not imply sending work to a remote speaker, transferring ownership, or selecting an inter-agent scheduling policy. A fixture may provide an explicit delegation operation, but `@ $subject:` alone is not that protocol. The provisional `with subject` spelling is replaced by this single canonical construct.

## 14. Runtime semantics that readable syntax must preserve

- A bound flag is true only under the existing `truthy` rule: boolean true or text normalizing to `true`, `yes`, or `1`. Nonempty text is not automatically true.
- An unbound flag in a condition is an error, including a negated flag. Ordered conditions short-circuit, so a later unbound flag may never be examined.
- An unbound reference inside a group is omitted. A direct unbound argument for an optional role is omitted; for a required role it fails.
- An unbound judgement argument becomes empty text under current behavior. In particular, `is` can compare two empty normalized values as equal; syntax migration must not quietly turn that into strict equality or a new missing-value rule.
- Literals are text; references may resolve to structured objects already provided by the runtime. List notation is the existing group mechanism, not a new typed collection system.
- Conditions and loops do not introduce block-local scopes. Lemmas retain their existing separate scope with access to live session references; declared results return through their signature.
- A failed action stops its chain. Waiting, stopping, repair, and continuation capture keep their existing behavior.
- Source spelling changes must not erase argument roles, output order, control order, or the link between plans, executed steps, and spans.

## 15. Broader blueprint and legacy forms

The following forms belong to the broader language family or the separate normsdk parser. They are not all accepted by the active English parser. These are design directions, not assertions of executable equivalence.

### Reverse sequence

Old family form:

```simnorm-family-old
::(second) @ ::(first)
```

Proposed spelling for the simple two-action case:

```plainorm-extension
! first()
! second()
```

Use chronological source order and retire reverse sequence in new writing. The normsdk parser describes mixed `@` and `@'` normalization as approximate; do not bulk-convert mixed expressions without establishing their intended ordering.

Plainorm uses `if` for conditional gates and `@ $subject:` for grounding, not reverse sequence. Conversion must interpret the source dialect before rendering the new notation; it cannot preserve meaning by substituting punctuation alone.

### Holes to be filled

Old blueprint form:

```simnorm-family-old
::(fly-and-look:_sweep-point_.<target>)
```

Proposed:

```plainorm-extension
! fly-and-look(target=hole(`sweep-point`))
```

`hole(name)` provisionally identifies a template hole, distinct from `$name`, which reads an existing runtime binding. Preserve the original name with quoting when necessary. This leaves the leading `?` consistently associated with judgements. The hole form is template syntax, not a verb call. Hole declaration, filling, validation, and unresolved-hole behavior require an extension specification before execution support.

### Together as an expression group

Old family form:

```simnorm-family-old
&[::(observe), ::(listen)]
```

Proposed statement syntax:

```plainorm-extension
&[! observe(), ! listen()]
```

See [chat input and concurrent actions](../architecture.md) for the proposed join, dependency, resource, cancellation and trace rules. This spelling replaces the earlier provisional `together:` example. Value groups and condition conjunction retain their existing meanings in the proposal. The Plainorm compiler and runtime implement concurrent call groups with host-declared effects.

### Alternatives outside an enumerated loop

Old blueprint notation:

```simnorm-family-old
&or[{north}, {south}]
```

Provisional value notation:

```plainorm-extension
one of ["north", "south"]
```

This represents alternatives, not a request to iterate over both. Selection authority, timing, and resulting value need definition. It must not inherit the current foreach header's enumeration behavior merely because both old forms contain `&or`.

### Parenthesized expression grouping

Old normsdk form:

```simnorm-family-old
(::(first) @' ::(second))
```

Provisional:

```plainorm-extension
block:
    ! first()
    ! second()
```

A block could preserve grouping in contexts where it matters; unnecessary top-level parentheses can disappear. It must not add a new runtime scope accidentally.

### Open qualifier vocabulary and modal judgement

The normsdk parser also accepts qualifier names beyond the English core and a trailing `?`:

```simnorm-family-old
<visible:{target}.<object>>?
```

Provisional:

```plainorm-extension
? visible(object="target") using model -> seen
```

The parser's modal marker alone does not define model selection, costs, or evaluation semantics. `using model` is a candidate explicit spelling only; the active English core continues to use its three deterministic predicates. The illustrated result binding would also need definition for this extension.

### Lemma definition notation

The blueprint illustrates named utterance expansion using `$=`. Use the same `:=` definition notation from section 11; the blueprint's unresolved body hole remains an extension:

```simnorm-family-old
::(start-reply) $= ::(use: _( «body» )_)
```

```plainorm-extension
start-reply() :=
    ! use(body=hole(body))
```

The definition shell is covered by section 11. This particular example is still schematic: the blueprint signature and hole substitution need resolution before it can run. Invoking a registered lemma uses the imperative syntax in section 12.

Framework prose, corpus metadata, and span observations remain their existing document/data formats. They are not extra statement forms to squeeze into the executable grammar. Unicode vocabulary can follow the same surface design, but widening the English parser's name rules is a separate extension.

## 16. Proposed grammar

Executable plans and definition files have separate entry points. Lexing handles quoted names, string delimiters, logical newlines, and indentation before these productions. Definitions are not executable statements inside a plan.

```ebnf
program       = statement, { statement } ;
statement     = imperative, NEWLINE
              | judgement, NEWLINE
              | conditional
              | grounded
              | loop
              | control, NEWLINE ;

imperative    = [ domain_id ], "!", operation_name, "(", [ arguments ], ")",
                [ bindings ] ;
arguments     = argument, { ",", argument } ;
argument      = [ name, "=" ], value ;
bindings      = "->", name, { ",", name } ;

value         = string | raw_string | reference | group ;
reference     = "$", name ;
group         = "[", value, { ",", value }, "]" ;

judgement     = predicate, "->", name ;
predicate     = [ domain_id ], "?", operation_name, "(", [ arguments ], ")" ;
condition     = reference | "not", reference | predicate ;
conditions    = condition, { "&", condition } ;
conditional   = "if", conditions, ":", suite ;
grounded      = "@", reference, ":", suite ;

loop          = "*", [ loop_header ], ":", suite ;
loop_header   = "with", name | name, "in", group ;
suite         = NEWLINE, INDENT, statement, { statement }, DEDENT ;

control       = "break", [ "if", conditions ]
              | ("next round" | "skip round"), [ carry ],
                [ "if", conditions ] ;
carry         = "(", name, "=", value, ")" ;

definitions   = definition, { definition } ;
definition    = imperative_interface, ":=", (primitive_end | suite)
              | qualifier_interface, ":=", primitive_end ;
imperative_interface = [ [ domain_id ], "!" ], operation_name, "(", [ parameters ], ")",
                       [ bindings ] ;
qualifier_interface  = [ domain_id ], "?", operation_name, "(", [ parameters ], ")" ;
parameters    = parameter, { ",", parameter } ;
parameter     = name, [ "?" ] ;
primitive_end = [ "%", domain_list ], NEWLINE ;
domain_list   = "[", domain_id, { ",", domain_id }, "]" ;
```

`name` is a bare identifier or a backtick-quoted currently legal name. `operation_name` is an existing lowercase word phrase or its quoted spelling. Qualifiers use the same proposed naming syntax, with registry validation determining whether they are available. `domain_id` follows the separate, case-sensitive domain identifier rules in section 11. String token rules are in section 4. Trailing commas and comments are excluded initially; if added later, specify their lexical rules rather than accepting them accidentally.

The parser distinguishes an empty primitive definition from a derived definition by the presence of an indented suite after the header newline. An indented body is never consumed as an empty declaration followed by stray statements. An explicit `%[...]` rules out a suite. A final logical statement or declaration may end at end-of-file without a physical newline.

Markers remove the earlier keyword collisions: `! next round()` is an imperative call, while bare `next round` is a loop control. `? is(...)` invokes a qualifier, while `! is(...)` would invoke a separately registered imperative. Calls supply positional or named values; declaration headers list parameter names. The prefix domain is delimited by `!` or `?`, so `simulation! move(...)` needs no extra separator. `@` is subject grounding, not a conditional alias; bare `and` is not a conjunction alias; `primitive(...)` is not a declaration alias. Keep `if`, `not`, `break`, `next round`, `skip round`, `with`, and `in` in their documented roles. Natural-language operation names and string payloads may still contain these words.

## 17. Migration and acceptance

1. Define `plainorm-v1` explicitly. Any optional Simnorm compatibility adapter must select `simnorm-en-v0` separately. A parse error must not silently switch dialect or execute a different interpretation.
2. For unambiguous legacy expressions, preserve the existing semantic AST. Add domain qualification and resolved operation identity metadata, plus a subject-grounding node and scoped execution context for Plainorm. Do not discard these distinctions during lowering. Preserve `Step`, `Arg`, `Ref`, `Group`, `Gate`, `Check`, `Cond`, `Loop`, and each `Control.kind`. Literal quote style may be normalized separately from literal content.
3. Add a deterministic renderer and converter. Canonicalize alias spellings such as `[+]` and `+{}` while preserving their control kind. Keep old source text and provenance when exact textual round trips matter.
4. Keep a source map from new text to AST nodes. Preserve step ordering, parent links, argument roles, continuation positions, and evidence references, including active subject identity. Suspended continuations also retain their subject-context stack. New executions still receive new plan identities; equivalent text does not mean the same execution instance.
5. Use the old canonical renderer for legacy-compatible fingerprints only where domain resolution leaves meaning unchanged. For new domain-qualified expressions and lexically bound definitions, version the serialization and fingerprint scheme to include resolved domain identities; equal unqualified text must not merge different operations. Persist dialect metadata with plans, snapshots, lemma bodies, and replay records; old records remain readable.
6. Add a definition-file loader for `:=`, retaining current primitive bindings and lemma registry records. Resolve defining domains and explicit membership, build domain vocabulary exports, and link derived bodies in their defining domains. Extend mount preflight to deduplicate shared operation identities while rejecting conflicting bindings and preserving resource ownership. Bind the three existing judgements through a qualifier registry before enabling additional registered qualifiers. Do not infer new implementations from declarations. Preserve the current judgement-specific missing-value rules.
7. Inventory all text consumers: signatures, model frameworks, corpus plans, lemma expansions, nested executable strings, graders that match trace text, CLI display, dynamic knowledge, and saved continuations. A new parser alone is insufficient.
8. Check old/new equivalence on deterministic fixtures before any model trial: calls and bindings, raw payloads, every control form, nested loops, unbound values, failure propagation, suspension/resumption, and trace identities. Verify semantic round trips and old artifact replay. Validate definitions separately: empty and explicit primitive forms, indentation, required/optional parameters, missing implementations, duplicate names, qualifier namespaces, lemma inputs/outputs, and rejection of derived qualifier bodies. Check defining-domain inference, owner inclusion, invalid IDs/lists, qualified selection, ambiguous unqualified calls, lexical binding under a different caller domain, availability through either domain, registration once when both mount, conflicting identities/bindings, and unchanged resource cleanup. Check subject resolution, fixture compatibility, nested restoration on normal and nonlocal exits, lexical domain versus inherited subject, default/neutral behavior, and continuation restoration without subject substitution. Check `if` blocks and control guards, ordered `&` short-circuiting, and rejection of retired control/declaration spellings outside literals. Reject unsupported extensions clearly.
9. Then compare model-generated plans under a fixed model/configuration on representative held-out tasks. Measure syntax errors, invalid roles, reference errors, token usage, task completion, and regressions. Readability is a design judgment; performance gains need evidence under the repository's Evolve process.

The planned implementation covers the source English execution grammar plus the definition loader, qualifier registry, domain resolution, and subject grounding described here. These are explicit additions, not just different punctuation. Broader-family constructs stay documented extension candidates until their semantics and runtime support are defined. Simnorm remains the compatibility reference; Plainorm has its own repository and can evolve independently. This design does not modify the source Simnorm runtime, frameworks, or corpus.

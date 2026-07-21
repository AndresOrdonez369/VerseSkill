---
name: verse-lang
description: >-
  Authoritative reference for the Verse programming language (Epic Games' language for
  UEFN / Unreal Editor for Fortnite, Scene Graph, and the metaverse). Use this skill
  WHENEVER the task involves writing, reading, reviewing, debugging, translating, or
  explaining Verse code — even if the user only says "Verse", mentions a .verse file,
  UEFN, Fortnite creative/island scripting, Scene Graph components, verse_devices, or
  pastes code with tell-tale Verse syntax: effect specifiers in angle brackets such as
  computes / reads / writes / transacts / decides / suspends, the ':=' definition operator,
  failable square-bracket calls, the '?' query operator, the option / array / map brace
  constructors, the 'set' keyword, the concurrency keywords sync / race / rush / branch /
  spawn, or 'var live'. Verse is recent and under-represented in training data, so DO NOT
  answer Verse questions from memory — consult this skill's reference files first. Trigger
  it proactively whenever Verse is plausibly in scope.
---

# Verse Programming Language

Verse is a multi-paradigm language (functional + logic + imperative) created by Epic Games
for scripting gameplay in **UEFN (Unreal Editor for Fortnite)**, the **Scene Graph**, and,
long-term, "the metaverse." It is young and evolving, so its exact syntax and semantics are
**not reliably in your training data**. Treat the files in `references/` as ground truth and
read the relevant one before writing or judging Verse code. They are the **full text of the
official *Book of Verse*** — every chapter reproduced verbatim — plus a few team additions
(`golden_example.md`, `team_style_guide.md`) and a distilled syntax/examples chapter
(`19_syntax_and_examples.md`). When the cheat sheet below and a reference file disagree, the
**reference file wins**.

Three design principles shape everything:
- **It's just code** — concepts that need special syntax elsewhere are ordinary Verse constructs.
- **Just one language** — the same constructs run at compile-time and run-time; there is no preprocessor.
- **Metaverse first** — strong backward-compatibility guarantees and an effect system that makes concurrency and untrusted code safe.

## How to use this skill

1. Skim the cheat sheet and "Common mistakes" below for the mental model.
2. For anything beyond the basics, **open the relevant reference file** — don't reconstruct
   details from memory. Each reference is a chapter of the Book of Verse.
3. `references/concept_index.md` is a searchable index mapping concepts → the chapter (and
   anchor) that defines them. Use it when you're unsure which file to read.
4. For anything about **code style, quality, idioms, or code review**, treat
   `references/team_style_guide.md` as authoritative (see "Code quality" below). It layers the
   team's standards on top of the language rules and is the bar this user's code must clear.
5. When you need to confirm **exact syntax** (the several comment forms, string interpolation)
   or want a **complete multi-feature program to model** rather than an isolated snippet, open
   `references/19_syntax_and_examples.md`.

## Code quality & the team style guide

`references/team_style_guide.md` is the authority on **style and quality** — it sits on top of the
language rules in the other references and is what separates code that merely compiles from code that
passes this team's review. Apply these rules whenever you write, refactor, or review Verse here:

- **Expression-oriented:** prefer `if` / `case` / `for` / `block` *as values* over imperative `var` +
  mutation. An empty `var` filled by an imperative loop, where `Array := for (X : Xs, Cond) { … }` would
  do, is an auto-reject.
- **Failure over sentinels/booleans:** functions that can fail use `<decides>`; never return `-1`/magic
  values or `IsSuccess` booleans. Consume failure with `if` / `?` / `option`. Absence is `?T` / `option{}`,
  unwrapped via `if (V := X?)`.
- **`<transacts>` only when earned:** declare it when a function mutates state **and** can fail (for
  rollback); keep pure functions `<computes>`. Don't add it "just in case."
- **Decouple via interfaces:** depend on `interface` contracts, not concrete classes, when multiple actors
  exist; inject dependencies via `@editable`/parameters, not global/nested lookups.
- **Concurrency safety:** pick the right primitive; **no infinite async loop without a `Sleep()` or event
  `await`**; `<suspends>` tasks must be cancelable; every `Subscribe` needs a matching `Unsubscribe`.
- **Events vs handlers:** events take the `Event` suffix (never an `On` prefix); handlers take the `On` prefix.
- **`@editable` = design-time config only**, never runtime state. Optional `@editable` devices (`?device`)
  must be unwrapped safely.
- **Immutable by default:** no `var` unless mutation is genuinely required. Naming: types `snake_case`;
  functions/methods/vars/constants and **enum values** `PascalCase`.

### Code review mode

When the user asks you to review Verse (or pastes Verse for feedback), don't just eyeball it — **open
`references/team_style_guide.md` and check the code against its §11 Code Review Checklist**, plus the
language-correctness rules in this file (effect specifiers, `[]` vs `()`, failure contexts). Group findings:

1. **Auto-reject** — violations of style-guide §10 (these block the merge), each with the offending line and the fix.
2. **Should fix** — correctness or idiom problems that aren't auto-reject.
3. **Nits** — formatting/naming polish.

Cite the specific rule (e.g. *"§5: handle `<decides>` with `if`/`?`/`option`"*) so the user can trace it, and show the corrected Verse.

For a worked, review-passing reference, see `references/golden_example.md`: a complete UEFN device (an enemy wave spawner) that applies every style-guide rule at once, with notes mapping each decision back to its rule. Read it when you want a concrete model of "what good looks like end-to-end," when writing a new device from scratch, or to show the user a corrected idiom in full context rather than as a fragment.

### Reference map (read the file that matches the task)

| Topic | File |
|---|---|
| **Code style, quality, idioms & code-review checklist (team standard — apply always)** | `references/team_style_guide.md` |
| **Golden example: a complete, review-passing UEFN device (read for "what good looks like" / writing a new device)** | `references/golden_example.md` |
| Philosophy, full worked example, naming & formatting, comment styles, syntactic styles | `references/00_overview.md` |
| Everything-is-an-expression, literals, identifiers, lambdas, `type{}` | `references/01_expressions.md` |
| Primitives: `int`, `float`, `rational`, `logic`, `char`/`char32`, `string`, `any`, `void`, math fns | `references/02_primitives.md` |
| Containers: `option`/`?t`, `tuple`, `array`/`[]t`, `map`/`[k]v`, weak maps | `references/03_containers.md` |
| Operators & precedence (arithmetic, comparison, logical, assignment) | `references/04_operators.md` |
| Mutability: `var`, `set`, references, state management | `references/05_mutability.md` |
| Functions: parameters, named args, return values, overloading, higher-order, `where` | `references/06_functions.md` |
| Control flow: `if`/`then`/`else`, `for`, `loop`, `case`, `first`, `block`, `break`/`continue`, `defer` | `references/07_control.md` |
| The failure system: failable expressions, failure contexts, `?`, speculative execution/rollback | `references/08_failure.md` |
| Structs (value types) & enums (named values), persistable variants | `references/09_structs_enums.md` |
| Classes & interfaces: inheritance, overriding, constructors/archetypes, parametric classes, variance | `references/10_classes_interfaces.md` |
| Type system: subtyping, casting, type predicates/metatypes, `where` constraints | `references/11_types.md` |
| Access specifiers: `public`/`internal`/`protected`/`private` | `references/12_access.md` |
| Effects: every effect specifier, what each permits, capability declarations | `references/13_effects.md` |
| Concurrency: `sync`, `race`, `rush`, `branch`, `spawn`, tasks, async, cancellation | `references/14_concurrency.md` |
| Live variables: `var live`, reactive recomputation, `when` | `references/15_live_variables.md` |
| Modules & paths: `module`, `using`, qualified names, the global namespace | `references/16_modules.md` |
| Persistable types: save/load, `weak_map(player, t)`, module-scoped persistent vars | `references/17_persistable.md` |
| Code evolution: versioning, `@deprecated`/`@experimental`/`@available`, breaking changes | `references/18_evolution.md` |
| Syntax forms (every comment style, string interpolation) & complete real-world programs (inventory/economy system, player via composition, real `UnrealEngine.digest.verse` module paths) | `references/19_syntax_and_examples.md` |

---

## Syntax quick reference

This is an orientation, not the spec. For exact rules, read the reference file noted in each section.

### Bindings & assignment — `:=` vs `:` vs `=` vs `set`
`=` is overloaded; this trips people up the most.
```verse
X := 42                 # define an immutable binding (also how you define types/functions/classes)
Items:[]int             # `:` introduces a TYPE annotation
var Score:int = 0       # `var` makes a MUTABLE variable; `=` here is initialization
set Score = 10          # `set` MUTATES an existing var; bare `=` cannot reassign
set Score += 5          # compound assignment
Add(X:int, Y:int):int = X + Y   # `=` also introduces a function/method BODY
if (Name = Other) {}    # inside a failure context, `=` is the failable EQUALITY test
```
See `references/05_mutability.md` (var/set) and `references/04_operators.md` (`=` as comparison).

### Naming conventions (enforced by convention, pervasive in the docs)
- **Types** — classes, structs, enums, interfaces, modules: `snake_case` (`game_item`, `inventory_system`).
- **Functions, methods, fields, variables, locals**: `PascalCase` (`TakeDamage`, `Health`, `CurrentWeight`).
- **Enum values**: `PascalCase` (`game_state.MainMenu`, `team_id.Blue`) — matches Epic's built-in enums and the team standard. The enum *type* itself is `snake_case`.
- `Self` refers to the current instance inside a method.

### Effect specifiers — declared in `<…>` after the parameter list
A function's effects state what it may do beyond returning a value. Pure by default-ish; you widen with specifiers. Common ones:
```verse
PureCompute()<computes>:int = 2 + 2              # no side effects
ReadState()<reads>:int = SomeField               # may read mutable state
Mutate()<writes>:void = set SomeField = 1        # may write state
Make()<allocates>:thing = thing{}                # may allocate unique values
Update()<transacts>:void = set Score += 10       # full transactional heap access (read+write+allocate, rollback-safe)
Check()<decides>:void = X > 0                     # MAY FAIL (see failure system)
Wait()<suspends>:void = Sleep(1.0)               # async; may take time / be cancelled
```
Others include `<converges>`/`<diverges>` (termination), `<predicts>`/`<dictates>` (client/server). **Do not guess the precise rules or which effects subsume which** — read `references/13_effects.md`.

### Failure & options — Verse's signature feature
Failure is control flow, not exceptions. An expression either *succeeds* (yields a value) or *fails* (yields nothing). Failable code may only appear in a **failure context** (the condition of `if`, the filter of `for`, operands of `and`/`or`, `case` guards, etc.).
```verse
# Calling: [] = the call may FAIL; () = the call must SUCCEED
ValidateInput[Data]     # failable call
ProcessData(Data)       # non-failable call
Arr[0]                  # indexing is FAILABLE (out-of-bounds fails) -> needs a failure context

# `?` query operator
Opt:?int = option{5}    # ?int is "optional int"; option{5} is Some(5); false is the empty optional
Value := Opt?           # extract the value, or FAIL if empty
false?                  # always fails (useful as a deliberate failure)

# `if` as the basic failure handler; speculative execution rolls back on failure
if (TrySomething[]):
    # committed: changes made by TrySomething are kept
else:
    # rolled back: changes are undone automatically
```
This is the most important chapter to actually read: `references/08_failure.md` (and optionals in `references/03_containers.md`).

### Control flow — four interchangeable syntactic styles
Braced, indented (`:`), inline (`then`/`else`), and dotted (`.`) forms all mean the same thing.
```verse
R := if (Score > 90) { "A" } else { "B" }          # braced
R := if (Score > 90): "A" else: "B"                # indented (4-space indent)
R := if (Score > 90) then "A" else "B"             # inline
for (Item : Inventory): Process(Item)              # for-loop (also an expression: collects values)
for (X : Arr, X > 0): X                             # the 2nd clause is a failure FILTER
loop: { if (Done[]) { break } }                     # infinite loop + break
case (Rarity):                                      # pattern matching
    item_rarity.Common => 1.0
    _ => 5.0                                         # _ is the wildcard
```
See `references/07_control.md`.

### Containers
```verse
A:[]int = array{1, 2, 3}        # array literal
M:[string]int = map{"a"=>1}     # map literal
T:tuple(int, string) = (1, "x") # tuple
O:?int = option{7}              # optional (false == empty)
A[0]   M["a"]                   # element access is FAILABLE
```
See `references/03_containers.md`.

### Structs, enums, classes, interfaces
```verse
direction := enum { North, East, South, West }      # enum

stats := struct<persistable>:                        # struct = value type (copied)
    Damage:float = 0.0
    Weight:float = 1.0

game_item := class<final><unique><persistable>:      # class = reference type
    Name:string                                      # field (no default -> required at construction)
    Rarity:direction = direction.North
    GetValue()<transacts><decides>:int =             # method with effects, may fail
        Floor[Stats.Value]

# Construction uses an ARCHETYPE with `:=` for each field:
Sword := game_item{ Name := "Rusty", Rarity := direction.East }
Empty := stats{}                                     # all-defaults
```
Specifiers (`<final>`, `<unique>`, `<abstract>`, `<persistable>`, `<concrete>`, access like `<public>`) attach to the definition. Read `references/09_structs_enums.md` and `references/10_classes_interfaces.md`.

### Functions, lambdas, higher-order
```verse
Add(X:int, Y:int)<computes>:int = X + Y
Double := (X:int) => X * 2                            # lambda
# function-typed parameter via type{}:
Filter(P:type{_(:int)<decides>:void}):[]int = for (X : Data, P[X]) { X }
```
See `references/06_functions.md` and `references/01_expressions.md`.

### Concurrency — structured by default
Only usable from a `<suspends>` context. The four structured forms differ in *when they finish*:
```verse
sync:    { A(); B() }     # run concurrently, wait for ALL
race:    { A(); B() }     # run concurrently, take the FIRST to COMPLETE, cancel the rest
rush:    { A(); B() }     # take the first to COMPLETE, but losers KEEP RUNNING (not cancelled)
branch:  { A(); B() }     # fire-and-forget inside structure: continue immediately; auto-cancelled when the enclosing scope exits
spawn { LongTask() }      # unstructured: fire an independent task
```
Read `references/14_concurrency.md` before writing any of these — semantics (cancellation, results) are subtle.

### Live variables & reactivity
```verse
var MaxHealth:int = 100
var Damage:int = 0
var live Health:int = MaxHealth - Damage   # recomputes automatically when deps change
when (Health < 25): Warn()                  # reactive trigger
```
See `references/15_live_variables.md`.

### Modules, comments, string interpolation
```verse
using { /Verse.org/Simulation }            # import
MyModule := module: { … }                   # define a module

X := 1  # line comment
Y := 2 <# inline block comment #> + 3       # <# … #> blocks NEST and may sit inline
"Health is {Health}/{MaxHealth}"            # string interpolation with { }
```
Comment styles (line, inline-block, indented `<#>`) are in `references/00_overview.md` and, with every form side by side, in `references/19_syntax_and_examples.md`; modules in `references/16_modules.md`.

---

## Common mistakes to avoid

These are the errors most likely when generating Verse from a mainstream-language mindset (C#, C++, JS, Python). Verify against the references rather than trusting intuition.

- **Calling a failable function with `()`** (or a non-failable one with `[]`). `[]` means "this may fail," `()` means "this must succeed." Array/map indexing is failable → it needs `[]` *and* a failure context.
- **Using a failable expression outside a failure context.** `Arr[0]`, `Opt?`, `X = Y`, and `<decides>` calls only compile inside an `if` condition, a `for` filter, `and`/`or`, `case`, etc. Wrap them.
- **Reassigning with `=` instead of `set`.** Bare `=` defines/initializes or tests equality; mutation always uses `set`, and the target must be a `var`.
- **Confusing `:=`, `:`, and `=`.** `:=` defines an immutable binding (and types/functions/classes); `:` annotates a type; `=` introduces a body / initializes a var / is failable equality. (See the bindings section above.)
- **Treating `struct` like `class`.** Structs are value types (copied, no identity); classes are reference types. `<unique>` gives a class reference-equality semantics.
- **Guessing effect specifiers.** Don't invent which effect a function needs or assume one implies another — open `references/13_effects.md`. Wrong/missing specifiers are a top compile error.
- **Wrong naming case.** Types are `snake_case`; functions/methods/fields/locals are `PascalCase`. Mixing these up is a giveaway of non-idiomatic Verse.
- **Using `null`/`nil` or exceptions.** There is no null and no try/catch. Absence is `option` (`false` = empty, `option{x}` = present); errors are modeled with the failure system.
- **Assuming concurrency primitives behave like threads/async-await elsewhere.** `race` vs `rush` vs `sync` vs `branch` vs `spawn` have specific completion/cancellation semantics — read `references/14_concurrency.md`.
- **Inventing standard-library / UEFN APIs.** This skill documents the *language*, not the full UEFN/Scene Graph API surface. If you need a specific device, component, or function signature you're unsure about, say so and point the user to Epic's official Verse API docs rather than fabricating a signature.

## Authority & verification

The references are the official Book of Verse, but it is an **early, frequently-updated draft** and may describe features before public release (some Epic-internal features appear too). For anything time-sensitive, version-specific, or API-surface-specific, recommend the user confirm against Epic's current documentation. When you state a non-trivial Verse fact, prefer to ground it in the specific reference chapter rather than memory.

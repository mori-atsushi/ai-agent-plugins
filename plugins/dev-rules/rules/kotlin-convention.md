---
description: Kotlin idioms — named arguments, function form, null checks, Boolean names, @property docs, and file and nested-class layout
perspectives:
  - readability
paths:
  - "**/*.{kt,kts}"
---

# Kotlin Conventions

## Call sites

- [KC-1] **Same-typed arguments a reader could swap by mistake are named.** Ones in a known
  order, such as `Offset(x, y)`, stay positional.

## Functions

- [KC-3] **An expression-body function declares its return type.**
- [KC-4] **A single-expression function uses an expression body.**
- [KC-5] **No local functions**: extract to a private function or a separate class.
- [KC-6] **A lambda that only calls a constructor is a constructor reference** (`::Foo`).
- [KC-7] **A null check uses `if` or a null-safe scope function, not `when`.**

## Naming

- [KC-12] **A `Boolean` property, parameter, or function reads as an assertion**, in one of
  these forms:
  - a predicate prefix: `isEmpty`, `hasNext`, `canUndo`, `shouldRetry`
  - a third-person verb: `handlesBack`, `containsKey(…)`
  - one of these bare words: `enabled`, `visible`, `selected`, `checked`, `expanded`,
    `closed`. Any other adjective or participle takes a prefix (`isSilent`).

  Not a bare noun or an imperative (`editMode`, `refresh`).

## Comments

- [KC-8] **A constructor property is documented with a class-level `@property` tag**, not an
  inline comment.

## Files and classes

- [KC-9] **A `public` or `internal` extension lives in a file named for its receiver**, such
  as `XxxExt.kt` for `Xxx`. A `private` one may live in the file that uses it.
- [KC-10] **A sealed hierarchy is either all nested in its sealed type or all top-level**, one
  file per subtype. Nest by default; go top-level when a subtype is too large to nest
  readably.
- [KC-11] **A nested class is `inner` only when it needs its outer instance.**

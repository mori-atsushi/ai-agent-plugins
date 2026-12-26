---
description: Architecture, layer boundaries, failure handling, name accuracy and scope, symmetry, call-site intent, cohesion, when and where to share code, and whether an abstraction earns its place
perspectives:
  - design
paths:
  - "**/*.{kt,kts,java,swift,ts,tsx,js,jsx,py,go,rs,rb,dart,c,cc,cpp,h,m,mm,cs,scala}"
---

# Design Rules

## Architecture

- [DS-1] **Business logic and UI concerns live in their own layers.**
  - Computation, rules, and state stay out of UI and view-model code; layout math lives in
    its layout owner.
  - UI concerns stay out of domain models.
  - Business-rule validation, and what a UI control does to a value, stay out of a
    repository: `saveSetting(setting)`, not `toggleMute()`.
- [DS-2] **Dependencies preserve architectural boundaries.** Domain modules do not import UI
  modules, API modules do not import their implementation modules, and public
  signatures do not expose implementation-only dependencies.
- [DS-3] **Module concepts form an acyclic graph.** A concept in module A does not depend on
  module B when a concept in B depends on A.
- [DS-4] **Build-variant code lives in its variant source set.** Debug-only code stays out
  of the main source set.
- [DS-5] **Use cases depend on domain abstractions, not infrastructure.** A repository
  returns resolved data, not resource IDs, file paths, or framework contexts.
- [DS-31] **Another module's data is reached only through its public repository or a use
  case.**
- [DS-32] **A use case combines repositories or stores, or holds real logic.** When it would
  only forward to one repository, the caller takes the repository.
- [DS-33] **Between UI, domain, and data, an argument is data and a result is data or a
  stream of it**, even inside one module: no callbacks, lazy values, or objects with a
  lifecycle. A pure helper such as `map` may still take a function.
- [DS-34] **An object gets its dependencies when it is created, not in later calls**, and lives
  no longer than they do.

## Boundaries

- [DS-6] **A boundary passes values or controlled mutation.** Do not pass a mutable
  collection, observable state, writer, string builder, or collector for the other
  side to write into. Return a value, or wrap the state in a class with named
  operations and a read-only view.
- [DS-7] **States that cannot vary independently have one typed representation**, a sealed
  hierarchy or enum, so an impossible combination cannot be written. This covers nullable
  fields of which at most one is set, and flags that constrain each other: `isLoaded` and
  `isRefreshing`, where refreshing implies loaded, become one `Loading`, `Loaded`,
  `Refreshing` enum.

## Failures

- [DS-8] **Error handling covers only a failure that can plausibly occur at that call site.**
  Any other failure propagates: no `try`/`catch` or fallback value "just in case".
- [DS-9] **An expected failure is converted where it occurs.** Its data-layer owner exposes the
  outcome through its API: `null` or `false` when the caller needs no cause, otherwise a
  sealed type or enum. UI and use cases do not catch lower-layer exceptions to invent
  fallback values.
- [DS-10] **A handler never hides an unrelated failure.** Catch the specific expected
  exception. A handler for `Throwable` or `Exception`, or on a stream, rethrows everything
  else. With no useful recovery, propagate.

## Naming

This section owns whether a name is accurate; spelling and form are readability's.

- [DS-11] **A name says what its value means or what its unit does, without surrounding
  context.**
  - A shared subexpression's name is accurate in every branch that uses it.
  - A class that performs side effects or holds a dependency is named for its role
    (`…Launcher`, `…Repository`, `…Client`, `…Queue`), not like data or a UI element:
    `ReviewFlowLauncher`, not `ReviewCard`. Rename it, or, for a held dependency, split out a
    function that takes the value instead.
  - A `Boolean` the caller sets to turn a behavior on is named for that switch
    (`isTipEnabled`), not for an outcome it leads to (`isTipShown`).
- [DS-26] **A name does not say where it is used**: `hasEditAction`, not `forEditSheet`. A
  callback is named for its event (`onClick`), not for the screen that handles it
  (`onEditSheet`). Only a private function or a local value may name, or rely on, its
  context.
- [DS-12] **A function name describes the operation or its result, not only its input.**
- [DS-13] **A side-effect-free function is named for the value it returns** (`toSummary()`,
  `withBase(…)`), not with a verb that implies mutation (`change…`, `update…`).
- [DS-29] **A function whose body calls a repository, store, network, or file dependency
  has a verb that says so** (`load…`, `fetch…`, `save…`), not the name of a pure conversion
  (`…Of(…)`, `to…()`, a bare noun).
- [DS-14] **A name follows the project's domain glossary** when one exists.
- [DS-15] **A name matches its current scope.** A function that changes one field is not
  `updateRecord`; narrowing, splitting, or moving code renames what it touches.
- [DS-30] **A field, parameter, or local added beside one holding the same kind of value has a
  name that says how the two differ**, and the existing one is renamed in the same change
  when its name does not: `offsetInFile` beside `offsetInLine`, not `absoluteOffset` beside
  `offset`.

## Parallel structure

- [DS-16] **Conceptually parallel modules, classes, and functions use corresponding names,
  nesting, and files.** Only a real difference, such as size or extra state, justifies a
  different structure.

## Call site reads as intent

- [DS-17] **A caller such as a use case or reducer shows what it does, not how.** Deep
  navigation, raw casts, and hand-built nested copies belong behind a named operation
  on the owning type: `root.replaceEntry(key)`, not `root.items[i] as? Group` followed by
  rebuilding each level.

## Responsibilities and cohesion

- [DS-18] **A class has one clear responsibility**: parsing and persistence are separate
  classes. When only a broad name such as `…Manager`, `…Helper`, or `…Util` fits a type,
  split it by the data and callers its members share, and name each part for what it does.
  Keep it whole only when all its members belong together.

## Sharing and placement

- [DS-19] **Code or a constant is shared when it is one responsibility that changes
  together**, not because it looks the same or repeats today. A named value (a size or
  dimension included) is reused or names a shared concept; a one-use value stays at its
  call site.
- [DS-20] **An extracted helper represents one named concern**, with a domain type when that
  makes call sites show intent (`fun Container.findMatchedPairs(): List<MatchedPair>`).
  Caller-specific behavior stays at the caller, even at the cost of a small repetition; do
  not add generics or callbacks solely to unify it.
- [DS-27] **Every abstraction provides a current benefit.** An interface or wrapper with one
  use needs a reason to exist; inline a wrapper that only bundles caller-specific
  steps such as exception handling, logging, and fallback values.
- [DS-21] **Code shared by sibling files lives in neither of them**, but in its own file or a
  shared file named for the concept.
- [DS-22] **Shared behavior lives with its owning type.** A helper for one domain object is
  usually a member or extension on that type.
- [DS-23] **Logic is placed by reuse.** Logic stays private, next to its user, until a second
  user exists. Shared queries and predicates, cross-module logic included, have one owner in
  the shared layer.
- [DS-24] **A duplicated calculation moves verbatim.** Keep its types: re-deriving an integer
  from a float can change rounding.

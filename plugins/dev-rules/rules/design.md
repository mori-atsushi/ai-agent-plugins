---
description: Architecture, layer boundaries, failure handling, name accuracy and scope, symmetry, call-site intent, cohesion, when and where to share code, and whether an abstraction earns its place
perspectives:
  - design
paths:
  - "**/*.{kt,kts,java,swift,ts,tsx,js,jsx,py,go,rs,rb,dart,c,cc,cpp,h,m,mm,cs,scala}"
---

# Design Rules

## Architecture

- [DS-1] **Business logic and UI concerns live in their own layers.** Computation, rules,
  and state stay out of UI and view-model code (layout math lives in its layout
  owner, not a UI component); UI concerns stay out of domain models; business-rule
  validation lives outside a repository, and so does what a UI control does to a value
  (`saveSetting(setting)`, not `toggleMute()`).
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
- [DS-33] **Calls between UI, domain, and data carry only data**, even inside one module: no
  callbacks, lazy values, or objects with a lifecycle. A returned stream of data is fine, and
  so is a function passed to a pure helper such as `map`.
- [DS-34] **An object gets its dependencies when it is created, not in later calls**, and lives
  no longer than they do.

## Boundaries

- [DS-6] **A boundary passes values or controlled mutation.** Do not pass a mutable
  collection, observable state, writer, string builder, or collector for the other
  side to write into. Return a value, or wrap the state in a class with named
  operations and a read-only view.
- [DS-7] **States that cannot vary independently have one typed representation**: a sealed
  hierarchy or enum, so an impossible combination cannot be written. This covers nullable
  fields of which at most one is set, and flags that constrain each other, such as
  `isLoaded` and `isRefreshing` where refreshing implies loaded: one `Loading`, `Loaded`,
  `Refreshing` enum. State whose every combination is valid stays separate.

## Failures

- [DS-8] **Error handling covers a failure that can plausibly occur at that call site.** A
  trusted call gets no `try`/`catch` or fallback value "just in case"; an unexpected
  failure propagates.
- [DS-9] **An expected failure is converted where it occurs.** Its data-layer owner catches
  only the expected exception type and exposes the outcome through its API: `null`
  or `false` when the caller needs no cause, otherwise a sealed type or enum. UI and use
  cases do not catch lower-layer exceptions to invent fallback values.
- [DS-10] **Broad handlers do not hide unrelated failures.** Avoid catching `Throwable` or
  `Exception`, and filter a stream's error handler to the expected upstream failure,
  rethrowing the rest. With no useful recovery, propagate.

## Naming

Spelling and form (abbreviations, boolean form) are readability's; this
section owns whether a name is accurate.

- [DS-11] **A name says what its unit computes or does without surrounding context.** A
  shared subexpression's name stays accurate in every branch that uses it. A class that
  performs side effects is named for its role as a service (`…Launcher`, `…Repository`,
  `…Client`, `…Runner`, `…Queue`), not with a name that reads as data or a UI element
  (`…Card`, `…Dialog`, `…Sheet`): a wrapper that starts the Play review flow is
  `ReviewFlowLauncher`, not `ReviewCard`. A class that holds a dependency gets no
  data-like name either: rename it for its role, or split out a function that takes the
  value instead. A `Boolean` the caller sets to turn a behavior on is named for that switch
  (`isTipEnabled`), not for an outcome it leads to (`isTipShown`), which reads as a state
  the code derives from what happened.
- [DS-26] **A name says what its value means or what its unit does, not where it is
  used**: `hasEditAction`, not `forEditSheet`. A callback named for the event it handles
  (`onClick`), not for the screen that handles it (`onEditSheet`), is not a use site. For
  a private function or a local value, which is visible only inside the context it names,
  this relaxes DS-11: it may name that context.
- [DS-12] **A function name describes the operation or its result, not only its input.**
- [DS-13] **A side-effect-free function is named for the value it returns** (`toSummary()`,
  `withBase(…)`), not with a verb that implies mutation (`change…`, `update…`).
- [DS-29] **A function whose body calls a repository, store, network, or file dependency
  is named with a verb that says so** (`load…`, `fetch…`, `read…`, `save…`), not like a
  pure conversion (`…Of(…)`, `to…()`, a bare noun), which a reader takes as free to call
  and safe to reorder.
- [DS-14] **A name follows the project's domain glossary** when one exists.
- [DS-15] **A name matches its current scope.** A function that changes one field is not
  `updateRecord`; narrowing, splitting, or moving code renames what it touches.
- [DS-30] **A name added beside one holding the same kind of value says how the two
  differ**, such as where a position is counted from or which unit a size is in. This
  covers a field, parameter, or local. When the existing name does not say how it differs
  from the new one, rename it in the same change: not `absoluteOffset` beside `offset`,
  but `offsetInFile` beside `offsetInLine`.

## Parallel structure

- [DS-16] **Conceptually parallel code uses corresponding names, nesting, and files.** This
  covers analogous modules, classes, and functions. Only a real
  difference, such as size or extra state, justifies a different structure.

## Call site reads as intent

- [DS-17] **A caller such as a use case or reducer shows what it does, not how.** Deep
  navigation, raw casts, and hand-built nested copies belong behind a named operation
  on the owning type.

  ```kotlin
  // Bad — the caller spells out the mechanism
  val group = root.items[itemIndex] as? Group ?: return root
  val slot = group.slots.getOrNull(0) ?: return root
  // ... mutate, then rebuild Slot / Group / Root by hand

  // Good — the caller reads as intent
  group.slots.foldIndexed(root) { slotIndex, current, _ ->
      current.replaceEntryWithPlaceholder(key, slotIndex)
  }
  ```

## Responsibilities and cohesion

- [DS-18] **A class has one clear responsibility.** Parsing and persistence are separate
  classes.
- [DS-28] **A type that only a broad name such as `…Manager`, `…Helper`, or `…Util` fits
  is split by cohesion first.** Group its members by the data and callers they
  share, and give each group a type named for what it does. Keep one type only when its
  members belong together.

## Sharing and placement

- [DS-19] **Share behavior, not matching code.** Extract repeated computation or conditions
  when they are one responsibility that should change together. Two or three similar
  call sites stay separate when each owns its behavior or may evolve independently;
  a caller count or a few repeated lines alone do not justify extraction. Constants
  are the same: do not share one because the values coincide today. A named value
  (a size or dimension included) is reused or names a shared concept; a one-use
  value stays at its call site.
- [DS-20] **An extracted helper represents one named concern.** Keep caller-specific
  behavior at the caller, even at the cost of a small repetition. Do not introduce generics or callbacks solely to unify such
  processing.
- [DS-27] **Every abstraction provides a current benefit.** An interface or wrapper with one
  use needs a reason to exist; inline a wrapper that only bundles caller-specific
  steps such as exception handling, logging, and fallback values.
- [DS-21] **Code shared by sibling files lives in neither of them**, but in its own file or a
  shared file named for the concept.
- [DS-22] **Shared behavior lives with its owning type.** A helper for one domain object is
  usually a member or extension on that type, so consumers do not recompute it.
- [DS-23] **Logic is placed by reuse.** Shared queries and predicates, cross-module logic
  included, have one owner in the shared layer; one-off logic stays private, next to
  its user. Promote it only once a second user
  actually exists.
- [DS-24] **A duplicated calculation moves verbatim.** Keep its types: re-deriving an integer
  from a float can change rounding.
- [DS-25] **A shared calculation names its concept,** with a domain type when that makes call
  sites show intent (`fun Container.findMatchedPairs(): List<MatchedPair>`).

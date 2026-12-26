---
description: Kotlin package structure, visibility, value and sealed models, function contracts, and exception handling
perspectives:
  - design
paths:
  - "**/*.{kt,kts}"
---

# Kotlin Design Rules

## Packages

A reader finds a file by predicting its package from what the file does.

- [KD-17] **A parent package holds the abstract procedure; its child packages hold the
  implementation details.** The parent uses its children; a child does not depend on its
  parent, and packages form no cycle.
- [KD-18] **Sibling files and packages sit at one level of abstraction**: a package does
  not mix entry points with the helpers they use.
- [KD-19] **A package holds about 5–20 files.** Split a package of more than 20 files by
  concern. Merge a package of one or two files into its parent unless it is a separate
  concern.

## Visibility

- [KD-1] **Visibility is no wider than its callers require**: `private` first, `internal` for
  other files in the module, `public` only for another module.
- [KD-2] **The app module and tests do not use `internal`**, since nothing outside them can
  reference it. There, `public` is what KD-1 allows for other files.
- [KD-3] **A member of an `internal` or `private` class omits a modifier that would repeat the
  class's visibility.** It may narrow further to `private`.
- [KD-4] **A `private` extension with one call site lives at file level or in a `private
  companion object`.**
- [KD-5] **A test reaches code through the public API or a narrower class extracted for it.**
  Only when neither works, widen the production visibility and annotate it with
  `@VisibleForTesting(otherwise = VisibleForTesting.PRIVATE)`.
- [KD-23] **A class that registers itself for events implements the callback interface, such
  as `DefaultLifecycleObserver`, only when being that callback is its whole job.** Otherwise
  a `private` nested class implements it and forwards each event to a lambda, so that no
  holder of the outer class can call `onStop()`.
- [KD-25] **A public interface holds only what another module calls, or a planned caller will.**
  A caller is planned when an open issue or plan adds it soon, the signature alone shows how
  the member is used, and the member is not shaped to that caller's internals. In-module
  callers, use cases included, take the `internal` class, or an `internal` interface it also
  implements when their test needs a fake.

## Types and models

- [KD-6] **`Any` appears only where a function genuinely erases the type**, such as generic
  logging; otherwise use a specific type, generic, or sealed hierarchy.
- [KD-7] **A `data class` is a value object.** A class holding mutable state, callbacks, or
  behavior beyond equality and copying is a regular class.
- [KD-8] **A function-type parameter forwarded through two or more classes or layers is a
  named type, not a lambda**, since any function of the same shape could be swapped in:
  an `interface` (a `fun interface` when it has one method) when tests substitute a fake,
  otherwise a plain class. Compose event callbacks such as `onClick` stay lambdas;
  [CD-8](compose-design.md) says when to merge them.
- [KD-20] **A parameter is never a `suspend` function type**, with or without a receiver.
  It hides whose coroutine runs it and who cancels it; take an `interface` or class with a
  `suspend` function.
- [KD-21] **A lambda parameter's name says what it does and what it returns.** When it cannot,
  as in `requestReview: () -> Boolean` (what does `true` mean?), take an `interface` or
  class, or, for a lambda used within one class, state the return value in the KDoc.
- [KD-22] **A value fixed per enum entry is a constructor property of the enum when the enum's
  own layer owns it**, not a `when` in a separate function. A value another layer owns, such
  as a domain enum's UI label or icon, is a `when` in that layer.
- [KD-24] **A value object gets every value the creating code has when it is created**:
  `createOrder(items, coupon)`, not `createOrder(items).withCoupon(coupon)`. `copy()` only
  derives a changed value from an existing one, such as the next UI state.

## Function contracts

- [KD-14] **A dependency is a constructor or factory parameter, or an extension receiver, not
  another function's argument**, unless only tests pass it and production uses its default.
  A `CoroutineScope` is passed only to create an object, not to call one:
  `createPlayer(scope)`, not `upload(scope)`.
- [KD-27] **Work that outlives its caller runs in an application-wide `CoroutineScope`** that
  its class gets in the constructor.
- [KD-10] **A one-shot result is a `suspend` function, not a `Flow`.** Use `Flow` only where the
  caller needs multiple values over time.
- [KD-11] **A getter property is a cheap derived value**; expensive or stateful work
  (including `@Composable`) is a function.
- [KD-12] **A `suspend` function calls suspend work or implements a suspend API.**
- [KD-13] **A default argument is the parameter's usual or neutral value, such as `null` for
  "none", and at least one production caller relies on it.** Use by previews or tests alone
  does not justify one.

## Errors

- [KD-15] **`runCatching` is not used.** It catches every `Throwable`, including cancellation;
  catch the specific expected exception instead.

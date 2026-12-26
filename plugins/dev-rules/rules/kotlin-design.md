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
- [KD-19] **A package holds about 5–20 files.** Past 20, split it by concern; a package
  of one or two files merges into its parent unless it is a separate concern.

## Visibility

- [KD-1] **Visibility is no wider than its callers require.** Prefer `private`; widen to
  `internal` for other files in the module and to `public` only for another module.
- [KD-2] **`internal` is not used in the app module or in tests** — nothing outside them
  can reference it; use `private`.
- [KD-3] **A member of an `internal` or `private` class omits a modifier only when it would
  repeat the class's own visibility.** Narrowing further with `private` is fine.
- [KD-4] **A one-call-site extension's `private` home** is file level or a `private
  companion object`.
- [KD-5] **Production visibility is not widened for a test** when testing through the public
  API or extracting a narrower class works. Otherwise widen it and annotate it with
  `@VisibleForTesting(otherwise = VisibleForTesting.PRIVATE)`.
- [KD-23] **A class that registers itself for events does not implement the callback
  interface**, such as `DefaultLifecycleObserver`. A `private` nested class implements it and
  forwards each event to a lambda. Otherwise any holder of the class can call `onStop()`,
  and receiving the event mixes with acting on it. A class whose whole job is to be that
  callback implements it directly.
- [KD-25] **A public interface holds only what another module calls.** A member may land
  before its caller when an open issue or plan adds that caller soon, the signature alone
  shows how it is used, and it is not shaped to that caller's internals. In-module callers,
  use cases included, take the `internal` class, or an `internal` interface it also
  implements when their test needs a fake.

## Types and models

- [KD-6] **`Any` appears only where a function genuinely erases the type**, such as generic
  logging; otherwise use a specific type, generic, or sealed hierarchy.
- [KD-7] **A `data class` is a value object.** A class holding mutable state, callbacks, or
  behavior beyond equality and copying is a regular class.
- [KD-8] **A function-type parameter forwarded through two or more classes or layers is a
  named type, not a lambda.** A bare `(String) -> Int` can be swapped with any other
  function of the same shape. Define an `interface` (a `fun interface` when it has one
  method) when tests substitute a fake, and a plain class otherwise. A callback used in
  one place stays a lambda, and so do Compose event callbacks such as `onClick`.
- [KD-20] **A parameter is never a `suspend` function type**, with or without a receiver.
  It hides whose coroutine runs it and who cancels it; take an `interface` or class with a
  `suspend` function.
- [KD-21] **A lambda parameter is named for what it does and what it returns.** When the
  name cannot say it, as in `requestReview: () -> Boolean` (what does `true` mean?), take an
  `interface` or class instead. A lambda used within one class may stay if the parameter's
  KDoc states what it returns.
- [KD-22] **A value fixed per enum entry is a constructor property of the enum**, not a
  `when` over its entries in a separate function, so the value is read where the entry is
  declared. A mapping another layer owns, such as a domain enum's UI label or icon, stays
  a `when` in that layer.
- [KD-24] **A value object gets every value when it is created.** Do not create it and then
  add a value the creating code already has through `copy()` or a `withX()` function:
  `createOrder(items, coupon)`, not `createOrder(items).withCoupon(coupon)`.
  `copy()` is for deriving a changed value from an existing one, such as the next UI state.

## Function contracts

- [KD-26] **A `CoroutineScope` is passed to create an object, not to call one**:
  `createPlayer(scope)`, not `upload(scope)`.
- [KD-27] **Work that outlives its caller runs in an application-wide `CoroutineScope`** that
  its class gets in the constructor.
- [KD-10] **A one-shot result is a `suspend` function, not a `Flow`.** Use `Flow` only where the
  caller needs multiple values over time.
- [KD-11] **A getter property is a cheap derived value**; expensive or stateful work
  (including `@Composable`) is a function.
- [KD-12] **A `suspend` function calls suspend work or implements a suspend API.** Callers
  being `suspend` is not a reason.
- [KD-13] **A default argument is a value that works as the parameter's default in meaning**
  — the usual or neutral case, such as `null` for "none" — **and at least one production
  caller relies on it.** A default that only previews or tests use is not one: they pass
  explicit values. A default that production callers use and only tests override, such as a
  `CoroutineDispatcher`, is fine.
- [KD-14] **A dependency is a constructor or factory parameter, or an extension receiver, not
  another function's argument**, except as the test-overridden default above.

## Errors

- [KD-15] **`runCatching` is not used.** It catches every `Throwable`, including cancellation
  and programming errors; catch the specific expected exception instead.

---
description: Android threading, keeping the Activity out of longer-lived objects, and which Android types pass between layers
perspectives:
  - design
paths:
  - "**/*.kt"
---

# Android Rules

Applies to Android code only.

- [AN-1] **A blocking regular function declares its worker-thread requirement** with
  `@WorkerThread`, or is `suspend` and switches to its own dispatcher.
- [AN-3] **An object that outlives the Activity never receives the Activity or anything tied
  to it**, not even briefly as an argument: `viewModel.purchase(activity)` breaks this.
  - Outlives it: a ViewModel, a singleton, an application-wide module or scope, and the
    coroutines and `Channel`s inside them.
  - Tied to it: its `Context`, `Window`, `View`s, `Lifecycle`, or `LifecycleOwner`, and a
    lambda that captures one. The Application `Context` is not.
  - Instead, the longer-lived object exposes that there is work to do (a `StateFlow`), code
    that lives no longer than the Activity does it (an object the Activity holds,
    `lifecycleScope` with `repeatOnLifecycle`, or an effect reading `LocalActivity`), and
    the result goes back as a plain value.
- [AN-4] **A `Uri`, `File`, or `Bitmap` is data under DS-33; a `Context` is not.** The caller
  does not change or recycle a `Bitmap` it passed.

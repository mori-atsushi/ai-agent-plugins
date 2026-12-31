---
description: Jetpack Compose conventions — file layout, parameter order, naming, and recomposition-friendly reads, effects, and previews
perspectives:
  - readability
paths:
  - "**/*.kt"
---

# Jetpack Compose Conventions

Applies to Compose UI code only: composables and the classes they use.

## Files

- [CC-1] **Each public or internal composable has its own file**, named
  `<MainComposableName>.kt`. Private composables, helpers, and the types its
  parameters use may share it.
- [CC-2] **A composable's file is ordered**: constants, the main composable, classes and
  private helpers (including private composables), then previews.

## Parameters

- [CC-3] **Parameters follow this order:** required, one `modifier: Modifier = Modifier`,
  optional, then a trailing `@Composable` lambda, even one with a default.

## Naming

- [CC-4] **A `Unit`-returning composable is a noun phrase**, whether it emits UI or only runs
  an effect: `ProfileHeaderLayout`, `BackHandler`, not `ShowProfileHeader`,
  `HandleBackPress`.
- [CC-5] **A design-system component has no app or brand prefix**: `DropdownMenu`, not
  `AcmeDropdownMenu`.
- [CC-12] **A class that is not a UI element does not have a name that reads like a
  composable**, such as one ending in `Layout`, `Row`, or `Button`: a class that computes
  positions is `GridGeometry`, not `GridLayout`.
- [CC-10] **A composable's `Boolean` parameter uses the name from the Material component it
  resembles**: `enabled`, `checked`, `isError`, not `isEnabled`. One with no Material
  counterpart follows [KC-12](kotlin-convention.md).

## Recomposition

- [CC-6] **Per-frame animated state is read in a lambda modifier, not the composable body**:
  `Modifier.offset { … }`, `graphicsLayer { … }`, `layout { … }`, or `drawBehind { … }`,
  not `Modifier.padding(bottom = animatedDp)`.
- [CC-7] **A lambda or function reference is not wrapped in `remember`.** Strong skipping
  already memoizes it.

## Effects

- [CC-11] **An effect's API follows from its body**:
  - needs cleanup: `DisposableEffect`
  - suspends, collects, or launches a coroutine: `LaunchedEffect`
  - neither: a keyed `SideEffect(key) { … }`, which starts no coroutine and waits for no
    frame (Compose runtime 1.13 or later)

## Previews

- [CC-8] **A composable that draws something of its own has a preview.** A private one may
  appear in the preview of the composable that uses it instead. A coordinator, which only
  passes values from a `ViewModel` or navigation on, needs none, nor does a composable that
  only arranges its callers' slots.
- [CC-9] **A preview is `private` and named `<ComposableName>Preview`**, or
  `<ComposableName><Variant>Preview`.

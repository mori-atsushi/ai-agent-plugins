---
description: Jetpack Compose API shape — what a composable receives, where logic, position, and size live, slots, and interaction semantics
perspectives:
  - design
paths:
  - "**/*.kt"
---

# Jetpack Compose Design Rules

Applies to `@Composable` code only.

## Parameters

- [CD-1] **A composable takes an upstream model only when it uses most of it.** Otherwise the
  caller converts to a narrower data class. When a composable branches on a combination of
  unrelated fields, it takes a sealed type with one case per branch.
- [CD-2] **A composable that draws UI takes loaded values, never their source**, such as a
  `ViewModel`, repository, DataStore, Room DAO, or `Flow`. One that draws nothing may take a
  source: a coordinator, which only passes the values on, a `remember*State` factory, or an
  effect.
- [CD-8] **Three or more callbacks for one component or item that a composable only hands
  down to a child become one action**: `onXAction: (XAction) -> Unit` over a sealed
  `XAction`, so a new action adds a subtype, not a parameter on every layer. Callbacks for
  different components, such as `onBack` and `onOpenSettings`, are not counted together.

## Logic, position, and size

- [CD-3] **A decision beyond a one-line guard moves out of a UI composable** into a plain
  function or a state class the composable only reads.
- [CD-4] **A composable is positioned by its caller**, which passes positioning modifiers
  (`align`, `offset`, …) through `modifier`. When an offset depends on data only the
  composable's layer understands, expose the computation as a plain function the caller
  invokes. Do not make a composable a `BoxScope`/`ColumnScope`/`RowScope` extension just to
  reach a scope-only modifier.
- [CD-5] **A size that depends on the call site is supplied by the caller.** Only a size that
  is the same everywhere, such as a fixed icon size, stays inside the composable.
- [CD-6] **A sibling positioned from a composable's size or offset is a slot of that
  composable**, and one `Layout` places both (as `BottomSheetScaffold` places its snackbar).
  Do not hand the size or offset out to a sibling through a callback, a state holder, or
  `onGloballyPositioned`.

## Semantics

- [CD-7] **An interaction modifier (`clickable`, `toggleable`, …) always has an action.** For
  an optional interaction, make the callback nullable and apply the modifier only when it is
  non-null.

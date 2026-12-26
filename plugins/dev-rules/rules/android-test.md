---
description: Android test environment, and which Compose UI behavior gets a UI test
perspectives:
  - test
paths:
  - "**/*.kt"
---

# Android Test Rules

Applies to Android code only.

- [AT-1] **An Android test runs on Robolectric.** Only behavior that needs a device or
  emulator to show gets an instrumentation test.

## Compose UI tests

- [AT-2] **Compose UI tests cover only a few critical interaction flows** that need the UI
  as a whole.
- [AT-3] **A decision beyond a one-line guard is unit-tested, not UI-tested**, such as a
  branch over several inputs or a state transition. Replace a UI test that pins one with a
  unit test of the code that makes the decision.
- [AT-4] **No UI test for what a composable only renders or forwards**: static text, a
  wired-up callback, a parameter that only toggles what is shown, or the framework's own
  behavior (layout, lazy lists, semantics, a click reaching its handler).

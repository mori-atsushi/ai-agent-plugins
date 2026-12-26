---
description: What deserves a test, test doubles, test form, and refactors under test
perspectives:
  - test
paths:
  - "**/*.{kt,kts,java,swift,ts,tsx,js,jsx,py,go,rs,rb,dart,c,cc,cpp,h,m,mm,cs,scala}"
---

# Testing Rules

## Coverage

- [TS-1] **Non-trivial core logic has tests for its function, branches, and edge cases:**
  domain calculations, state changes, parsing, empty input,
  boundaries, and errors.
- [TS-2] **A component's own branches are tested in its own test.** A caller's test covers
  only what the caller adds.

A test that TS-3 or TS-12 to TS-17 rules out is deleted, or its assertion narrowed to what
is relied on. Except under TS-12, that holds even when no other test covers the same code.

- [TS-3] **No test for code not worth pinning:** the happy path of a trivial
  one-liner; a data holder with no behavior; UI wiring; a class that only delegates a
  call; a class extracted only to test a one-line, self-evident guard; temporary
  behavior that will be replaced rather than extended.
- [TS-12] **No test for what another test already pins:** a near-duplicate of another
  test; rendering output a golden screenshot test already covers (positions,
  dimensions, pixel coordinates).
- [TS-13] **A test pins a constant, a default, or a `when` or lookup table restated entry by
  entry only when a spec fixes the values or something outside the code reads them back** (a
  saved file format, an analytics event name, a wire protocol). Otherwise it copies the code
  under test and fails only when a value is edited on purpose.
- [TS-14] **No test of something other than the project's code:** the language, a
  library, or the framework (a data class's `equals` or `copy`, enum entries), or a test
  double itself.
- [TS-15] **No test that cannot fail:** one with no assertion; one that only checks the
  code does not throw, when not throwing is not its specified behavior; one that only
  checks a result is not null; one that asserts the value a fake was set up to return.
- [TS-16] **An assertion pins only behavior you can name a spec, caller, or user relying
  on**, not an incidental result of the current implementation: the order of a result no
  one depends on, which of equal candidates wins, an error message's exact wording that no
  spec fixes, an internal call's count or order that no caller observes, or an intermediate
  value the result does not expose.
- [TS-17] **No test for an input the code's callers cannot produce** because a guard
  elsewhere rules it out. Only the guard's own test covers that input.

## Test doubles

- [TS-4] **A test uses real implementations by default.** Substitute a dependency only for
  an external system, an expensive operation, logic another module owns, or a
  dependency too complex to construct.
- [TS-5] **A substitute is a fake, not a mock from a mocking library.** For a library's own
  type, use the test double that library publishes, such as AndroidX's
  `TestLifecycleOwner`, adding its test artifact (`…-testing`, `…-test`) when the project
  does not depend on it yet. Otherwise define the dependency as an interface and write the
  fake by hand (`FakeRepository` for `RepositoryImpl`).

## Form

- [TS-6] **Arrange, Act, and Assert are identifiable in each test.** A shared helper may
  extract work within one step, never across steps.
- [TS-7] **A test exercises behavior through a public seam**; it does not call a private
  function.
- [TS-8] **Test-only constructors, factories, and helpers live in test sources**, not
  production code.
- [TS-9] **Related tests sit together**: a new test goes beside the tests for the same
  function or scenario. A test file is named for what it covers, so a test of another class
  or function goes in a file named for that one, even when the two share setup.

## Refactors

- [TS-10] **A behavior-preserving refactor lands green against unchanged assertions first**,
  with tests edited only to compile (a moved type, a renamed function); re-aim them in a
  separate commit. Where a refactor changes behavior, its assertions cover the new behavior.

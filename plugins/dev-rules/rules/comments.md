---
description: When to write a comment, and what documentation and inline comments contain
perspectives:
  - readability
---

# Comment Rules

## General

- [CM-1] **A comment explains what the code itself cannot express.** Remove one that only
  restates the code, such as `// increment counter` above `counter++`.
- [CM-2] **A comment comes only after the code cannot be made clearer.** Improve the code
  first; the comment covers what remains.
- [CM-3] **A comment is as short as possible, in plain English a non-native speaker can
  follow.** Cut every line and word that adds no information.
- [CM-4] **A comment describes current behavior, not history.** The reasoning behind a past
  decision belongs in the commit message.

## Documentation comments

- [CM-5] **A documentation comment says what a caller needs to know:** argument conditions
  (already sorted, non-negative, non-empty), what the return value means, preconditions,
  and implicit behavior the caller depends on (throws when offline, drops duplicates). It
  does not walk through the branches or steps of the body.
- [CM-6] **A documentation comment opens with a short summary of what the code does in the
  normal case.** Tags, such as `@property` or `@return`, and edge cases come after the
  summary, never alone. When the whole comment would only restate the name, write none.
- [CM-7] **A function whose purpose is an action, and that also returns a value, documents
  that value.**
- [CM-8] **A `null` return or nullable property says when it is `null`**, in addition to the
  summary, unless the name or type makes that obvious.
- [CM-9] **A documentation comment describes its own type, not its callers.** Naming a
  related type is fine; a list of callers goes stale.

## Inline comments

- [CM-10] **A workaround, or a non-obvious detail of how the body works, is explained in an
  inline comment**, not in the documentation comment.

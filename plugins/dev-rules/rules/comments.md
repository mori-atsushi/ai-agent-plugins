---
description: When to write a comment, and what documentation and inline comments contain
perspectives:
  - readability
---

# Comment Rules

## General

- [CM-1] **A comment explains only what the code cannot express.** Make the code clearer
  first, and remove a comment that restates it.
- [CM-3] **A comment is as short as possible, in plain English a non-native speaker can
  follow.**
- [CM-4] **A comment describes current behavior, not history.** The reasoning behind a past
  decision belongs in the commit message.

## Documentation comments

- [CM-5] **A documentation comment says what a caller needs to know, not how the body
  works**: argument conditions (already sorted, non-empty), preconditions, what the return
  value means, and implicit behavior the caller depends on (throws when offline, drops
  duplicates).
- [CM-6] **A documentation comment opens with a short summary of what the code does in the
  normal case.** Tags, such as `@property` or `@return`, and edge cases follow the summary,
  never stand alone.
- [CM-8] **Document what a function called for its effect returns, and when any result or
  property is `null`**, unless the name or type makes the `null` case obvious.
- [CM-9] **A documentation comment describes its own type, not its callers.** Naming a
  related type is fine; a list of callers goes stale.

## Inline comments

- [CM-10] **A workaround, or a non-obvious detail of how the body works, is explained in an
  inline comment**, not in the documentation comment.

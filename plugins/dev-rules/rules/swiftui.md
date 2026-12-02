---
description: SwiftUI views — keeping rendering apart from the state a view loads, so previews pass plain data
perspectives:
  - design
paths:
  - "**/*.swift"
---

# SwiftUI Rules

Applies to SwiftUI `View` code only; a path glob cannot narrow further than Swift.

## Previews

- [SU-1] **A view that loads its state through a model, repository, or service renders
  through a view that takes plain values.** The outer view holds the model (`@State`,
  `.task { await model.load() }`) and passes what it shows to a separate view in the
  same file that takes the values alone (`[Item]`, not the model or a repository). A
  nested one is `fileprivate` so a file-scope `#Preview` reaches it. Local UI state
  (a toggle, focus, text being typed) needs no split.
- [SU-2] **A `#Preview` renders that value-taking view with literal values**, not the
  loading view over a stub repository or model written only for the preview: the
  arguments alone show each state (empty, one row, many).

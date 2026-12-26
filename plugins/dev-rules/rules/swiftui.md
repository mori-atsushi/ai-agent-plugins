---
description: SwiftUI views — keeping rendering apart from the state a view loads, so previews pass plain data
perspectives:
  - design
paths:
  - "**/*.swift"
---

# SwiftUI Rules

Applies to SwiftUI `View` code only.

## Previews

- [SU-1] **A view that loads its state through a model, repository, or service renders
  through a view that takes plain values.** The outer view holds the model (`@State`,
  `.task { await model.load() }`) and passes what it shows (`[Item]`, not the model) to a
  separate view in the same file, `fileprivate` when nested.
- [SU-2] **A `#Preview` renders that value-taking view with literal values**, not the loading
  view over a stub written only for the preview. The arguments alone then show each state
  (empty, one row, many).

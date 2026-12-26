---
description: Reusing existing utilities, removing unused code, and redundant checks
perspectives:
  - simplify
paths:
  - "**/*.{kt,kts,java,swift,ts,tsx,js,jsx,py,go,rs,rb,dart,c,cc,cpp,h,m,mm,cs,scala}"
---

# Simplicity Rules

- [SM-1] **Code uses an existing standard-library, framework, imported-library, or named
  project utility when one already expresses the operation** (`chunked`, `groupBy`,
  `fold`, `mapNotNull`).
- [SM-2] **Unused code is removed**: unreachable branches, unused parameters and imports, and
  a function, type, or property with no current or planned caller. A caller is planned when
  an open issue or plan adds it soon, the signature alone shows how the code is used, and the
  code is not shaped to that caller's internals.
- [SM-4] **A null check or cast adds information the type system cannot already prove.**

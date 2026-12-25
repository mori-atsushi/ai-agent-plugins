---
description: Persisted data — keeping it intact on failure, when a failed read may use a default, atomic writes, the store as the single source of truth, and stable stored names
perspectives:
  - design
paths:
  - "**/*.{kt,kts,java,swift,ts,tsx,js,jsx,py,go,rs,rb,dart,c,cc,cpp,h,m,mm,cs,scala}"
---

# Persistence Rules

These rules apply to code that reads or writes stored data: what the app keeps across
launches in databases, preference stores, and its own data files. A cache, rebuilt when
missing, is exempt from PS-1 and PS-2.

- [PS-1] **Never delete, reset, or overwrite stored data to recover from a failure**,
  such as a corrupted file, a failed migration, or a parse error: no corruption handler
  that empties the file, no destructive migration fallback, no delete-and-recreate.
- [PS-2] **When stored data cannot be read, use a default only if it can do no harm.** Log
  the failure either way.
  - **No harm** (a volume, a sort order): use the default, but never save it.
  - **Harm**: stop the work that needs the data and report the failure. For example:
    - The user's content would look empty, and the next save would overwrite it.
    - Something the user turned off would happen, such as sending usage data.
    - The user would be charged again, or lose what they paid for.

  A value never written is not a failure: use its default.
- [PS-3] **A write leaves the old state or the new one, never a mix**: one transaction,
  or write a temporary file and rename it over the old one.
- [PS-4] **The store is the single source of truth.** Write to it and observe it; hold
  no mutable copy, such as a mirror state, an optimistic update, or a pending-write
  flag. Bridge the write delay only for a flicker that was observed and measured.
- [PS-5] **A stored name is a fixed literal**, so a rename in code cannot break stored
  data: a key, column, or serialized name is never derived from a code identifier. In
  Kotlin, a serialized enum case has `@SerialName`, and a serialized sealed subtype an
  explicit discriminator.

# Changelog

All notable changes to `dev-rules` (formerly `review-perspectives`) are documented in
this file.

## [2.8.0] - 2026-12-31

### Changed

- CD-2: a composable that draws UI takes loaded values, never their source, such as a
  `ViewModel` or repository; before, only a `Flow` was ruled out. A coordinator, which draws
  nothing and only passes the values on, may take one.
- CC-8: the preview exception is for a coordinator, not for any screen wired to a
  `ViewModel` or navigation.

## [2.7.0] - 2026-12-31

### Added

- CC-12: a class that is not a UI element does not have a name that reads like a composable.

## [2.6.1] - 2026-12-26

### Changed

- Harness perspective item 2: dependencies between harness files point one way. Two files
  that each need the other to be acted on are a finding; a skippable related link is not.

## [2.6.0] - 2026-12-26

### Changed

- The rules are shorter and meant to give the same verdicts: self-evident sentences and
  copies of another rule are gone, and an exception is written as part of the rule's own
  condition where possible. For example, KC-3 asks an expression-body function for its return
  type, in place of every function "except a block-body function returning `Unit`".
- Wording that could be read two ways now has one reading: small value types and enums count
  toward GN-8's one class per file; in the app module a declaration other files use is
  `public` (KD-2); a member does not repeat its class's `internal` (KD-3); a handler for
  `Throwable` is fine when it rethrows (DS-10).

### Removed

- Merged into another rule: CM-2 into CM-1, CM-7 into CM-8, DS-25 into DS-20, DS-28 into
  DS-18, KD-26 into KD-14, and TS-11 into TS-10.
- KC-2 (a value without reassignment is a `val`): self-evident.

## [2.5.1] - 2026-12-26

### Changed

- SM-2: a function, type, or property may land before its caller when the caller is planned
  soon and the use is clear from the signature. KD-25 allows the same in a public interface.

## [2.5.0] - 2026-12-26

### Added

- DS-31 to DS-34: how another module's data is reached, when a use case exists, only data is
  exchanged between UI, domain, and data, and an object gets its dependencies when it is
  created. AN-4 says which Android types are data.
- KD-26: a `CoroutineScope` is passed to create an object, not to call one.
- KD-25: a public interface holds only what another module calls.
- KD-27: work that outlives its caller runs in an application-wide scope.

### Changed

- DS-1: what a UI control does to a value is decided outside the repository.
- KD-1: `internal` is for other files in the module, not for other modules.
- KD-14: a factory parameter may be a dependency too.
- PS-2: a failed read uses a default when it can do no harm, and stops the work otherwise.

## [2.4.6] - 2026-12-25

### Changed

- CM-5 and CM-10: implicit behavior a caller depends on goes in the documentation comment;
  only a workaround or a detail of how the body works goes in an inline comment.
- CM-6: reworded so that tags and edge cases come after the summary, never alone.

## [2.4.5] - 2026-12-25

### Changed

- CM-5: a documentation comment says what a caller needs to know, not how the body works.
- CM-6: a comment with only tags, or only an edge case, is not allowed; it needs a short
  summary too. A comment that would only restate the name is not written.
- CM-10: a workaround or detailed behavior goes in an inline comment, not in the
  documentation comment.

## [2.4.4] - 2026-12-24

### Removed

- KD-16: how packages are split and named, by feature or by technical layer first, depends on
  how the project's modules are cut, so each project states it in its own rules. Its
  one-concern naming requirement goes with it.

## [2.4.3] - 2026-12-23

### Added

- KD-23: a class that registers itself for events does not implement the callback interface;
  a private nested class does.
- KD-24: a value object gets every value when it is created, not through a later `copy()`.

### Changed

- TS-5: a library's own type is substituted with the test double that library publishes,
  even when its test artifact is not a dependency yet; a hand-written fake is for the rest.

## [2.4.2] - 2026-12-21

### Changed

- KD-13: a default argument is allowed when its value works as the parameter's default in
  meaning and at least one production caller relies on it, no longer only when every
  production caller uses it.

## [2.4.1] - 2026-12-18

### Changed

- DS-11: a class that holds a dependency gets no data-like name: rename it for its role,
  or split out a function that takes the value instead.

## [2.4.0] - 2026-12-15

### Added

- `rules/persistence.md`: PS-1, never delete, reset, or overwrite stored data to recover
  from a failure; PS-2, stop the work that depends on unreadable stored data rather than
  continue with a fallback; PS-3, a write leaves the old state or the new one.

### Changed

- AN-2 moved to PS-4 and KD-9 to PS-5, generalized beyond Android and Kotlin.

## [2.3.15] - 2026-12-13

### Added

- CD-8: three or more callbacks for the same component or item that a composable only hands
  down to a child become one sealed action callback; the drawing child and callbacks for
  different components keep separate lambdas.

## [2.3.14] - 2026-12-12

### Added

- KD-22: a value fixed per enum entry is a constructor property of the enum, not a `when`
  over its entries in a separate function; a mapping another layer owns stays in that layer.

## [2.3.13] - 2026-12-11

### Added

- DS-30: a field, parameter, or local added beside one holding the same kind of value gets
  a name that says how the two differ, and the existing one is renamed in the same change
  when its name no longer says it.

## [2.3.12] - 2026-12-10

### Added

- DS-29: a function whose body calls a repository, store, network, or file dependency is
  named with a verb that says so, not like a pure conversion (`…Of(…)`, `to…()`).

### Changed

- CC-8: a composable that draws something of its own has a preview, a private one
  through its user's; only a screen-level composable wired to a ViewModel or navigation,
  or one that only arranges slots, is exempt. The "hard to write or little value"
  escape is gone.
- DS-11: a `Boolean` the caller sets to turn a behavior on is named for that switch
  (`isTipEnabled`), not for an outcome it leads to (`isTipShown`).
- GN-6: a function that converts or filters a value does no I/O; the read that supplies
  its input is the caller's, or a function of its own named for that read.

## [2.3.11] - 2026-12-09

### Added

- CC-11: an effect whose body does not suspend is a keyed `SideEffect`, not a
  `LaunchedEffect`; it runs in the same apply, with no coroutine or frame of delay.

## [2.3.10] - 2026-12-06

### Changed

- Review contract: a reviewer notes each rule's ID as it applies it, since `rules.sh`
  prints paths only, and before returning searches every rule-file path in `grounds`
  for `- [<ID>]` lines, replacing it with the ID of the rule that backs the finding.
  `review-record.sh add` rejected whole rounds over such paths.

## [2.3.9] - 2026-12-05

### Changed

- TS-9: a test file is named for what it covers. A test of another class or function goes
  in a file named for that one, even when it shares setup with the file at hand.

## [2.3.8] - 2026-12-02

### Added

- New `swiftui.md` (design perspective, `**/*.swift`). SU-1: a view that loads its state
  through a model, repository, or service renders through a view that takes plain values.
  SU-2: a `#Preview` renders that value-taking view with literal values, not the loading
  view over a stub written only for the preview.

## [2.3.7] - 2026-12-02

### Changed

- Harness perspective, item 11 (Skill routing): a skill's `description:` holds only what
  the skill does and when to use it, because every session loads it. Steps,
  preconditions, and run-order instructions stay in the body only.
- The `review-code`, `review-harness`, and `review-plan` descriptions no longer repeat
  the argument usage that each skill's body states.

## [2.3.6] - 2026-11-29

### Added

- New KD-20: a parameter is never a `suspend` function type, with or without a receiver;
  take an interface or class with a `suspend` function.
- New KD-21: a lambda parameter whose name cannot say what it does and returns becomes an
  interface or class. Used within one class it may stay, with its KDoc stating what it
  returns.

### Changed

- DS-7 covers every set of states that cannot vary independently, not only nullable
  fields of which at most one is set: flags that constrain each other, such as
  `isRefreshing` implying `isLoaded`, also become one sealed hierarchy or enum. State
  whose every combination is valid stays separate.

## [2.3.5] - 2026-11-28

### Added

- New AN-3: an object that outlives the Activity (a ViewModel, a singleton, an
  application-wide module or scope, and the coroutines and `Channel`s inside them) never
  holds or receives the Activity or anything tied to it, not even as an argument. The work
  that needs an Activity runs in code that lives no longer than the Activity; the
  longer-lived object exposes that there is work to do and takes back a plain value. The
  Application `Context` is allowed.
- New DS-28: a type that only a broad name such as `…Manager`, `…Helper`, or `…Util` fits
  is first split by cohesion into types named for what each does.

### Changed

- DS-11: a class that performs side effects is named for its role as a service
  (`…Launcher`, `…Repository`, `…Client`, `…Runner`, `…Queue`), not with a name that
  reads as data or a UI element (`…Card`, `…Dialog`, `…Sheet`).

### Removed

- GN-2 (no filler such as `Manager` or `Helper` in a type name). DS-28 replaces it.

## [2.3.4] - 2026-11-28

### Changed

- TS-3 (tests not to write) splits by reason into TS-3 (code not worth pinning),
  TS-12 (already pinned by another test), TS-13 (expected values copied from the code,
  such as a restated `when` table, unless a spec fixes them or something outside the
  code reads them back), TS-14 (the language, a library, the framework, or a test
  double), and TS-15 (a test that cannot fail). A test they rule out is deleted even
  when no other test covers the same code.
- New TS-16: an assertion pins only behavior a spec, caller, or user relies on, not an
  incidental result of the current implementation.
- New TS-17: no test for an input the callers cannot produce because a guard elsewhere
  rules it out; the guard's own test stays.
- The test perspective separates a duplicate-test finding from an unneeded-test
  finding, which cites the rule instead of naming a covering test.

## [2.3.3] - 2026-11-28

### Changed

- SM-3 (every abstraction provides a current benefit) moves to the design rules as
  DS-27, since reviews triaged it as a design judgment. SM-2 keeps its sentence on
  removing an uncalled capability.
- The design perspective requires a finding that goes against a recorded decision to
  name the decision and give a concrete reason the alternative is better, and gains a
  "What NOT to flag" section for an alternative that is only different or optional.
- `review-code` ignores a finding when the plan is sounder only after writing the
  concrete reason the plan's choice is better.
- The test perspective says what a missing-test finding and a duplicate-test finding
  must show.
- The spec perspective leaves test coverage of specified behavior to the test
  perspective.
- The harness perspective does not flag a review marker left unchanged by an edit.

## [2.3.2] - 2026-11-17

### Changed

- The review skills' recording step lists what `review-record.sh add` accepts in
  `grounds`, and the review contract and spec perspective tell reviewers to cite the
  same: a rule ID rather than the path of a rule file with IDs, a path without
  `#section`, and the perspective file when nothing else backs a finding — never an
  empty array, a label, or free text.

## [2.3.1] - 2026-11-17

### Changed

- DS-9 prefers `null` or `false` for an expected failure when the caller needs no cause,
  and a sealed type or enum only when callers act on the cause.
- CM-6 and CM-8: a documentation comment opens with a normal-case summary, a `null` return
  or nullable property says when it is `null`, and a summary that only restates the name
  is not written.

## [2.3.0] - 2026-11-09

### Changed

- `review-plan` also runs the readability perspective, so the identifiers and file
  names a plan proposes are checked against the convention rules before coding. The
  readability perspective has a section for plan material.

## [2.2.9] - 2026-11-07

### Changed

- The harness perspective's progressive-disclosure rule also covers the reverse case: a
  procedure that only some runs of a skill need, such as handling a rare failure, goes in
  a reference file that the skill links from one line naming the condition.

## [2.2.8] - 2026-11-07

### Fixed

- `review-record.sh new` stops when a path argument does not exist, and says to give
  each perspective its own `--perspective`. `--perspective design spec` had recorded
  `spec` as a path without a word. The review skills write the usage as
  `--perspective <name> [--perspective <name>]...`.
- `review-record.sh add` says to cite rule IDs when a finding cites the path of a
  rule file that has them, in place of "is not one that ... applied". A plugin rule
  file cited by path, such as `rules/general.md`, was accepted as an existing file;
  it now gets the same message.

## [2.2.7] - 2026-11-07

### Changed

- The directory map leaves out private top-level declarations and their members:
  they say nothing about how a directory divides or depends. The preamble says a
  file may hold more declarations than it lists.

## [2.2.6] - 2026-11-07

### Changed

- The directory map's preamble spells out what a reference count of 0 and of 1 or
  more mean, and what to do with each, in place of "Only 0 is a signal". It also says
  a declaration with no count is private to its file.
- The harness perspective's readable-instructions item flags a sentence whose subject
  the reader cannot tell, such as "signal" or "this" with no noun saying what it
  refers to.

## [2.2.5] - 2026-11-07

### Changed

- The directory map's preamble says a reference count of 1 or more is not evidence a
  name could be private: only 0 is a signal. A design reviewer had proposed narrowing
  names that other files use.

## [2.2.4] - 2026-11-07

### Changed

- The directory map is written by `scripts/package-map.py` (Python 3.9 or later,
  standard library only) in place of the shell script, and counts references in one
  pass over the repository: about 18 seconds became under 2 on a 41-file directory.
  Ties in the import lists are ordered by name.
- Constructor properties written on the class's own line are listed as members.
- The tests are pytest tests under `tests/`, run with `uv run pytest`.

## [2.2.3] - 2026-11-07

### Changed

- The directory map lists each top-level class's exposed members — its functions and
  properties that are not private, protected, or overrides — with how many other files
  mention each one, so a member nothing outside its file uses shows.

### Added

- `tests/dev-rules/package-map.test.sh` checks the map and its Kotlin extractor.

## [2.2.2] - 2026-11-07

### Changed

- `review-code` reviews a directory through a map from the new
  `scripts/package-map.sh`, with the design perspective alone, instead of having five
  reviewers read every file body: on a large directory they read only part of it and
  did not say so. The map lists each file's top-level declarations, how many other
  files mention each one, child directories, and the packages the directory imports
  from and is imported by. A file's own content is left to a file review.
- Languages are added as extractors in `scripts/package-map/`; Kotlin is the first.

## [2.2.1] - 2026-11-07

### Changed

- A finding about a selected directory's structure names that directory as its
  `location`.
- `review-code --fix` reports, rather than fixes, a finding whose fix would change the
  design of code outside the review target; it still makes the mechanical edits a fix
  forces elsewhere, such as imports and call sites.

## [2.2.0] - 2026-11-07

### Added

- `review-code` takes directory selectors: the files directly in each directory are the
  review target, and `design` also reviews how the directory divides into files and
  child directories. With `--fix`, moves use `git mv`, and a moved or renamed selection
  is followed at its new path.
- `review-contract` step 3 defines each material's review target and reference code;
  findings about reference code are reported as out of scope.

### Changed

- `review-code` stops when the arguments mix scopes (`branch` with a selector, or files
  with directories); `review-harness` stops on `branch` with files or on a directory,
  instead of letting `branch` win.

## [2.1.7] - 2026-11-07

### Added

- `kotlin-design` Packages [KD-16]–[KD-19]: a package holds one concern, split by domain
  before technical layer; a parent package holds the abstract procedure and its children
  the implementation details, which do not depend on the parent; siblings share one
  level of abstraction; a package holds about 5–20 files.

## [2.1.6] - 2026-11-07

### Added

- `design` [DS-26]: a name says what its value means or what its unit does, not where it
  is used (`hasEditAction`, not `onEditSheet`); event callbacks such as `onClick`, and a
  name visible only inside the context it names, are exempt.
- `kotlin-convention` [KC-12]: a `Boolean` property, parameter, or function reads as an
  assertion: a predicate prefix (`isEmpty`), a third-person verb (`handlesBack`), or a
  bare state adjective from a short closed list (`enabled`, `visible`, `closed`); not a
  bare noun, an imperative, or any other adjective without a prefix.
- `compose-convention` [CC-10]: a composable of our own takes its `Boolean` parameter
  names from the Material component it resembles (`enabled`, `checked`, `isError`), as a
  reference vocabulary distinct from GN-3's framework-imposed names.

## [2.1.5] - 2026-11-05

### Changed

- `review-record.sh add` rejects an absolute path in `grounds`, so the rule added in
  2.1.4 is enforced rather than only requested.

## [2.1.4] - 2026-11-05

### Changed

- Reviewers write a `grounds` path relative to the project or plugin root, so records
  match across machines (`references/review-contract.md`).

## [2.1.3] - 2026-11-05

### Changed

- Reviewers return their findings as JSON lines in a `jsonl` block
  (`references/review-contract.md`) instead of a Markdown list, so the review skills
  record them with `review-record.sh add` without rewriting each one. The skill adds
  `triage` and merges duplicates.

## [2.1.2] - 2026-11-05

### Changed

- `review-harness` records its findings like `review-code` and `review-plan`.
- The triage rules moved from `references/review-triage.md` into each review skill, so a
  session cannot skip them. A file every run of a skill must read is inlined when short
  (`perspectives/harness.md`, item 3). The "fix code findings in the code" bullet now
  applies to `review-code` only.
- `perspectives/harness.md` limits a `SKILL.md`: over 250 lines is Medium, over 400 is High.

## [2.1.1] - 2026-11-05

### Fixed

- `review-code` and `review-plan` skipped recording in most reviews because the record steps
  sat in `references/review-record.md`, which the skills only pointed to. The steps are now in
  each skill (Claude and Codex), the record is created before triage even when nothing is
  found, and the report shows the record path. Edit the four copies together.

## [2.1.0] - 2026-11-03

### Added

- Each rule starts with a stable ID, such as `[KD-3]`, and reviewers cite it in a finding's
  grounds.
- `review-code` and `review-plan` keep each review's findings in its own JSON record through
  `scripts/review-record.sh`, which validates each triage round (`in-scope`,
  `out-of-scope`, `ignore`) and numbers the findings the report lists.
- `scripts/rule-stats.sh` counts, per rule, how often reviews applied and cited it, and how the
  citing findings were triaged, with project rules grouped by project.

## [2.0.4] - 2026-11-03

### Changed

- `kotlin-design`: a one-shot result is a `suspend` function; `Flow` only for multiple values.
- `android`: the DataStore single-source-of-truth rule now covers Room and ViewModel state, and
  says to write on click and observe the `Flow`.

## [2.0.3] - 2026-11-03

### Changed

- `review-code` judges a finding that contradicts the issue, design doc, or plan on its merits
  instead of dropping it, and tags plan items `(plan)` for reviewers as intent, not requirements.
- Triage: out of scope now means a finding about code outside the reviewed material.

## [2.0.2] - 2026-11-02

### Changed

- `general`: a concept the standard library or framework already names keeps that name, not a
  synonym (for example `xxxOrNull` in Kotlin, `popUpTo` in Android Navigation).

## [2.0.1] - 2026-11-01

### Changed

- Each finding must cite the rule, spec, or perspective file that grounds it, as a trailing
  `— grounds: <path>`, so the caller can verify it.
- `kotlin-design`: a function-type parameter forwarded through two or more classes or layers is a
  named `interface` (or a class when tests do not substitute it), not a lambda.

## [2.0.0] - 2026-10-22

### Changed

- Renamed the plugin from `review-perspectives` to `dev-rules`. Skills are now
  `/dev-rules:review-code`, `/dev-rules:review-plan`, and `/dev-rules:review-harness`;
  the reviewer agent is `dev-rules:review-perspective`, the root command
  `dev-rules-root`, and the root variable `DEV_RULES_ROOT`.
- General rules moved into `rules/`, one source for writing and reviewing code. The
  per-language checklists (`readability-kotlin.md`, `design-compose.md`, …) and the
  checklists inside the readability, design, simplify, and test perspectives became
  `general`, `comments`, `design`, `simplicity`, `testing`, `kotlin-convention`,
  `kotlin-design`, `kotlin-test`, `compose-convention`, `compose-design`, `android`,
  and `android-test` rules, each owned by exactly one perspective. The perspective
  files in `perspectives/` (formerly `review-perspectives/`) keep only each
  reviewer's scope, steps, and exclusions.
- `scripts/review-refs.sh` became `scripts/rules.sh`, which takes paths as arguments.
- A project's own rules now live in `.agents/rules/`, used for both writing and
  reviewing. `.agents/review-perspectives/` and `.claude/rules/` are no longer read.
- Some rules became stricter in the move: an expression body is required where the
  function is a single expression, a production file over 500 lines is split, the
  `test<Target>_<Condition>` naming is no longer only a default, and mocking libraries
  are not used. Comment rules apply to every file, not only code.
- Among plugin rules, the more specific one wins (`compose-convention` over `general`).
- The simplify perspective no longer judges whether to share code (design does), and
  the test perspective owns test naming and assertion style.

### Added

- A `rules` skill that lists the rules covering given files as path and summary.
- A Claude Code `PostToolUse` hook naming the plugin rules that cover a file read or
  written, once per session.

## [1.2.4] - 2026-10-05

### Added

- Compose readability reviews now check one file per public or internal composable,
  file naming and declaration order, and previews at the bottom of the file unless
  they are difficult to write or offer little value.

### Changed

- Initial Codex review subagents now always use `gpt-6.1-sol`, regardless of the
  parent model.
- Test reviews now require clear Arrange, Act, and Assert boundaries, including
  shared helpers that stay within a single step.

## [1.2.3] - 2026-09-29

### Changed

- Readability reviews flag documentation comments that restate the code; a
  documentation comment carries only background the code cannot show, such as argument
  conditions, and is usually absent or one line.
- Triage fixes code findings in the code before adding a comment, and checks any added
  comment against the comment checklist.

## [1.2.2] - 2026-09-27

### Added

- Compose readability reviews now flag lambdas and function references wrapped in
  `remember`, which strong skipping already memoizes.

## [1.2.1] - 2026-09-26

### Changed

- Simplify and design reviews now favor functional cohesion over extracting a few
  similar lines, leaving caller-owned behavior with its callers.

### Added

- Design reviews now flag logically cohesive helper wrappers that only bundle caller-specific
  control flow, error handling, logging, and fallback values.
- Design reviews now reject generics introduced solely to unify processing between otherwise
  concrete operations.
- Kotlin design reviews now flag `suspend` functions without suspend work, and Android design
  reviews flag blocking regular functions lacking a worker-thread annotation.
- Test reviews now reject tests for classes that only delegate a function call to another
  component.
- Design reviews now require expected failures to be converted at their source and flag broad
  exception handling that hides unrelated failures.

## [1.2.0] - 2026-09-07

### Changed

- Codex review subagents now start with `fork_turns="none"`, preventing parent
  conversation history from influencing the initial review.
- Initial Codex review subagents now use `gpt-5.6-terra` at most, while preserving a
  lower-capability parent model.

## [1.1.0] - 2026-09-06

### Added

- A standalone readability checklist for comment conventions (general,
  documentation-comment, and inline-comment rules), loaded independently instead of
  living inside the general readability checklist.
- A Kotlin readability rule preferring `if` or a null-safe scope function over `when`
  for a null check.
- A Compose design rule keeping business logic out of UI composables by hoisting it
  to the host or a state class.
- A Compose readability rule naming `Unit`-returning composables (UI-emitting or
  side-effect-only, e.g. `BackHandler`) as noun phrases, not verbs.

### Changed

- `review-refs.sh` prints each reference file's description so a reviewer can judge
  relevance before opening it.
- Review scratch files (`review-diff`/`review-files`) are saved under the OS temp
  dir instead of the repo's `tmp/`, so they no longer show up as untracked files in
  the reviewed repo.

## [1.0.1] - 2026-08-30

### Added

- Kotlin/Compose design checks for dependency placement and composable
  positioning/sizing.

## [1.0.0] - 2026-08-29

### Added

- `review-code`, `review-plan`, and `review-harness` skills for both Claude Code and
  Codex, sharing scripts, the review contract, and triage rules from the plugin root.
- Five general review perspectives — `simplify`, `readability`, `spec`, `design`,
  `test` — plus Kotlin/Compose-specific variants.
- A `harness` perspective for reviewing agent instructions, skills, rules, and hooks.
- Project-specific perspective overlays via `<project>/.agents/review-perspectives/`.

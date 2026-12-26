# Tasks: Kind Declarations

**Input**: Design documents from `/specs/008-kind-declarations/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md),
[data-model.md](data-model.md), [contracts/kind-declarations.md](contracts/kind-declarations.md),
[quickstart.md](quickstart.md)

**Tests**: REQUIRED. Constitution Principle III is non-negotiable. Commit 1's
three FR-015 invariant tests and rewritten pinning test are written and watched
fail before `_Kind` or `_KINDS` exists; commit 2's two version-bump tests are
retargeted at `_KINDS` and watched fail before the readers move to it; commit 3
is a structural refactor under the green suite and the scratchpad harness.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

Single project: the feature's implementation code is limited to
`src/cetools/rules.py` and `tests/unit/test_rules.py`. Its specification
artifacts live under `specs/008-kind-declarations/`, and the branch also carries
the Spec Kit/OpenCode tooling upgrade outside this feature's implementation
scope. Scratchpad work (the harnesses and their baselines) lives outside the
repository under `$SCRATCH` and is never committed (research R9, quickstart).

## How this decomposes

The feature is one behavior-preserving refactor delivered as three commits
(FR-014, research R8). The phases follow that sequence, with every task tied to
the story it serves:

| Phase | Commit | Story served |
|---|---|---|
| 1 - Setup | *(pre-commit)* | US1's evidence apparatus and baseline |
| 2 - Foundational | 1: the declarations exist | US2, gated by US1 |
| 3 - US1 | *(standing gate)* | US1 |
| 4 - US2 | 2: readers read the declarations | US2 |
| 5 - US3 | 3: one loop, smaller loader | US3, closes US2's last acceptance scenario |
| 6 - Polish | *(pre-merge)* | all |

**Every commit is structural** (FR-014). No commit adds a `CHANGELOG.md` entry
(FR-014), and every commit subject starts `refactor(rules):`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Build and prove the evidence apparatus that shows no report moved,
and record the baseline every later comparison is taken against. None of this
is committed to the repository.

- [X] T001 Record the pre-feature baseline from the repository root: confirm the clean tree is on `008-kind-declarations`, save `git rev-parse HEAD` to `<scratchpad>/base.txt`, record the SC-004 baseline with `git show 0074436:src/cetools/rules.py | wc -l` (1103) and confirm the working tree's `wc -l < src/cetools/rules.py` equals it, confirm `.venv/bin/python -m pytest` is green, and confirm `git diff --stat main -- tests/golden tests/contract tests/integration` is empty
- [X] T002 Write `<scratchpad>/kinds_harness.py` following [quickstart.md](quickstart.md) §1c: drive the header, version, missing, duplicate, and slot-occupied reports from the packaged files, print every problem as `case|file|location|found|expected`, and read the kind list and canonical files from the packaged data, never from `_KINDS` or the old tables. The harness is scratchpad-only and never committed
- [X] T003 Prove `<scratchpad>/kinds_harness.py` is deterministic by running it twice against the unmodified tree and confirming byte-identical output, then save the pre-feature run as `<scratchpad>/before.txt`
- [X] T004 Run the body-level mutation harness from `specs/007-parse-context-carrier/quickstart.md` §1b against the pre-feature tree and save its output to `<scratchpad>/body-before.txt`, so commit 3's body-level comparison has a baseline

**Checkpoint**: The header and body harnesses exist, are deterministic, and
have pre-feature baselines. No repository file has changed.

---

## Phase 2: Foundational (Commit 1: declare each kind once, readers untouched)

**Purpose**: Add the sole declaration table and its record, and make the four
old module tables computed views over it. No reader changes yet, so behavior
cannot move. This phase blocks both user-story phases.

### Tests for Commit 1 (write first, watch fail) ⚠️

> Add one test at a time to `tests/unit/test_rules.py` and watch it fail on
> `AttributeError` before writing the next, per Constitution III.

- [X] T005 Add the unique-names invariant test `test_declared_kind_names_are_unique` to `tests/unit/test_rules.py` beside the pinning test: `len({k.name for k in rules_module._KINDS}) == len(rules_module._KINDS)` (`data-model.md` `_Kind.name`, FR-015). Watch it fail on `AttributeError`
- [X] T006 Add the arity/canonical-file invariant test `test_declared_arity_and_canonical_file_agree` to `tests/unit/test_rules.py`: every declaration's `arity` is `"one"` or `"many"`, every `"one"` has a `canonical_file`, and no `"many"` has one (`data-model.md` `_Kind.arity`, `_Kind.canonical_file`; FR-015). Watch it fail
- [X] T007 Add the parser invariant test `test_declared_parser_matches_arity_and_background_skills` to `tests/unit/test_rules.py`: the one-file declarations without a parser are exactly `["background-skills"]` (a name comparison, not a count), and no many-file declaration has a parser (`data-model.md` `_Kind.parser`; FR-015, SC-005). Watch it fail
- [X] T008 Rewrite the pinning test at `tests/unit/test_rules.py:605-623` as `test_each_declared_canonical_file_is_the_packaged_declarer_of_its_kind`: for every one-file declaration, `_packaged_kind_map(packaged).get(k.canonical_file) == k.name`, with the sorted-list comparison and `assert len(...) == 11` removed (FR-012, SC-005). Update its docstring and watch it fail

### Implementation for Commit 1

- [X] T009 Add `_Kind` as a frozen, slotted dataclass in a new `# --- kind declarations ---` section immediately after `parse_task_parameters` in `src/cetools/rules.py`, with exactly the five fields from [contracts/kind-declarations.md](contracts/kind-declarations.md) §The record: `_Kind.name: str`, `_Kind.version: int`, `_Kind.arity: Literal["one", "many"]`, `_Kind.canonical_file: str | None = None`, and `_Kind.parser: Callable[[Mapping[str, object], ParseContext], object] | None = None` (`data-model.md` §`_Kind`; FR-001, research R1/R3). No `RulesData` field name and no export (FR-002)
- [X] T010 Add `_KINDS: tuple[_Kind, ...]` of thirteen positional declarations in the same section of `src/cetools/rules.py`, using exactly the values in [data-model.md](data-model.md) §`_KINDS`, grouped in reader order by the module owning each parser (`rules`, `registries`, `careers`, `chargen`, `names`) per FR-003; leave `parser` unset for `background-skills`, `career`, and `surnames` (FR-001). The tuple preserves duplicates so the uniqueness test can catch them (research R2)
- [X] T011 Replace the hand-written literals of `_SUPPORTED_VERSION`, `_SINGLETON_KINDS`, `_CANONICAL_FILE`, and `_KIND_AT_CANONICAL_FILE` at `src/cetools/rules.py:58-99` with expressions computed from `_KINDS`, placed after it: `_SUPPORTED_VERSION = {k.name: k.version for k in _KINDS}`, `_SINGLETON_KINDS = tuple(k.name for k in _KINDS if k.arity == "one")`, `_CANONICAL_FILE = {k.name: k.canonical_file for k in _KINDS if k.arity == "one"}`, and the reverse derived from `_CANONICAL_FILE`. These are transitional computed views only (FR-011), and no reader is touched yet
- [X] T012 Gate commit 1: run `.venv/bin/python -m pytest` and confirm green; run `.venv/bin/python "$SCRATCH/kinds_harness.py"` and `diff` its output against `<scratchpad>/before.txt`, requiring an empty diff (FR-012). Commit as structural `refactor(rules): declare each rules-data kind once` with no `CHANGELOG.md` entry (FR-014)

**Checkpoint**: `_Kind` and `_KINDS` exist and are the only source of the four
old views. Readers are untouched, so no report can have moved.

---

## Phase 3: User Story 1 - Nothing a user sees moves (Priority: P1)

**Goal**: Establish the standing per-commit evidence gate and confirm the named
preservation scenarios are covered, so "nothing a user sees changes" rests on
evidence at every commit rather than on assertion.

**Independent Test**: Run the full existing suite, the unedited golden and
contract corpora, and the header harness comparison against the pre-feature
baseline; every check passes and the harness diff is empty.

- [X] T013 [US1] Confirm the standing gate is the final task of every commit group (T012 for `src/cetools/rules.py` commit 1, T027 for commit 2, and T036 for commit 3) and that each states the same conditions: `.venv/bin/python -m pytest` green and the `<scratchpad>/kinds_harness.py` diff against `<scratchpad>/before.txt` empty; commit 3's gate also requires the `specs/007-parse-context-carrier/quickstart.md` §1b body harness diff against `<scratchpad>/body-before.txt` empty. A commit group without its gate lacks evidence for FR-012
- [X] T014 [P] [US1] Confirm US1 scenario 2 stays pinned: the unknown-kind cases in `<scratchpad>/kinds_harness.py` cover an unknown `schema` string and a missing `schema` in `tests/unit/test_rules.py`'s loader path, their `expected` lists the recognized kinds sorted by name rather than in declaration order, and the diff against `<scratchpad>/before.txt` is empty (FR-005, FR-012)
- [X] T015 [P] [US1] Confirm US1 scenarios 3 and 4 stay pinned: `<scratchpad>/kinds_harness.py` covers every content-mutation rejection path (invalid UTF-8, invalid TOML, missing or unknown kind, wrong-typed or wrong-value version, kind differing from the packaged file at that basename) and each leaves the one-file slot occupied with no missing-kind problem, while removing, duplicating, or replacing a one-file kind reproduces the same missing and duplicate problems; the existing `needs_enforced_chmod` tests in `tests/unit/test_composition.py` and `tests/integration/test_validation_categories.py` pin the unreadable and unlistable permission paths; the diff against `<scratchpad>/before.txt` is empty (FR-006, FR-012)
- [X] T016 [US1] Confirm the frozen corpora are untouched and pass: `git diff --stat main -- tests/golden tests/contract tests/integration` is empty and `.venv/bin/python -m pytest tests/golden tests/contract tests/integration` is green. A failure here is a signal to stop and reconsider, never to edit a fixture or move the sort (FR-012, FR-013)

**Checkpoint**: The gate is defined, proven against commit 1, and the named
scenarios have concrete evidence a reviewer can point at.

---

## Phase 4: User Story 2 - A kind is described in one place (Priority: P1)

**Goal**: Every reader asks `_KINDS` at call time for kind membership, version,
arity, canonical file, and parser; the four derived module constants are
deleted; the version-bump tests patch the declarations instead of the old
table.

**Independent Test**: With the four old names gone, `rg` for them across
`src` and `tests` is empty, the retargeted version-bump tests fail while the
readers still read the derived table and pass once they read `_KINDS`, and the
full suite plus header harness pass unchanged.

### Tests for Commit 2 (write first, watch fail) ⚠️

- [X] T017 [US2] Add a shared helper to `tests/unit/test_rules.py` that builds the bumped table with `dataclasses.replace`: `tuple(replace(k, version=2) if k.name == "benefits" else k for k in rules_module._KINDS)`, used by both version-bump tests (FR-012, research R6)
- [X] T018 [US2] Retarget `test_a_supported_schema_version_is_counted_per_kind` at `tests/unit/test_rules.py:315` to monkeypatch `rules_module._KINDS` through the T017 helper instead of `setitem(rules_module._SUPPORTED_VERSION, ...)`; keep everything else in the test unchanged. Watch it fail because the readers still read the import-time derived table (FR-012, research R2/R6)
- [X] T019 [US2] Retarget `test_raising_one_kinds_version_rejects_that_kinds_file_and_no_others` at `tests/unit/test_rules.py:332` the same way; keep every assertion and comment unchanged. Watch it fail for the same reason (FR-012, research R6)
- [X] T020 [US2] Retarget `test_supported_schema_version_is_a_literal_not_derived_from_package_version` at `tests/unit/test_rules.py:816` to iterate `k.version for k in rules_module._KINDS` instead of `_SUPPORTED_VERSION.values()`; confirm it passes and asserts no count (FR-012, SC-005)

### Implementation for Commit 2

- [X] T021 [US2] Update `_packaged_kind_map` in `src/cetools/rules.py` so membership of a parsed `schema` string is tested against `{k.name for k in _KINDS}` computed at call time (FR-004, `data-model.md` `_Kind.name`)
- [X] T022 [US2] Update `_singleton_slots` in `src/cetools/rules.py` to derive one-file membership from `k.arity == "one"` and the basename lookup by scanning `_KINDS` for `k.canonical_file == basename` at call time, with no `_KIND_AT_CANONICAL_FILE`; rewrite its docstring so it names `_KINDS` and the new pinning test name instead of `_CANONICAL_FILE` and the old test name (FR-006, spec Assumptions, `data-model.md` `_Kind.arity`, `_Kind.canonical_file`)
- [X] T023 [US2] Update the header checks in `_validate` in `src/cetools/rules.py` to build one `{k.name: k}` lookup from `_KINDS` per call, use it for kind membership and `k.version` as the supported version, and build the unknown-kind `expected` from `sorted` kind names (FR-005, `data-model.md` `_Kind.name`, `_Kind.version`); leave `problems.sort()` untouched where it is (FR-013)
- [X] T024 [US2] Update the missing/duplicate one-file loop in `_validate` in `src/cetools/rules.py` to iterate the declarations with `k.arity == "one"`, report missing files at `k.canonical_file`, and compare declared kinds against `k.name`, preserving the exact problem wording and order (FR-006, `data-model.md` `_Kind.name`, `_Kind.arity`, `_Kind.canonical_file`)
- [X] T025 [US2] Delete the four transitional derived names `_SUPPORTED_VERSION`, `_SINGLETON_KINDS`, `_CANONICAL_FILE`, and `_KIND_AT_CANONICAL_FILE` from `src/cetools/rules.py` and confirm no reader references them (FR-011)
- [X] T026 [US2] Confirm the old names are gone from source and tests: `rg -n '_SUPPORTED_VERSION|_SINGLETON_KINDS|_CANONICAL_FILE|_KIND_AT_CANONICAL_FILE' src tests` is empty, and `_singleton_slots`'s docstring no longer names the removed table or old test (FR-011, spec Assumptions)
- [X] T027 [US1] Gate commit 2: run `.venv/bin/python -m pytest` and confirm green; run `.venv/bin/python "$SCRATCH/kinds_harness.py"` and confirm its diff against `<scratchpad>/before.txt` is empty (FR-012). Commit as structural `refactor(rules): read kind facts from the declarations` with no `CHANGELOG.md` entry (FR-014)

**Checkpoint**: Every reader reads `_KINDS` at call time. Patching `_KINDS` is
patching every reader, and the four derived names no longer exist.

---

## Phase 5: User Story 3 - The loader gets smaller (Priority: P2)

**Goal**: Replace the ten one-file parse calls with one loop over declarations,
collect results in `values`, keep background skills explicit, replace the
eleven-clause presence check with one expression over one-file declarations,
build `RulesData` explicitly from `values`, and remove the load-bearing-order
claim. This closes US2's last acceptance scenario (no parse-order comment).

**Independent Test**: Run the full suite and both scratchpad harness diffs;
`wc -l < src/cetools/rules.py` is strictly less than the baseline recorded in
T001; `rg` finds no load-bearing-order comment and no old table names; each
kind name appears only in its declaration or genuinely kind-specific code.

### Implementation for Commit 3

- [X] T028 [US3] In `src/cetools/rules.py`, replace the ten `parse_singleton(...)` calls at lines 636-651 with `values: dict[str, Any] = {}` and one loop over declarations with `k.parser is not None`, calling `parse_singleton(k.name, k.parser)` and storing the result at `values[k.name]`; the loop names no kind (FR-001, FR-007, `data-model.md` `_Kind.parser` and §Transient state). Add `Any` to the typing imports if not already present
- [X] T029 [US3] Keep the background-skills step explicit in `src/cetools/rules.py` after the empty substitutes (`career_characteristics`, `career_skills`, `career_benefits`) are built: `values["background-skills"] = parse_singleton("background-skills", parse_background_skills, career_skills)`; it still calls `parse_background_skills` directly and is not part of the general loop (FR-001, FR-007, FR-008)
- [X] T030 [US3] In `_validate` in `src/cetools/rules.py`, read the cross-file rules' kinds into locals from `values` once after the parse loop (`characteristics`, `skills`, `benefits`, `draft`, `aging`, `mishaps`, `medical_tiers`, `chargen`), matching research R5. These are kind-specific locals, not an enumeration; keep the existing `resolved_singleton[kind]` basename lookups and all cross-file rule behavior unchanged. `task_parameters` and `given_names` have no cross-file checks; the presence check (T031) and explicit constructor (T032) read them from `values` directly (FR-007, FR-009, research R5)
- [X] T031 [US3] Replace the eleven `is None` presence clauses at `src/cetools/rules.py:1036-1046` with `any(values.get(k.name) is None for k in _KINDS if k.arity == "one")`, keeping `or not surnames` exactly as it is and adding no career-presence requirement (FR-008, `data-model.md` `_Kind.name`, `_Kind.arity`)
- [X] T032 [US3] In `src/cetools/rules.py`, build `RulesData(...)` explicitly field by field from `values[...]` for every one-file kind (and from `careers`, `surnames`, and `provenance` as today), keeping every field name and argument and adding or removing no field (FR-010, data-model.md §What it replaces)
- [X] T033 [US2] In `parse_singleton`'s docstring in `src/cetools/rules.py`, drop the sentence claiming call order is insertion order / "moving a call moves a report" while keeping the pointer to the loader's single `problems.sort()` (FR-011, US2 acceptance scenario 3)
- [X] T034 [US2] Confirm US2's independent test against the finished tree: `rg -n '_SUPPORTED_VERSION|_SINGLETON_KINDS|_CANONICAL_FILE|_KIND_AT_CANONICAL_FILE' src tests` and `rg -n 'load-bearing|moving a call moves a report' src/cetools/rules.py` are empty; `rg -n '"draft-table"|"background-skills"' src/cetools/rules.py` shows only the declaration and genuinely kind-specific code; `.venv/bin/python -m pytest tests/unit/test_rules.py -k "declar or canonical"` passes; and no test asserts a count of kinds (SC-005): review every hit of `rg -n 'len\(.*(_KINDS|kind)|(_KINDS|declar|[Kk]ind).*(==|!=) *[0-9]' tests/unit/test_rules.py` (hits are not themselves failures); the T005 uniqueness assertion `len({k.name for k in rules_module._KINDS}) == len(rules_module._KINDS)` and T007's name list `["background-skills"]` are not counts, while a hard-coded size (`== 11`, `== 13`, or a literal length) is (FR-011, FR-015, SC-005)
- [X] T035 [US3] Confirm the loader is shorter than the baseline recorded in T001: `wc -l < src/cetools/rules.py` is strictly less than the recorded line count. If not, simplify the declarations rather than adding or hiding lines (SC-004, FR-014)
- [X] T036 [US1] Gate commit 3: run `.venv/bin/python -m pytest` and confirm green; run `.venv/bin/python "$SCRATCH/kinds_harness.py"` and confirm its diff against `<scratchpad>/before.txt` is empty; run the 007 body harness and confirm its diff against `<scratchpad>/body-before.txt` is empty; confirm `problems.sort()` is still in `_validate` immediately before the `ValidationReport(` construction (FR-012, FR-013). Commit as structural `refactor(rules): parse one-file kinds in one loop` with no `CHANGELOG.md` entry (FR-014)

**Checkpoint**: The loader has one declaration table, one loop, one presence
expression, and an explicit constructor; it is shorter than `0074436`.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final hygiene and cross-cutting verification across all three
commits.

- [X] T037 [P] Confirm commit hygiene and structural-only scope: `git log --format='%s' main..HEAD -- src/cetools/rules.py tests/unit/test_rules.py` shows exactly the three `refactor(rules):` subjects (the spec/plan docs do not touch these paths); `git diff --stat main -- CHANGELOG.md` is empty (FR-014); and `git diff --stat main -- src/cetools/data/ src/cetools/__init__.py pyproject.toml` plus `git diff --stat main -- 'specs/*/contracts/library-api.md'` are empty (FR-002, Principle V, Plan §Technical Context)
- [X] T038 [P] Confirm the public behavior surface is unchanged: `.venv/bin/python -m pytest tests/unit/test_library_api.py tests/contract tests/golden tests/integration` passes, and `git diff --stat main -- tests/golden tests/contract tests/integration` is empty (SC-001, FR-012)
- [X] T039 [P] Confirm `_Kind` and `_KINDS` stay private: `rg -n '_Kind|_KINDS' src/cetools/__init__.py` is empty and `src/cetools/__init__.py`'s `__all__` is unchanged (FR-002)
- [X] T040 Walk the three commits: for each commit in `git log --format=%H main..HEAD -- src/cetools/rules.py`, check out that commit detached and run `.venv/bin/python -m pytest`; every one passes, and each diff in `src/cetools/rules.py` is structural only, never behavioral (FR-014)
- [X] T041 Run the documented lint tools over the touched paths (`black --check src/cetools/rules.py tests/unit/test_rules.py`, `isort --check-only src/cetools/rules.py tests/unit/test_rules.py`, and `flake8 src/cetools/rules.py tests/unit/test_rules.py`) and resolve every warning or style failure without changing behavior
- [X] T042 Run the [quickstart.md](quickstart.md) validation end to end (§1a corpora, §1b test diff, §1c header and body harness diffs, §US2 greps and declaration tests, §US3 line count, and commit hygiene), record the results, and keep the scratchpad harnesses and baselines available through PR review so a reviewer can rerun the comparisons; delete them only after the PR is approved, and confirm the approved tree has nothing scratchpad-related committed (research R9)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies; must complete before commit 1, because
  every commit gate compares against its baseline
- **Foundational (Phase 2)**: depends on Setup. **Blocks all later work**:
  readers cannot read a declaration table that does not exist
- **US1 (Phase 3)**: depends on Foundational; its standing gate runs inside
  every later commit
- **US2 (Phase 4)**: depends on Foundational and US1's gate being defined;
  commit 2's readers cannot move to `_KINDS` before it exists
- **US3 (Phase 5)**: depends on US2, because the parse loop reads the
  declaration facts commit 2 leaves in place; closes US2 acceptance 3
- **Polish (Phase 6)**: depends on all desired stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: preservation gate across all commits; no code of its
  own
- **User Story 2 (P1)**: declarations (Phase 2) plus readers retargeted
  (Phase 4) plus load-bearing-order docstring removal (Phase 5)
- **User Story 3 (P2)**: loop, presence check, constructor, and line-count
  check (Phase 5)

### Within Each Story

- Tests are written and watched fail before the implementation that satisfies
  them (Constitution III, FR-015)
- Commit 1: three FR-015 tests and the rewritten pinning test, then `_Kind`,
  `_KINDS`, the transitional views, then the gate
- Commit 2: shared helper, two bump tests retargeted (red), version-literal
  test retargeted, readers moved, old names deleted, then the gate
- Commit 3: loop, explicit background-skills step, cross-file locals, presence
  check, explicit constructor, docstring cleanup, line count, then the gate

### Parallel Opportunities

- Phase 3: T014 and T015 are independent read-only checks and can be done in
  parallel
- Phase 6: T037, T038, and T039 are independent read-only checks and can be
  done in parallel
- No implementation tasks are parallel: all three commits touch
  `src/cetools/rules.py`, all commit-1/2 test edits touch
  `tests/unit/test_rules.py`, and the commit order is strict

### Parallel Example: User Story 1 checks

```bash
# T014 and T015 can be checked independently:
Task: "Confirm unknown-kind wording and sorted names are pinned by the header harness"
Task: "Confirm header-rejection slot bookkeeping and missing/duplicate cases are pinned by the header harness"
```

---

## Implementation Strategy

### MVP First (Commits 1–2)

1. Complete Phase 1: baseline harness and pre-feature outputs
2. Complete Phase 2: declarations exist, old names are views (commit 1)
3. Complete Phase 3: standing gate confirmed
4. Complete Phase 4: readers read declarations, old names deleted (commit 2)
5. **STOP and VALIDATE**: full suite, immutable corpora, empty header harness
   diff, and `_KINDS` is the only enumeration in the loader

### Incremental Delivery

1. Commit 1 makes the declaration table the single source while touching no
   reader, so no report can move
2. Commit 2 moves every reader onto it, proven by the retargeted bump tests
   failing first and then passing
3. Commit 3 replaces the parse call list and presence clauses with one loop and
   one expression, proven by the harness diffs and the line count
4. Polish verifies the whole branch end to end

### Solo Strategy

The work is inherently serial because one source module and one test module are
edited across three commits. The value of the ordering is that each commit's
claim has its own evidence: commit 1 cannot move a report because no reader
changes, commit 2 proves patching `_KINDS` reaches every reader, and commit 3
isolates the only parse-order change where the harness diff answers for it
alone.

---

## Notes

- `[P]` = different files, no dependencies; no implementation task carries it
  because every implementation edit touches the same two repository files
- Every commit's gate is the same two conditions: suite green and header
  harness diff empty; commit 3 additionally diffs the body harness
- A report difference at any gate is a signal to stop and reconsider, never to
  adjust a fixture or move `problems.sort()` (FR-012, FR-013, spec Assumptions)
- Verify each test fails before implementing what satisfies it (Principle III)
- No commit carries a `CHANGELOG.md` entry; all three are `refactor(rules):`
  (FR-014)

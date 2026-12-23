---
name: testsieve
description: "Independently audits AI-generated or changed test suites for incremental behavioral protection, test inflation, semantic redundancy, weak assertions, and missing edge cases. Use when asked to review, audit, sieve, or compare tests—especially after AI-assisted test generation—or when evaluating whether new tests add real defect-detection value against a baseline. Do not use for writing new tests from scratch, fixing failing tests, or general production code review."
compatibility: "Framework-agnostic. Uses only existing repository tools and read-only inspection; requires no new dependencies or helper scripts."
license: MIT
metadata:
  version: "0.1.0"
---

# TestSieve

Independently audit test suites—especially AI-generated or recently expanded suites—to evaluate **test quality**, not test quantity.

The central lens is **incremental behavioral protection**:

> For every new or audited test, what concrete, realistic production defect or contract violation does it catch that no other existing test would already catch?

## Operating Constraints (Non-Negotiable)

1. **Read-only by default.** Never modify, rewrite, disable, skip, consolidate, or delete tests or production files without explicit user permission. Never mutate repository source files to test a fault hypothesis.
2. **Evidence for every finding.** Cite exact file paths, line ranges or test names, the relevant code/assertion mechanism, the defect hypothesis, and how the finding was established. Reject vague judgments ("looks redundant", "seems weak").
3. **No fabricated telemetry.** Never invent, estimate, or extrapolate mutation scores, line/branch coverage, pass/fail counts, execution timings, or baselines. Report a metric only from actual tool output produced in the current session (or an explicitly labeled user-supplied report/baseline); otherwise mark it explicitly as `Not measured`, `Not executed`, or `Unavailable`.
4. **No size bias.** Never assume a large test suite, high test count, or high test-to-source ratio is bad. Security, parsing, billing, compliance, protocol, concurrency, and state-machine code often justify dense suites. Flag a test only when concrete evidence shows weak, illusory, or zero incremental protection.
5. **Existing tools only.** Do not install packages, add plugins, alter config/lockfiles, or create helper scripts. Use only tools already available in the repository and environment plus direct code inspection.
6. **Framework-agnostic.** Do not assume a specific language, test runner, assertion library, or VCS workflow. Discover what the repository actually uses before auditing.

## When to Use / When Not to Use

- **Use** when auditing AI-generated tests, evaluating a test-only PR or test expansion, comparing before/after test suites, identifying redundant/inflated/weak tests, or checking for missing edge-case protection.
- **Do NOT use** when the primary request is to write new tests from scratch, debug/fix failing tests, refactor production code, or perform a general security/style code review.

## Audit Workflow

### Step 1: Discover Repository Context

Inspect the repository using existing tools only:

- Identify the language(s), test layout, test runner(s), assertion library/style, and fixture/mocking patterns.
- Check whether coverage or mutation tools are already configured (do not install them if absent).
- Determine the audit scope:
  - Full suite, targeted directory/files, or changed tests only.
  - Note any uninspected files or dynamic mechanisms (reflection, generated tests, external fixtures) as coverage limits.
- Establish the **baseline** if one exists (e.g., VCS base branch/commit/diff or user-provided snapshot).
  - If a baseline exists, record the exact ref/source.
  - If no baseline exists, record `Baseline: unavailable` and audit the target tests against each other without inventing a prior state.
- Locate available **requirements** (original task description, issue/PR description, acceptance criteria, spec/doc files, or commit messages).
  - Record the exact source(s), or state `Requirements: unavailable`.
- **Execution safety pre-flight** before running any test, coverage, or mutation command:
  - Check working-tree state first (e.g., VCS status/cleanliness) so pre-existing modifications and untracked files are recorded and post-run side effects can be detected.
  - Inspect the command, scripts, and config for side effects: file/artifact writes, auto-updating snapshots/golden files (disable update flags), database or state mutations, network/external API calls, destructive cleanup, or heavy/long-running runs (such as full mutation suites).
  - If working-tree state cannot be established (including non-VCS directories) or a command has unverified/external side effects, **do not run it**; ask for explicit confirmation or fall back to static inspection and record `Execution: not run (<reason>)`.
  - When safe and non-destructive, run only the relevant existing command(s), record the exact command and observed output, and re-check working-tree state afterward.

### Step 2: Map Contracts and Production Behavior

Before judging individual tests, understand the behavior under test:

- Read the production units exercised by the audited tests (and the production diff, if available).
- List the observable contracts: inputs, return values, state changes, side effects, error conditions, invariants, and boundaries.
- Map available task descriptions and acceptance criteria to those contracts. Flag requirement clauses with no protective test and tests that assert behavior drifting from or contradicting stated requirements.
- Identify equivalence classes for each contract (inputs that share the same logical rule and failure mode).
- Record explicit **test-to-code traceability** along the chain:
  `requirement → production behavior → test → assertion → failure mode`
  (If no requirement source is available, start explicitly at `requirement: unavailable → …`.)

### Step 3: Evaluate Incremental Behavioral Protection

This is the core pass. Evaluate each test (or logical group of tests) against the contracts in Step 2 and against neighboring/baseline tests:

Classify each test's protection role:

| Classification | Meaning |
| --- | --- |
| **Unique** | Protects a contract, branch, boundary, or failure mode no other test catches. |
| **Incremental** | Shares structure with another test, but covers a distinct equivalence class, interaction, or realistic fault mode. |
| **Redundant (zero incremental)** | Protects the same contract and equivalence class as another test; realistic faults cause both to fail (or both to pass) together. |
| **Illusory** | Appears to test behavior, but cannot reliably detect realistic violations (e.g., weak oracle, tautology, over-mocking). |

Write an explicit **fault hypothesis** for every finding (especially `Redundant` and `Illusory` candidates):
- **Redundancy:** A shared failure under *one* fault hypothesis is **not** sufficient to establish redundancy. Check bidirectionally whether any realistic separating fault would cause **Test A to fail while Test B passes**, or **Test B to fail while Test A passes**. Classify as `Redundant (zero incremental)` only when no plausible separating fault is found; otherwise classify as `Incremental` (if a separating fault is clear) or `Suspected` (if runtime/domain context is needed to rule one out).
  - *"If production code breaks by [fault(s)], both [Test A] and [Test B] fail for the same reason; checked separating faults [X, Y] and neither distinguishes them."*
- **Illusory:** *"If production code breaks by [specific defect], [Test A] still passes because [exact assertion/mock gap]."*

### Step 4: Audit the Five Quality Dimensions

Apply all five checks using concrete evidence:

1. **Test Inflation**
   - Ceremonial tests of trivial language/framework behavior (e.g., auto-generated getters/setters, constant definitions, third-party library guarantees with no project logic).
   - Over-parameterized matrices containing multiple inputs from the exact same equivalence class with no distinct branch, boundary, or defect mode.
   - Duplicated test bodies or verbose setup variations that obscure identical assertions.
   - Tests that appear structured around hitting a coverage target rather than asserting a contract.

2. **Semantic Redundancy**
   - Distinctly named or styled tests that verify the exact same behavior under the exact same defect set—with no realistic separating fault where one fails and the other passes.
   - Tests whose setup differs superficially (different strings, IDs, or fixture wrappers) without changing the exercised rule, branch, boundary, or oracle.
   - Never conclude redundancy from a single shared failure mode alone; check for distinct error contracts, invariants, boundary conditions, or integration wiring first.
   - Distinguish true semantic redundancy from intentional regression tests, distinct equivalence classes, or multi-layer tests (e.g., fast unit test vs. integration boundary test verifying real wiring).

3. **Weak & Illusory Assertions**
   - Missing assertions (smoke-only / "runs without error" when the contract defines a concrete outcome).
   - Overly broad checks (truthiness, non-null, type-only, length-only, substring-only) when an exact value, structure, or invariant matters.
   - Tautological / mirrored assertions that recompute the expected value using the same formula/helper as production code.
   - Over-mocked tests that verify only internal call wiring, call counts, or private sequence instead of observable outcomes.
   - Unfocused snapshots/golden files that lock down noisy incidental output without verifying the core contract.
   - Exception tests that catch overly broad error types without checking the contractually relevant condition/message/code.

4. **Missing Edge Cases & Unprotected Contracts**
   - Boundary values relevant to the production contract: zero, one, negative, empty, null/absent, min/max, off-by-one.
   - Error, invalid-input, timeout, and failure-recovery paths.
   - State transitions, ordering, idempotency, and partial-failure behavior.
   - Stated requirements, acceptance criteria, or contract changes in a production diff that have no corresponding protective test.
   - Flag only edge cases that are **plausible under the actual contract** (do not demand impossible states already prevented by types or upstream invariants).

5. **Before / After Comparison** *(when baseline exists)*
   - Summarize what changed: tests added, modified, weakened, deleted, or untouched.
   - Highlight the **net incremental protection** gained (new contracts/boundaries protected).
   - Explicitly flag regressions in protection: deleted tests, relaxed assertions, removed edge cases, or broadened mocks.
   - If no baseline exists, state `Before/After Comparison: unavailable (no baseline provided or found)`—never reconstruct or guess a baseline.

### Step 4b: Mutation Analysis *(When Existing Tooling Is Available)*

- Use **only** an already-configured mutation testing tool (or user-supplied mutation report), and only after passing the Step 1 execution safety pre-flight. Never install mutation tools and never hand-mutate tracked repository files without explicit permission.
- If no mutation tool is available or execution is unsafe/skipped, record `Mutation Analysis: not executed (<reason>)`—never estimate or fabricate a mutation score.
- When mutation results are available, classify each relevant mutant:
  - **Killed mutants:** Detected by at least one test. If multiple tests kill the exact same mutant set with no unique kills, treat that as an *overlap signal*—still verify there is no separating fault before calling them redundant.
  - **Surviving mutants:** Concrete evidence of weak or missing assertions. Map each contractually relevant survivor to the missing edge case, boundary, or weak oracle (eligible for `Verified` when backed directly by actual tool output).
  - **Equivalent mutants:** Syntactic mutations that cannot change observable behavior under the contract. Explicitly label and exclude these from gap findings and quality criticism.
- **Mutation baseline comparison:** When a prior mutation report or baseline run exists, compare killed/surviving/equivalent counts and highlight *newly surviving* mutants introduced by changed code. Otherwise state `Mutation baseline: unavailable`.

### Step 5: Assign Evidence Confidence Tiers

Assign exactly one tier to every finding:

| Tier | Strict Criteria |
| --- | --- |
| **Verified** | Directly proven by reproducible execution output from this session OR an unambiguous, self-contained static fact (e.g., a test body literally contains zero assertions and no expected-failure construct; a diff literally removed an assertion; actual runner output showed X). Never use `Verified` for behavioral claims that require runtime execution you did not perform. |
| **Strongly Supported** | Backed by concrete code-level evidence (exact paths, lines, side-by-side assertions, contract comparison, and explicit fault hypothesis) where runtime/mutation verification was not executed. |
| **Suspected** | Plausible issue that depends on unseen runtime behavior, dynamic fixtures/factories, framework conventions, external contracts, or domain intent. Must explicitly state what check would confirm or refute it. |

### Step 6: Guard Against False Positives

Before finalizing findings, verify you are NOT flagging:

- **Shared failure on a single fault hypothesis** as redundancy without checking for realistic separating faults (where one test fails and the other passes).
- **Distinct equivalence classes** as redundant just because they share the same test template or helper.
- **Equivalent mutants** as missing assertions or weak tests.
- **Legitimate multi-layer tests** (e.g., unit logic test + integration/wiring test) as duplicate unless they truly test the same boundary with the same failure modes.
- **Large suites in complex/high-risk domains** solely for size, verbosity, or file length.
- **Regression tests** for historical bugs without checking comments, commit context, or naming.
- **Framework-idiomatic implicit assertions** (e.g., test harness annotations/macros/matchers that assert expected exceptions or types outside a traditional `assert` call).
- **Contractually impossible edge cases** already barred by static types, schemas, or explicit preconditions.

When uncertain whether a test is genuinely protective, classify it as `Suspected` and state the exact verification step needed—do not recommend deletion.

## Output Format

Use this exact structure:

```markdown
# TestSieve Audit Report

## Scope & Evidence Context
- **Target:** <files, directories, or suite audited>
- **Stack / Runner:** <detected language, test runner, assertion style>
- **Baseline:** <exact ref/snapshot OR `unavailable`>
- **Requirements:** <task description / acceptance criteria / spec source OR `unavailable`>
- **Execution:** <exact command(s), working-tree pre/post check, + observed outcome OR `not run (reason)`>
- **Coverage / Mutation Tools:** <exact tool output (killed / surviving / equivalent + baseline comparison if available) OR `not measured (reason)`>
- **Audit Limits:** <uninspected files, dynamic generation, external dependencies, or `none noted`>

## Incremental Behavioral Protection Summary
- **Net assessment:** <concise, evidence-based summary of real defect-detection value>
- **Protection breakdown:** <qualitative summary of Unique / Incremental / Redundant / Illusory tests observed; include counts only if directly counted from inspected files>
- **Before / After (if baseline available):** <new protection added; protection weakened/removed; or `unavailable`>

## Findings

Repeat per finding, ordered by impact:

### [TS-NNN] <Short descriptive title>
- **Category:** <Test Inflation | Semantic Redundancy | Weak Assertion | Missing Edge Case | Protection Regression | Requirement Drift>
- **Confidence:** <Verified | Strongly Supported | Suspected>
- **Location:** `<path>:<line-range>` (`<test name>`) [and paired `<path>:<line-range>` if redundancy/comparison]
- **Evidence:** <concrete code/assertion/diff/tool-output fact>
- **Traceability:** `<requirement or unavailable> → <production behavior> → <test> → <assertion> → <failure mode>`
- **Fault Hypothesis:** <specific production defect that demonstrates redundancy (including separating-fault check), weak/illusory oracle, or unprotected risk>
- **Recommendation:** <keep with justification | tighten assertion | add edge-case test | candidate to consolidate/remove (requires approval) | verify intent>
- **To Verify (required for Suspected):** <exact check that would confirm or refute>

## Positive Protection Worth Keeping
- <brief list of high-signal tests/patterns that provide strong unique protection, with locations>

## Recommended Next Steps
- <prioritized, concrete actions — explicitly note that no tests or files were modified and approval is required before any edits>
```

## Self-Check Before Responding

- Every finding has exact file/line/name evidence, a valid category, a confidence tier, a `Traceability` chain, and a fault hypothesis.
- Every `Semantic Redundancy` finding documents a bidirectional separating-fault check (not just one shared failure).
- No finding is based on suite size or test count alone.
- `Verified` is used only for directly observed facts, executed tool output, or explicitly labeled user-supplied reports/baselines.
- Zero fabricated metrics, mutation scores, coverage figures, or baselines appear anywhere.
- No test or production file was modified, deleted, or created; if any command ran, pre/post working-tree state was verified.
- Missing tools, missing baselines, missing requirements, and uninspected areas are explicitly disclosed.

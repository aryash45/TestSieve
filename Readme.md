# TestSieve

An Agent Skills-compatible skill for independently auditing AI-generated or recently changed test suites.

TestSieve evaluates **test quality, not test quantity**. Its central lens is **incremental behavioral protection**:

> For every new or audited test, what concrete, realistic production defect or contract violation does it catch that no other existing test would already catch?

## Key Principles

- **Read-only by default:** Never modifies, disables, consolidates, or deletes tests or production code without explicit permission.
- **Evidence-first:** Every finding cites exact file paths, line ranges or test names, code/assertion mechanisms, a `requirement → production behavior → test → assertion → failure mode` traceability chain, and an explicit fault hypothesis.
- **No fabricated telemetry:** Reports coverage, mutation scores, execution results, and baselines only from actual tool output (or explicitly labeled user-supplied reports). Otherwise marks them `Not measured`, `Not executed`, or `Unavailable`.
- **No size bias:** Never assumes a large test suite is bad.
- **Framework-agnostic & zero dependencies:** Uses only existing repository tools and read-only inspection.

## What It Audits

- **Test inflation:** Trivial/ceremonial tests, duplicate equivalence classes, coverage-padding structure.
- **Semantic redundancy:** Requires a bidirectional separating-fault check before flagging redundancy—failing together on one fault hypothesis is not enough.
- **Weak & illusory assertions:** Missing, overly broad, tautological, over-mocked, or unfocused snapshot assertions.
- **Missing edge cases & unprotected contracts:** Plausible boundary values, error/failure paths, state transitions, and uncovered requirements/acceptance criteria.
- **Requirement drift:** Tests that assert behavior drifting from or contradicting stated requirements.
- **Before / after comparison:** Net incremental protection gained and protection regressions against a baseline when available.
- **Mutation analysis *(when existing tooling is available)*:** Distinguishes killed, surviving, and equivalent mutants with baseline comparison.

## Confidence Tiers

| Tier | Meaning |
| --- | --- |
| **Verified** | Directly proven by reproducible execution output, an unambiguous static fact, or an explicitly labeled user-supplied report/baseline. |
| **Strongly Supported** | Backed by concrete code-level evidence and fault-hypothesis analysis without runtime/mutation execution. |
| **Suspected** | Plausible issue depending on unseen runtime behavior, external contracts, or domain intent; includes a concrete verification step. |

## Repository Structure

- [`SKILL.md`](SKILL.md) — The TestSieve Agent Skill definition (Agent Skills specification format).
- [`Readme.md`](Readme.md) — This overview.
- [`license`](license) — MIT License.

## Usage

Place or install this directory as a skill in an Agent Skills-compatible environment (which reads `SKILL.md`), then ask your agent to audit a test suite, test-only PR, or AI-generated test expansion—optionally providing a baseline ref and original task requirements/acceptance criteria.

Example prompt:

> Audit the tests added in this branch against `main` using TestSieve. Check incremental behavioral protection, semantic redundancy, weak assertions, and missing edge cases. Do not modify any files.

## License

Licensed under the [MIT License](license).

# Project Maintainability Status

## Overview

Our assessment is grounded in the hands-on experience of resolving three issues
([#5840](https://github.com/nathaliaacouto/actual/wiki/Transaction-Search-%E2%80%90-Special-Character-Wildcard-Bug),
[#7113](https://github.com/nathaliaacouto/actual/wiki/Transaction-Context-Menu-%E2%80%90-Right%E2%80%90click-Bug),
[#5680](https://github.com/nathaliaacouto/actual/wiki/Transaction-Search-by-Tag-%E2%80%90-Special-Character-Wildcard-Bug)), and is rated on a 6-point scale from A to F.

| **Artefact** | **Rating** | **Summary** |
| ------------ | ---------- | --------- |
| Source Code | B | Well-structured monorepo with strong typing, but cross-package implicit coupling raised the cost of localising bugs |
| Documentation | B | Comprehensive user and contributor docs; gap only at internal subsystem level |
| Community Support | B | Active Discord and helpful maintainers, though PR re-reviews suffer from slow turnaround times |
| Test Coverage | C | Coverage is fragmented across workspaces with no unified report; the most critical packages sit below 45% branch coverage, several tests fail reproducibly on the main branch, and file-handle leaks in core (node) prevent a summary from being produced at all. |

---

## Source Code - B

Actual is organized as a monorepo with clearly separated packages: `desktop-client` handles the React UI and query construction; `loot-core` contains the business logic, the database layer, and the custom SQLite functions. This separation is well-intentioned and, at a high level, it works. TypeScript's static type system reduces the cost of understanding unfamiliar code - function signatures and type annotations communicate intent without requiring the reader to trace the full execution path.

However, while resolving issue #5840, we found that the responsibility for search behaviour was split across two files in two different packages - `packages/desktop-client/src/queries/index.ts` and `packages/loot-core/src/platform/server/sqlite/unicodeLike.ts` - with no documentation of the contract between them. The `index.ts` file relied on specific internal behavior of `unicodeLike.ts` (namely, how wildcards are processed) without that dependency being made explicit anywhere. This is a modifiability problem: a fix in one layer was insufficient without a corresponding fix in the other, and nothing in the codebase made that relationship obvious. By contrast, issue #5680 required a change confined to a single file - `packages/loot-core/src/server/transactions/transaction-rules.ts` - which demonstrates that, where responsibilities are clearly allocated to on module, the codebase does support well-contained changes.

Furthermore, the original `unicodeLike.ts` contained a comment that directly acknowledged a known limitation:

```typescript
// we don't escape ? and % because we don't know
// whether they originate from the user input or from our query compiler.
// Maybe improve the query compiler to correctly process these characters?
```

This is evidence of known technical debt that was never tracked or resolved. The fix also went through multiple autofix-ci iterations due to quote style inconsistencies (`"` vs `'`), indicating that linting rules were not uniformly enforced before our PR.

**Suggested improvement:** Extract the escaping contract into a dedicated, documented utility shared between the query builder and the UNICODE_LIKE parser. Replace informal `// maybe improve` comments with proper GitHub issues, so that technical debt is tracked and visible.

---

## Documentation - B

Actual maintains a dedicated documentation site at [actualbudget.org/docs](https://actualbudget.org/docs/), which is notably comprehensive for an open-source project of this scale. It covers user guides, installation, migration, and a full contributing section that includes development setup, code style conventions, testing strategy, PR workflow, and the project package structure. The documentation lives inside the monorepo itself(`packages/docs/`), which means it evolves alongside the code - a meaningful structural decision that increases the likelihood of it staying accurate.

The contributing workflow in particular helped us: the `yarn generate:release-notes` script and the release note format guidelines were easy to follow, and the project structure page correctly identified the roles of `loot-core` and `desktop-client`, which gave us a starting point.

What cost us time was the absence of documentation at the subsystem level. The project structure page documents what each package does in broad terms, but there is no documentation covering how the query pipeline works end-to-end - from user input, through the query compiler, to the UNICODE_LIKE SQLite function. We had to reconstruct this mental model by reading code and tracing call chains. For issues labeled `good first issue`, this gap is a meaningful barrier to entry.

**Suggested improvement:** Add a page under *Contributing > Project Structure* documenting the search and query subsystem: what UNICODE_LIKE is, why it exists, which wildcard characters it supports, and how the query compiler interacts with it. This is a small addition with a high return for future contributors working on this area.

## Community Support - B

Actual has a welcoming and generally responsive community, largely centered around an active Discord server. This provides a valuable real-time channel where contributors can ask questions, discuss implementations, and receive guidance from both maintainers and other community members. 

However, we did observe some friction in the pull request lifecycle. While the community is helpful and the feedback provided is constructive, the turnaround time for *re-reviews*—getting a maintainer to look at a PR again after the initial requested changes have been made—can be slow. Once maintainers do return to the PR, their assistance remains solid, but this asynchronous delay in the review loop can stall contributor momentum and increase the time-to-merge.

**Suggested improvement:** Implement a clearer GitHub workflow for PRs awaiting re-review (such as an automated Discord ping) to help maintainers identify and prioritize pull requests that are simply waiting for a final pass.

## Test Coverage - C

To obtain coverage data for this project, there is no single command or unified report that spans the entire monorepo. Coverage must be collected workspace by workspace by running yarn workspace <name> test --coverage, making it laborious to get a holistic picture. There is no aggregation script, no CI artifact that merges the results, and no badge or dashboard reflecting overall project health. For a project of this scale, that is a meaningful gap.

The table below consolidates the All Files row from each workspace's coverage output:

| Workspace | Statements | Branches | Functions | Lines |
| --- | ---: | ---: | ---: | ---: |
| `@actual-app/api` | 60.31% | 34.48% | 62.50% | 60.31% |
| `@actual-app/cli` | 82.02% | 79.67% | 86.53% | 82.82% |
| `@actual-app/components` (component-library) | 94.73% | 73.68% | 100% | 94.73% |
| `@actual-app/core` (`node`) | N/A (tests failed before summary) | N/A | N/A | N/A |
| `@actual-app/core` (`web`) | 42.81% | 35.19% | 32.02% | 43.63% |
| `@actual-app/crdt` | 76.31% | 72.94% | 71.79% | 76.87% |
| `@actual-app/ci-actions` | 96.00% | 93.33% | 80.00% | 96.00% |
| `@actual-app/sync-server` | 66.11% | 54.48% | 68.27% | 66.25% |
| `@actual-app/web` | 55.39% | 46.18% | 48.73% | 55.81% |
| `eslint-plugin-actual` | 62.77% | 54.75% | 73.17% | 63.57% |

The results are polarised. Tooling-adjacent packages — @actual-app/ci-actions (96%) and @actual-app/components (94.73%) — are well covered. At the other end, the two most critical runtime packages, @actual-app/core (web) (42.81% statements, 35.19% branches) and @actual-app/web (55.39% statements, 46.18% branches), are the least tested. The pattern across all workspaces is consistent: branch coverage consistently lags 10–20 percentage points behind statement coverage, meaning conditional logic — the surface most likely to contain edge-case bugs — is systematically under-exercised.
Beyond the numbers, several tests failed or produced errors during our assessment runs, and these were not isolated flakes:

@actual-app/core (node) failed in src/server/main.tests.ts with EBUSY and EEXIST errors while creating and cleaning up a test budget file. This is a Windows file-lock and cleanup issue that prevents the entire workspace from producing a coverage summary at all.
@actual-app/sync-server completed its run but reported an EBUSY error during teardown while unlinking test-server-files/account.sqlite, indicating the same class of file-handle leak affecting the node core.
@actual-app/web completed successfully but emitted unresolved act(...) warnings and backend spawn warnings throughout, pointing to async state updates in React components not being properly awaited in the test harness.

The fact that these failures are reproducible, affect the main branch, and are not tracked as known issues suggests the test suite is not being enforced as a hard quality gate.

**Suggested improvement**: Add a root-level yarn test:coverage script that runs all workspaces and merges results via a tool such as nyc merge or a Vitest workspace config. Address the Windows file-handle leaks in core (node) and sync-server teardown so that CI produces a complete coverage picture on all platforms. Enforce a minimum branch coverage threshold (e.g. 55%) as a blocking CI check, treating the currently failing tests as the first backlog item before raising the bar further.

## Overall Assessment - B

Actual is a well-structured, actively maintained open-source project that clearly reflects years of sustained effort. The monorepo architecture is clean, the documentation is unusually thorough for a project of this size, and the community is genuinely engaged. Three of the four dimensions assessed land at B — a solid result for any open-source codebase at this level of complexity.

The recurring theme across all four dimensions, however, is implicit contracts that have not been made explicit. In the source code, it surfaces as undocumented cross-package dependencies that forced a two-file fix for what should have been a single-file change. In documentation, as the absence of a mental model for the query pipeline — something contributors must reconstruct by reading call chains. In community support, as a re-review loop that stalls because the expectation of a follow-up ping is assumed rather than enforced. In test coverage, as branch paths left unexercised, file-handle leaks that silently swallow an entire workspace's results, and failing tests on the main branch that are not tracked as known issues.

None of these represent architectural failure. They are the natural accumulation of fast-moving development without a corresponding investment in surfacing implicit assumptions. The project sits comfortably at B−: meaningfully above average for open-source software of comparable scope, but with a clear and achievable path to becoming a reference-quality codebase. The highest-leverage improvements — an escaping utility contract, a query subsystem doc page, a CI coverage gate, and a fix for the Windows file-handle leaks — are all narrow in scope and high in return.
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
| Test Coverage |  |  |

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

## Test Coverage - (Evaluate)

## Overall Assessment - (Evaluate)
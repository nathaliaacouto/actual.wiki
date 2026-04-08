# Issue Description & Requirements

A user may create tags and assign them to transactions, in order to categorize them. Then the user may use those tags to filter transactions. However, the reporter noted that when one such tag contains the character "$", the query `note has <tag>` returns nothing, while the query `note contains <tag>` works as expected.

The issue requirement is to fix the query, i.e., to make it so that the query `note has <tag>` returns the transactions with that tag, even if the tag contains the character "$".

## Issue Metadata

<table>
  <tr>
    <td><b>Issue</b></td>
    <td><a href="https://github.com/actualbudget/actual/issues/5680">#5680</a></td>
  </tr>
  <tr>
    <td><b>Title</b></td>
    <td>Filtering Notes by Tags with Dollar Signs ($) Shows No Results</td>
  </tr>
  <tr>
    <td><b>Reporter</b></td>
    <td>cculbertson81</td>
  </tr>
  <tr>
    <td><b>Date opened</b></td>
    <td>September 4, 2025</td>
  </tr>
  <tr>
    <td><b>Labels</b></td>
    <td>bug, good first issue, help wanted, transactions</td>
  </tr>
  <tr>
    <td><b>Platform</b></td>
    <td>Docker / Chrome / Windows 11</td>
  </tr>
  <tr>
    <td><b>Pull Request</b></td>
    <td><a href="https://github.com/actualbudget/actual/pull/7324">#7324 - Fixes query for tag starting in $</td>
  </tr>
  <tr>
    <td><b>PR Status</b></td>
    <td>Merged</td>
  </tr>
</table>

## User Story

As a user of Actual Budget, I want to be able to query transactions by tag even though the tag contains the character $ so that the transactions with that tag are returned.

## Expected vs Actual Behaviour

<table>
  <tr>
    <td><b>Search term entered</b></td>
    <td>note has tag_containing_$</td>
  </tr>
  <tr>
    <td><b>Expected outcome</b></td>
    <td>Only transactions whose notes has the tag tag_containing_$ are shown</td>
  </tr>
  <tr>
    <td><b>Actual outcome (before fix)</b></td>
    <td>No transactions are shown</td>
  </tr>
  <tr>
    <td><b>Root cause</b></td>
    <td>The query builder unescaped the character $ before using a regex expression in order to do the search. In regex, the bare character $ is an end-of-string marker, not a literal dollar sign. That way, the generated regex never matched notes containing the tag_containing_$.</td>
</table>

## Affected Character 

<table>
  <tr>
    <td><b>$</b></td>
    <td>Ended the regex expression resulting in zero matches for the search</td>
  </tr>
</table>

---

# Design of the Fix

The fix is focused in the transaction rule compiler path for `hasTags`.

### Layer 1 - hasTags regex construction (transaction-rules.ts)

The `hasTags` branch now keeps the existing regex approach but replaces escaped dollar sequences (`\$`) with `[$]` before building the final pattern. This avoids AQL literal unescaping from turning the pattern into an end-of-string anchor match.

Additionally, duplicate tag extraction was corrected by using a `Set` (`seenTags`) rather than checking a non-existent `.tag` property on strings.

### UML Sequence Diagram

<img width = 600 alt="fix_diagram" src="https://github.com/user-attachments/assets/bb678cab-085b-47e8-95d4-bda9dced3cf4" />

### Why both files were required

### Why this is sufficient

<table>
  <tr>
    <td><b>transaction-rules.ts</b></td>
    <td>Ensures literal <code>$</code> survives the query compiler path and reaches REGEXP with correct semantics</td>
  </tr>
</table>

---

# Source Code Files

## 1. packages/loot-core/src/server/transactions/transaction-rules.ts

This file converts user-facing conditions into AQL filters. The `hasTags` case builds regex patterns for each parsed tag and composes them with `$`.

**Key decisions in this change:**

- Keep the same matching structure (`(?<!#)...([\s#]|$)`) to preserve behavior
- Replace `\$` with `[$]` in escaped tags to preserve literal dollar matching
- Deduplicate extracted tags using `Set` to avoid repeated conditions

<img width="1000" alt="transaction-rules.ts" src="https://github.com/user-attachments/assets/9cee7672-708a-4ff9-bf4e-12fb91e6d2c2" />

## 2. packages/loot-core/src/server/transactions/transaction-rules.test.ts

This file contains transaction rule query tests. A new test verifies that filtering by `hasTags` with `#$Bug_Test` returns the correct transaction.

<img width="1000" alt="transaction-rules.test.ts" src="https://github.com/user-attachments/assets/fb2a3eca-e841-49e2-b648-3c5285d1d0c8" />

## 3. upcoming-release-notes/7324.md (new file)

A release notes file was added following the project contribution guidelines, generated using `yarn generate:release-notes`

<img width="1200" alt="7324.md" src="https://github.com/user-attachments/assets/6b6f340d-4acd-4db6-8b85-ea87f7cbd0ba" />

---

# Submitting the Fix

The PR went through several rounds of automated and human review:

- CodeRabbit (AI bot) flagged that the solution was not obvious and requested the addition of comments in the code explaining what was done and why 
- CodeRabbit also flagged that some code organization improvements, like putting a long block of code between brackets `{}`
- CodeRabbit approved the PR
- Collaborator matt-fidd approved and merged the PR

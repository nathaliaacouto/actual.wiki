# Issue Description & Requirements

When a user types special characters such as ? or % into the transaction quick search bar, all transactions are returned instead of only those containing the literal character. The reporter notes this while searching for transactions that had a question mark in the notes field - the entire transaction list appeared instead of only matching entries.

The same problem affects any character that happens to be a wildcard in the internal query engine: **?** (matches any single character), **%** (Matches any sequence of characters), and **\\** (backslash, used as an escape prefix).

## Issue Metadata

<table>
  <tr>
    <td><b>Issue</b></td>
    <td><a href="https://github.com/actualbudget/actual/issues/5840">#5840</a></td>
  </tr>
  <tr>
    <td><b>Title</b></td>
    <td>Transaction view - quick search with "?" finds everything</td>
  </tr>
  <tr>
    <td><b>Reporter</b></td>
    <td>Kyrodan</td>
  </tr>
  <tr>
    <td><b>Date opened</b></td>
    <td>October 2, 2025</td>
  </tr>
  <tr>
    <td><b>Labels</b></td>
    <td>bug, good first issue, help wanted, transactions, user interface</td>
  </tr>
  <tr>
    <td><b>Platform</b></td>
    <td>Docker / Firefox / Windows 11</td>
  </tr>
  <tr>
    <td><b>Pull Request</b></td>
    <td><a href="https://github.com/actualbudget/actual/pull/7270">#7270 - Fix/5840 escape search wildcards</td>
  </tr>
  <tr>
    <td><b>PR Status</b></td>
    <td>Open - awaiting final review from matt-fidd</td>
  </tr>
</table>

## User Story

As a user of Actual Budget, I want to be able to type special characters such as ?, %, or \ into the transaction quick search bar so that only transactions containing those literal characters in their payee name, notes, category, or account fields are returned - not all transactions.

## Expected vs Actual Behaviour

<table>
  <tr>
    <td><b>Search term entered</b></td>
    <td>?</td>
  </tr>
  <tr>
    <td><b>Expected outcome</b></td>
    <td>Only transactions whose payee, notes, category or account contains a literal ? character are shown</td>
  </tr>
  <tr>
    <td><b>Actual outcome (before fix)</b></td>
    <td>All transactions are shown regardless of their content</td>
  </tr>
  <tr>
    <td><b>Root cause</b></td>
    <td>The ? and % characters were passed unescaped into $like SQL patterns, where they act as wildcards in the UNICODE_LIKE custom function</td>
</table>

## Affected Wildcard Characters 

<table>
  <tr>
    <td><b>?</b></td>
    <td>Matches any single character in UNICODE_LIKE regex</td>
  </tr>
  <tr>
    <td><b>%</b></td>
    <td>Matches any sequence of characters (zero or more)</td>
  </tr>
  <tr>
    <td><b>\</b></td>
    <td>Backslash - used as the escape prefix itself, so must also be escaped</td>
  </tr>
</table>

---

# Design of the Fix

The bug exists at two separate layers of the code base, and both needed to be fixed together. Neither change alone was sufficient.

### Layer 1 - transactionsSearch (index.ts)

The user's raw search string was being interpolated directly into $like query patterns. The fix escapes the backslash, %, and ? characters by prefixing them with a backslash before the string is used in any $like condition. The character **_** was intentionally excluded because it is not a wildcard in UNICODE_LIKE (unlike standard SQL LIKE), so it requires no escaping.

### Layer 2 - unicodeLike (unicodeLike.ts)

The UNICODE_LIKE custom SQLite function converts a LIKE-style pattern into a JavaScript regular expression. The original code processed the pattern in a single pass, unconditionally turning every % into.* and every ? into . wihout no mechanism to treat them as literals. The fix replaces this with a character-by-character parser that recognises backslash-escaped sequences: \% becomes a literal %, \? becomes a literal ? and \\ becomes a literal backslash. The original code event contained a comment acknowledging this limitation: "Maybe improve the query compiler to correctly process these characters?"

### UML Sequence Diagram

<img width = 600 alt="fix_diagram" src="https://github.com/user-attachments/assets/bb678cab-085b-47e8-95d4-bda9dced3cf4" />

### Why both files were required

<table>
  <tr>
    <td><b>index.ts</b></td>
    <td>Without this change, raw ? and % reach the query engine and are treated as wildcards regardless of what unicodeLike does. This layer signals the intent: these characters should be literals</td>
  </tr>
  <tr>
    <td><b>unicodeLike.ts</b></td>
    <td>Whithout this change, the \? escape sequence produced by the index.ts is still mishandled - the backslash is treated as a regular character and ? is still converted to a regex wildcard. This layers honours the escape signal</td>
  </tr>
</table>

---

# Source Code Files

## 1. packages/desktop-client/src/queries/index.ts

This file contains the transactionsSearch function, which builds the database query used by the transaction quick search feature. It constructs $like filter conditions for payee name, transfer account name, notes, category, and account. This is where the user search string was interpolated directly into pattern strings without escaping.

<img width=1200 alt="image" src="https://github.com/user-attachments/assets/03ac7357-e985-43cb-863f-abfcdb5b487a" />

**Key decisions in this change:**

- <td>\\, %, and ? are included in the escape regex
- _ is intentionally excluded - UNICODE_LIKE does not treat _ as wildcards, unlike standard SQL LIKE
- The original search variable is kept for date and amount parsing, which use exact comparisons and need the raw value


## 2. packages/loot-core/src/platform/server/sqlite/unicodeLike.ts

This file implements the UNICODE_LIKE custom SQLite function. It converts a LIKE-style pattern into a JavaScript RegExp using an LRU cache for performance. The original implementation used a single-pass string replacement that has no escape mechanism, and even contained a comment acknowledging the issue.

<img width=1200 alt="image" src="https://github.com/user-attachments/assets/c629eb19-2be2-45fa-ba64-1d6fb0941da5" />
<img width=1200 alt="image" src="https://github.com/user-attachments/assets/d976f722-40a7-460f-861b-3b3ad0fff0be" />

## 3. packages/loot-core/src/platform/server/sqlite/unicodeLike.test.ts (new tests)

Unit tests were added to verify the new escape behaviour, as requested by the project maintainer (matt-fidd) during the code review. Three new tests were added to the existing test suite:

<img width=1200 alt="image" src="https://github.com/user-attachments/assets/90bf6279-29f3-4233-8282-a193577f58fd" />

## 4. upcoming-release-notes/7270.md (new file)

A release notes file was added following the project contribution guidelines, generated using `yarn generate:release-notes`

<img width=1200 alt="image" src="https://github.com/user-attachments/assets/99c5457a-c86b-4c09-b0d5-53c966145f20" />

## Reference - compiler.ts (no changes needed)

The compiler.ts file in packages\loot-core\src\server\aql\compiler.ts compiles $like operators from the query language into UNICODE_LIKE calls. No changes were required here - it correctly passes the pattern through. It is documented only to illustrate the full call chain:

```
case '$like': {
      const [left, right] = valArray(state, [lhs, rhs], ['string', 'string']);
      return `UNICODE_LIKE(${getNormalisedString(right)}, NORMALISE(${left}))`;
    }
```

---

# Submitting the Fix

The PR went through several rounds of automated and human review:

- CodeRabbit (AI bot) flagged that the backslash was not being escaped in index.ts, which would cause searches containing a backslash to mesbehave. This was fixed by including \\ in the escape regex
- CodeRabbit also flagged that _ should not be treated as an escaped wildcard in unicodeLike.ts, since UNICODE_LIKE does not treat it as a wildcard. The condition was updated to only handle \\%, \\?, and \\\\
- matt-fid (core contributor) request the addition of unit tests for the new escape behaviour. Three tests were added covering this
After all feedback was addressed, CodeRabbit approved the PR and it was marked ready for review



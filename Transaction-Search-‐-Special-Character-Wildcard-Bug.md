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
    <td>Closed - Merged</td>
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

The UNICODE_LIKE custom SQLite function converts a LIKE-style pattern into a JavaScript regular expression. The original code processed the pattern in a single pass, unconditionally turning every % into.* and every ? into . without any mechanism to treat them as literals. The fix replaces this with a character-by-character parser that recognises backslash-escaped sequences: \% becomes a literal %, \? becomes a literal ? and \\ becomes a literal backslash. The original code event contained a comment acknowledging this limitation: "Maybe improve the query compiler to correctly process these characters?"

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
    <td>Without this change, the \? escape sequence produced by the index.ts is still mishandled - the backslash is treated as a regular character and ? is still converted to a regex wildcard. This layers honours the escape signal</td>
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

# Fix Source Code

[7270.patch.txt](https://github.com/user-attachments/files/27417756/7270.patch.txt)

<details>
<summary><b> Full Patch File</b></summary>

```diff
From e4c9757f83808a3bc8305224f52ff6b03af8e5e5 Mon Sep 17 00:00:00 2001
From: eduardopio03 <eduardojosepio@gmail.com>
Date: Mon, 23 Mar 2026 20:07:38 +0000
Subject: [PATCH 01/11] Escape LIKE wildcards; support ? in unicodeLike

---
 packages/desktop-client/src/queries/index.ts  | 11 +++--
 .../src/platform/server/sqlite/unicodeLike.ts | 46 ++++++++++++-------
 2 files changed, 36 insertions(+), 21 deletions(-)

diff --git a/packages/desktop-client/src/queries/index.ts b/packages/desktop-client/src/queries/index.ts
index dc2c7910699..e25a7036476 100644
--- a/packages/desktop-client/src/queries/index.ts
+++ b/packages/desktop-client/src/queries/index.ts
@@ -84,6 +84,7 @@ export function transactionsSearch(
   dateFormat: SyncedPrefs['dateFormat'],
 ) {
   const amount = currencyToAmount(search);
+  const escapedSearch = search.replace(/[%_?]/g, "\\$&");
 
   // Support various date formats
   let parsedDate;
@@ -97,11 +98,11 @@ export function transactionsSearch(
 
   return currentQuery.filter({
     $or: {
-      'payee.name': { $like: `%${search}%` },
-      'payee.transfer_acct.name': { $like: `%${search}%` },
-      notes: { $like: `%${search}%` },
-      'category.name': { $like: `%${search}%` },
-      'account.name': { $like: `%${search}%` },
+      'payee.name': { $like: `%${escapedSearch}%` },
+      'payee.transfer_acct.name': { $like: `%${escapedSearch}%` },
+      notes: { $like: `%${escapedSearch}%` },
+      'category.name': { $like: `%${escapedSearch}%` },
+      'account.name': { $like: `%${escapedSearch}%` },
       $or: [
         isDateValid(parsedDate) && { date: dayFromDate(parsedDate) },
         amount != null && {
diff --git a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
index 7e60269304f..6dca065c6ac 100644
--- a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
+++ b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
@@ -2,28 +2,42 @@ import { LRUCache } from 'lru-cache';
 
 const likePatternCache = new LRUCache<string, RegExp>({ max: 500 });
 
+function likePatternToRegex(pattern: string): RegExp {
+  let regexStr = "";
+  let i = 0;
+  while (i < pattern.length) {
+    const ch = pattern[i];
+    if (ch === "\\" && i + 1 < pattern.length) {
+      const next = pattern[i + 1];
+      if (next === "%" || next === "_" || next === "?") {
+        // escaped wildcard — treat as literal character
+        regexStr += next.replace(/[.*+^${}()|[\]\\?]/g, "\\$&"); // ? added here
+        i += 2;
+        continue;
+      }
+    }
+    if (ch === "%") {
+      regexStr += ".*";
+    } else if (ch === "?") {
+      regexStr += ".";
+    } else {
+      regexStr += ch.replace(/[.*+^${}()|[\]\\]/g, "\\$&");
+    }
+    i++;
+  }
+  return new RegExp(regexStr, "i");
+}
+
 export function unicodeLike(
   pattern: string | null,
-  value: string | null,
+  value: string | null
 ): number {
-  if (!pattern) {
-    return 0;
-  }
-
-  if (!value) {
-    value = '';
-  }
+  if (!pattern) return 0;
+  if (!value) value = "";
 
   let cachedRegExp = likePatternCache.get(pattern);
   if (!cachedRegExp) {
-    // we don't escape ? and % because we don't know
-    // whether they originate from the user input or from our query compiler.
-    // Maybe improve the query compiler to correctly process these characters?
-    const processedPattern = pattern
-      .replace(/[.*+^${}()|[\]\\]/g, '\\$&')
-      .replaceAll('?', '.')
-      .replaceAll('%', '.*');
-    cachedRegExp = new RegExp(processedPattern, 'i');
+    cachedRegExp = likePatternToRegex(pattern);
     likePatternCache.set(pattern, cachedRegExp);
   }
 

From 7023d0275a5daa38b218f2e4bbeead23702206a3 Mon Sep 17 00:00:00 2001
From: eduardopio03 <eduardojosepio@gmail.com>
Date: Mon, 23 Mar 2026 20:28:51 +0000
Subject: [PATCH 02/11] add release notes

---
 upcoming-release-notes/7270.md | 6 ++++++
 1 file changed, 6 insertions(+)
 create mode 100644 upcoming-release-notes/7270.md

diff --git a/upcoming-release-notes/7270.md b/upcoming-release-notes/7270.md
new file mode 100644
index 00000000000..2d7a7b5c1c0
--- /dev/null
+++ b/upcoming-release-notes/7270.md
@@ -0,0 +1,6 @@
+---
+category: Bugfixes
+authors: [eduardopio03]
+---
+
+Fix transaction quick search incorrectly treating "?" and "%" as wildcards, causing all transactions to be returned instead of only those matching the literal character

From d8a2843a5ba5c17d24cda53370757850eeb0346a Mon Sep 17 00:00:00 2001
From: "autofix-ci[bot]" <114827586+autofix-ci[bot]@users.noreply.github.com>
Date: Mon, 23 Mar 2026 20:37:00 +0000
Subject: [PATCH 03/11] [autofix.ci] apply automated fixes

---
 packages/desktop-client/src/queries/index.ts  |  2 +-
 .../src/platform/server/sqlite/unicodeLike.ts | 24 +++++++++----------
 2 files changed, 13 insertions(+), 13 deletions(-)

diff --git a/packages/desktop-client/src/queries/index.ts b/packages/desktop-client/src/queries/index.ts
index e25a7036476..7a8b811e597 100644
--- a/packages/desktop-client/src/queries/index.ts
+++ b/packages/desktop-client/src/queries/index.ts
@@ -84,7 +84,7 @@ export function transactionsSearch(
   dateFormat: SyncedPrefs['dateFormat'],
 ) {
   const amount = currencyToAmount(search);
-  const escapedSearch = search.replace(/[%_?]/g, "\\$&");
+  const escapedSearch = search.replace(/[%_?]/g, '\\$&');
 
   // Support various date formats
   let parsedDate;
diff --git a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
index 6dca065c6ac..1ebc615b44e 100644
--- a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
+++ b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
@@ -3,37 +3,37 @@ import { LRUCache } from 'lru-cache';
 const likePatternCache = new LRUCache<string, RegExp>({ max: 500 });
 
 function likePatternToRegex(pattern: string): RegExp {
-  let regexStr = "";
+  let regexStr = '';
   let i = 0;
   while (i < pattern.length) {
     const ch = pattern[i];
-    if (ch === "\\" && i + 1 < pattern.length) {
+    if (ch === '\\' && i + 1 < pattern.length) {
       const next = pattern[i + 1];
-      if (next === "%" || next === "_" || next === "?") {
+      if (next === '%' || next === '_' || next === '?') {
         // escaped wildcard — treat as literal character
-        regexStr += next.replace(/[.*+^${}()|[\]\\?]/g, "\\$&"); // ? added here
+        regexStr += next.replace(/[.*+^${}()|[\]\\?]/g, '\\$&'); // ? added here
         i += 2;
         continue;
       }
     }
-    if (ch === "%") {
-      regexStr += ".*";
-    } else if (ch === "?") {
-      regexStr += ".";
+    if (ch === '%') {
+      regexStr += '.*';
+    } else if (ch === '?') {
+      regexStr += '.';
     } else {
-      regexStr += ch.replace(/[.*+^${}()|[\]\\]/g, "\\$&");
+      regexStr += ch.replace(/[.*+^${}()|[\]\\]/g, '\\$&');
     }
     i++;
   }
-  return new RegExp(regexStr, "i");
+  return new RegExp(regexStr, 'i');
 }
 
 export function unicodeLike(
   pattern: string | null,
-  value: string | null
+  value: string | null,
 ): number {
   if (!pattern) return 0;
-  if (!value) value = "";
+  if (!value) value = '';
 
   let cachedRegExp = likePatternCache.get(pattern);
   if (!cachedRegExp) {

From 6e27586eee6e4550d858804eba10a163a84868e3 Mon Sep 17 00:00:00 2001
From: eduardopio03 <eduardojosepio@gmail.com>
Date: Mon, 23 Mar 2026 20:55:36 +0000
Subject: [PATCH 04/11] Revert "[autofix.ci] apply automated fixes"

This reverts commit d8a2843a5ba5c17d24cda53370757850eeb0346a.
---
 packages/desktop-client/src/queries/index.ts  |  2 +-
 .../src/platform/server/sqlite/unicodeLike.ts | 24 +++++++++----------
 2 files changed, 13 insertions(+), 13 deletions(-)

diff --git a/packages/desktop-client/src/queries/index.ts b/packages/desktop-client/src/queries/index.ts
index 7a8b811e597..e25a7036476 100644
--- a/packages/desktop-client/src/queries/index.ts
+++ b/packages/desktop-client/src/queries/index.ts
@@ -84,7 +84,7 @@ export function transactionsSearch(
   dateFormat: SyncedPrefs['dateFormat'],
 ) {
   const amount = currencyToAmount(search);
-  const escapedSearch = search.replace(/[%_?]/g, '\\$&');
+  const escapedSearch = search.replace(/[%_?]/g, "\\$&");
 
   // Support various date formats
   let parsedDate;
diff --git a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
index 1ebc615b44e..6dca065c6ac 100644
--- a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
+++ b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
@@ -3,37 +3,37 @@ import { LRUCache } from 'lru-cache';
 const likePatternCache = new LRUCache<string, RegExp>({ max: 500 });
 
 function likePatternToRegex(pattern: string): RegExp {
-  let regexStr = '';
+  let regexStr = "";
   let i = 0;
   while (i < pattern.length) {
     const ch = pattern[i];
-    if (ch === '\\' && i + 1 < pattern.length) {
+    if (ch === "\\" && i + 1 < pattern.length) {
       const next = pattern[i + 1];
-      if (next === '%' || next === '_' || next === '?') {
+      if (next === "%" || next === "_" || next === "?") {
         // escaped wildcard — treat as literal character
-        regexStr += next.replace(/[.*+^${}()|[\]\\?]/g, '\\$&'); // ? added here
+        regexStr += next.replace(/[.*+^${}()|[\]\\?]/g, "\\$&"); // ? added here
         i += 2;
         continue;
       }
     }
-    if (ch === '%') {
-      regexStr += '.*';
-    } else if (ch === '?') {
-      regexStr += '.';
+    if (ch === "%") {
+      regexStr += ".*";
+    } else if (ch === "?") {
+      regexStr += ".";
     } else {
-      regexStr += ch.replace(/[.*+^${}()|[\]\\]/g, '\\$&');
+      regexStr += ch.replace(/[.*+^${}()|[\]\\]/g, "\\$&");
     }
     i++;
   }
-  return new RegExp(regexStr, 'i');
+  return new RegExp(regexStr, "i");
 }
 
 export function unicodeLike(
   pattern: string | null,
-  value: string | null,
+  value: string | null
 ): number {
   if (!pattern) return 0;
-  if (!value) value = '';
+  if (!value) value = "";
 
   let cachedRegExp = likePatternCache.get(pattern);
   if (!cachedRegExp) {

From 08e5a8098f416401815b4df3549e93447538608e Mon Sep 17 00:00:00 2001
From: "autofix-ci[bot]" <114827586+autofix-ci[bot]@users.noreply.github.com>
Date: Mon, 23 Mar 2026 20:56:32 +0000
Subject: [PATCH 05/11] [autofix.ci] apply automated fixes

---
 packages/desktop-client/src/queries/index.ts  |  2 +-
 .../src/platform/server/sqlite/unicodeLike.ts | 24 +++++++++----------
 2 files changed, 13 insertions(+), 13 deletions(-)

diff --git a/packages/desktop-client/src/queries/index.ts b/packages/desktop-client/src/queries/index.ts
index e25a7036476..7a8b811e597 100644
--- a/packages/desktop-client/src/queries/index.ts
+++ b/packages/desktop-client/src/queries/index.ts
@@ -84,7 +84,7 @@ export function transactionsSearch(
   dateFormat: SyncedPrefs['dateFormat'],
 ) {
   const amount = currencyToAmount(search);
-  const escapedSearch = search.replace(/[%_?]/g, "\\$&");
+  const escapedSearch = search.replace(/[%_?]/g, '\\$&');
 
   // Support various date formats
   let parsedDate;
diff --git a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
index 6dca065c6ac..1ebc615b44e 100644
--- a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
+++ b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
@@ -3,37 +3,37 @@ import { LRUCache } from 'lru-cache';
 const likePatternCache = new LRUCache<string, RegExp>({ max: 500 });
 
 function likePatternToRegex(pattern: string): RegExp {
-  let regexStr = "";
+  let regexStr = '';
   let i = 0;
   while (i < pattern.length) {
     const ch = pattern[i];
-    if (ch === "\\" && i + 1 < pattern.length) {
+    if (ch === '\\' && i + 1 < pattern.length) {
       const next = pattern[i + 1];
-      if (next === "%" || next === "_" || next === "?") {
+      if (next === '%' || next === '_' || next === '?') {
         // escaped wildcard — treat as literal character
-        regexStr += next.replace(/[.*+^${}()|[\]\\?]/g, "\\$&"); // ? added here
+        regexStr += next.replace(/[.*+^${}()|[\]\\?]/g, '\\$&'); // ? added here
         i += 2;
         continue;
       }
     }
-    if (ch === "%") {
-      regexStr += ".*";
-    } else if (ch === "?") {
-      regexStr += ".";
+    if (ch === '%') {
+      regexStr += '.*';
+    } else if (ch === '?') {
+      regexStr += '.';
     } else {
-      regexStr += ch.replace(/[.*+^${}()|[\]\\]/g, "\\$&");
+      regexStr += ch.replace(/[.*+^${}()|[\]\\]/g, '\\$&');
     }
     i++;
   }
-  return new RegExp(regexStr, "i");
+  return new RegExp(regexStr, 'i');
 }
 
 export function unicodeLike(
   pattern: string | null,
-  value: string | null
+  value: string | null,
 ): number {
   if (!pattern) return 0;
-  if (!value) value = "";
+  if (!value) value = '';
 
   let cachedRegExp = likePatternCache.get(pattern);
   if (!cachedRegExp) {

From e01706d1abd2a616b752a0dd0d004d3edd56e770 Mon Sep 17 00:00:00 2001
From: eduardopio03 <eduardojosepio@gmail.com>
Date: Mon, 23 Mar 2026 21:17:48 +0000
Subject: [PATCH 06/11] fix: address bot review feedback for escapes

---
 packages/desktop-client/src/queries/index.ts                 | 2 +-
 packages/loot-core/src/platform/server/sqlite/unicodeLike.ts | 2 +-
 2 files changed, 2 insertions(+), 2 deletions(-)

diff --git a/packages/desktop-client/src/queries/index.ts b/packages/desktop-client/src/queries/index.ts
index 7a8b811e597..5740158f770 100644
--- a/packages/desktop-client/src/queries/index.ts
+++ b/packages/desktop-client/src/queries/index.ts
@@ -84,7 +84,7 @@ export function transactionsSearch(
   dateFormat: SyncedPrefs['dateFormat'],
 ) {
   const amount = currencyToAmount(search);
-  const escapedSearch = search.replace(/[%_?]/g, '\\$&');
+  const escapedSearch = search.replace(/[\\%_?]/g, '\\$&');
 
   // Support various date formats
   let parsedDate;
diff --git a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
index 1ebc615b44e..8b6ecb434f5 100644
--- a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
+++ b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
@@ -9,7 +9,7 @@ function likePatternToRegex(pattern: string): RegExp {
     const ch = pattern[i];
     if (ch === '\\' && i + 1 < pattern.length) {
       const next = pattern[i + 1];
-      if (next === '%' || next === '_' || next === '?') {
+      if (next === '%' || next === '?') {
         // escaped wildcard — treat as literal character
         regexStr += next.replace(/[.*+^${}()|[\]\\?]/g, '\\$&'); // ? added here
         i += 2;

From ebbeb06ba9d1896782f14a378eb3cb0f3285212d Mon Sep 17 00:00:00 2001
From: eduardopio03 <eduardojosepio@gmail.com>
Date: Tue, 24 Mar 2026 17:20:39 +0000
Subject: [PATCH 07/11] Support escaped backslash

---
 packages/loot-core/src/platform/server/sqlite/unicodeLike.ts | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

diff --git a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
index 8b6ecb434f5..bc20132beb2 100644
--- a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
+++ b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
@@ -9,7 +9,7 @@ function likePatternToRegex(pattern: string): RegExp {
     const ch = pattern[i];
     if (ch === '\\' && i + 1 < pattern.length) {
       const next = pattern[i + 1];
-      if (next === '%' || next === '?') {
+      if (next === '%' || next === '?' || next === '\\') {
         // escaped wildcard — treat as literal character
         regexStr += next.replace(/[.*+^${}()|[\]\\?]/g, '\\$&'); // ? added here
         i += 2;

From afc32defa9709b9e56e6dd0fb730479f41e8cd6a Mon Sep 17 00:00:00 2001
From: eduardopio03 <eduardojosepio@gmail.com>
Date: Tue, 24 Mar 2026 17:21:01 +0000
Subject: [PATCH 08/11] Add tests for escaped characters in unicodeLike

---
 .../src/platform/server/sqlite/unicodeLike.test.ts | 14 ++++++++++++++
 1 file changed, 14 insertions(+)

diff --git a/packages/loot-core/src/platform/server/sqlite/unicodeLike.test.ts b/packages/loot-core/src/platform/server/sqlite/unicodeLike.test.ts
index 0d8809ad74d..fb2061dd6c6 100644
--- a/packages/loot-core/src/platform/server/sqlite/unicodeLike.test.ts
+++ b/packages/loot-core/src/platform/server/sqlite/unicodeLike.test.ts
@@ -55,4 +55,18 @@ describe('unicode LIKE functionality', () => {
 
     expect(result).toBe(0);
   });
+
+  it("should treat \\% as a literal % character instead of a wildcard", () => {
+    expect(unicodeLike("100\\%", "100%")).toBe(1);
+    expect(unicodeLike("100\\%", "1000")).toBe(0);
+  });
+
+  it("should treat \\? as a literal ? character instead of a wildcard", () => {
+    expect(unicodeLike("what\\?", "what?")).toBe(1);
+    expect(unicodeLike("what\\?", "what!")).toBe(0);
+  });
+
+  it("should treat \\\\ as a literal \\ character", () => {
+    expect(unicodeLike("c:\\\\test", "c:\\test")).toBe(1);
+  });
 });

From 4ea8bdafb91ffd20fbf52a653455f427055eace5 Mon Sep 17 00:00:00 2001
From: "autofix-ci[bot]" <114827586+autofix-ci[bot]@users.noreply.github.com>
Date: Tue, 24 Mar 2026 17:22:06 +0000
Subject: [PATCH 09/11] [autofix.ci] apply automated fixes

---
 .../platform/server/sqlite/unicodeLike.test.ts   | 16 ++++++++--------
 1 file changed, 8 insertions(+), 8 deletions(-)

diff --git a/packages/loot-core/src/platform/server/sqlite/unicodeLike.test.ts b/packages/loot-core/src/platform/server/sqlite/unicodeLike.test.ts
index fb2061dd6c6..bd953a193f3 100644
--- a/packages/loot-core/src/platform/server/sqlite/unicodeLike.test.ts
+++ b/packages/loot-core/src/platform/server/sqlite/unicodeLike.test.ts
@@ -56,17 +56,17 @@ describe('unicode LIKE functionality', () => {
     expect(result).toBe(0);
   });
 
-  it("should treat \\% as a literal % character instead of a wildcard", () => {
-    expect(unicodeLike("100\\%", "100%")).toBe(1);
-    expect(unicodeLike("100\\%", "1000")).toBe(0);
+  it('should treat \\% as a literal % character instead of a wildcard', () => {
+    expect(unicodeLike('100\\%', '100%')).toBe(1);
+    expect(unicodeLike('100\\%', '1000')).toBe(0);
   });
 
-  it("should treat \\? as a literal ? character instead of a wildcard", () => {
-    expect(unicodeLike("what\\?", "what?")).toBe(1);
-    expect(unicodeLike("what\\?", "what!")).toBe(0);
+  it('should treat \\? as a literal ? character instead of a wildcard', () => {
+    expect(unicodeLike('what\\?', 'what?')).toBe(1);
+    expect(unicodeLike('what\\?', 'what!')).toBe(0);
   });
 
-  it("should treat \\\\ as a literal \\ character", () => {
-    expect(unicodeLike("c:\\\\test", "c:\\test")).toBe(1);
+  it('should treat \\\\ as a literal \\ character', () => {
+    expect(unicodeLike('c:\\\\test', 'c:\\test')).toBe(1);
   });
 });

From 8f884f1aa5554946d223b9c0fc65fbd2ee844a06 Mon Sep 17 00:00:00 2001
From: eduardopio03 <eduardojosepio@gmail.com>
Date: Tue, 24 Mar 2026 22:23:27 +0000
Subject: [PATCH 10/11] Remove underscore from escaped search regex

---
 packages/desktop-client/src/queries/index.ts | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

diff --git a/packages/desktop-client/src/queries/index.ts b/packages/desktop-client/src/queries/index.ts
index 5740158f770..9b5ac7ec42a 100644
--- a/packages/desktop-client/src/queries/index.ts
+++ b/packages/desktop-client/src/queries/index.ts
@@ -84,7 +84,7 @@ export function transactionsSearch(
   dateFormat: SyncedPrefs['dateFormat'],
 ) {
   const amount = currencyToAmount(search);
-  const escapedSearch = search.replace(/[\\%_?]/g, '\\$&');
+  const escapedSearch = search.replace(/[\\%?]/g, '\\$&');
 
   // Support various date formats
   let parsedDate;

From c07ea8c1d4c4936142852bac2e1c3bb54660a830 Mon Sep 17 00:00:00 2001
From: Eduardo Pio <138618910+eduardopio03@users.noreply.github.com>
Date: Wed, 8 Apr 2026 16:12:14 +0100
Subject: [PATCH 11/11] Refactor regex escaping to use REGEX_SPECIAL constant

---
 .../loot-core/src/platform/server/sqlite/unicodeLike.ts     | 6 ++++--
 1 file changed, 4 insertions(+), 2 deletions(-)

diff --git a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
index bc20132beb2..1e7051d96bc 100644
--- a/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
+++ b/packages/loot-core/src/platform/server/sqlite/unicodeLike.ts
@@ -2,6 +2,8 @@ import { LRUCache } from 'lru-cache';
 
 const likePatternCache = new LRUCache<string, RegExp>({ max: 500 });
 
+const REGEX_SPECIAL = /[.*+^${}()|[\]\\?]/g;
+
 function likePatternToRegex(pattern: string): RegExp {
   let regexStr = '';
   let i = 0;
@@ -11,7 +13,7 @@ function likePatternToRegex(pattern: string): RegExp {
       const next = pattern[i + 1];
       if (next === '%' || next === '?' || next === '\\') {
         // escaped wildcard — treat as literal character
-        regexStr += next.replace(/[.*+^${}()|[\]\\?]/g, '\\$&'); // ? added here
+        regexStr += next.replace(REGEX_SPECIAL, '\\$&'); // ? added here
         i += 2;
         continue;
       }
@@ -21,7 +23,7 @@ function likePatternToRegex(pattern: string): RegExp {
     } else if (ch === '?') {
       regexStr += '.';
     } else {
-      regexStr += ch.replace(/[.*+^${}()|[\]\\]/g, '\\$&');
+      regexStr += ch.replace(REGEX_SPECIAL, '\\$&');
     }
     i++;
   }

```

</details>

---

# Submitting the Fix

The PR went through several rounds of automated and human review:

- CodeRabbit (AI bot) flagged that the backslash was not being escaped in index.ts, which would cause searches containing a backslash to misbehave. This was fixed by including \\ in the escape regex
- CodeRabbit also flagged that _ should not be treated as an escaped wildcard in unicodeLike.ts, since UNICODE_LIKE does not treat it as a wildcard. The condition was updated to only handle \\%, \\?, and \\\\
- matt-fidd (core contributor) requested the addition of unit tests for the new escape behaviour. Three tests were added covering this
After all feedback was addressed, CodeRabbit approved the PR and it was marked ready for review



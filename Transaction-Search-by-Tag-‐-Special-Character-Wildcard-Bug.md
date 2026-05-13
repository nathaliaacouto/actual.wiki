# Issue Description & Requirements

A user may create tags and assign them to transactions in order to categorize them. Then the user may use those tags to filter transactions. However, the reporter noted that when one such tag contains the character "$", the query `notes has <tag>` returns nothing, while the query `notes contains <tag>` works as expected.

The issue requirement is to fix the query, i.e., to make it so that the query `notes has <tag>` returns the transactions with that tag, even if the tag contains the character "$".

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

As a user of Actual Budget, I want to be able to query transactions by tag, even though the tag contains the character $, so that the transactions with that tag are returned.

## Expected vs Actual Behaviour

<table>
  <tr>
    <td><b>Search term entered</b></td>
    <td>notes has tag_containing_$</td>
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

The fix is focused on the transaction rule compiler path for `hasTags`.

### Layer 1 - hasTags regex construction (transaction-rules.ts)

The `hasTags` branch now keeps the existing regex approach but replaces escaped dollar sequences (`\$`) with `[$]` before building the final pattern. This avoids AQL literal unescaping from turning the pattern into an end-of-string anchor match.

Additionally, duplicate tag extraction was corrected by using a `Set` (`seenTags`) rather than checking a non-existent `.tag` property on strings.

### UML Sequence Diagram

<img width="600" alt="fix_diagram" src="https://github.com/user-attachments/assets/4f1108fd-e354-4c6a-bc2a-d48b11f745ba" />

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

# Fix Source Code (Patch File)

[7324.patch.txt](https://github.com/user-attachments/files/27417951/7324.patch.txt)

<details>
<summary><b>Full Patch File</b></summary>

```diff
From 7143b0c11027ed18c322d574cb4a99add0659a5a Mon Sep 17 00:00:00 2001
From: gust0717 <oliveiramartinsgustavo@gmail.com>
Date: Sun, 29 Mar 2026 22:01:47 +0100
Subject: [PATCH 1/3] Fixes query for tag starting in $

---
 .../transactions/transaction-rules.test.ts    | 30 +++++++++++++++++++
 .../server/transactions/transaction-rules.ts  | 13 ++++----
 upcoming-release-notes/7324.md                |  6 ++++
 3 files changed, 44 insertions(+), 5 deletions(-)
 create mode 100644 upcoming-release-notes/7324.md

diff --git a/packages/loot-core/src/server/transactions/transaction-rules.test.ts b/packages/loot-core/src/server/transactions/transaction-rules.test.ts
index 949f16d8eb4..099c501853a 100644
--- a/packages/loot-core/src/server/transactions/transaction-rules.test.ts
+++ b/packages/loot-core/src/server/transactions/transaction-rules.test.ts
@@ -510,6 +510,36 @@ describe('Transaction rules', () => {
     // todo: isapprox
   });
 
+  test('transactions can be queried by hasTags when tag starts with dollar', async () => {
+    await loadRules();
+    const account = await db.insertAccount({ name: 'bank' });
+    const payeeId = await db.insertPayee({ name: 'payee' });
+
+    await db.insertTransaction({
+      id: '1',
+      date: '2020-10-01',
+      account,
+      payee: payeeId,
+      notes: 'Follow up #$Bug_Test issue',
+      amount: 123,
+    });
+
+    await db.insertTransaction({
+      id: '2',
+      date: '2020-10-01',
+      account,
+      payee: payeeId,
+      notes: 'Follow up #Tag_1 issue',
+      amount: 123,
+    });
+
+    const transactions = await getMatchingTransactions([
+      { field: 'notes', op: 'hasTags', value: '#$Bug_Test' },
+    ]);
+
+    expect(transactions.map(t => t.id)).toEqual(['1']);
+  });
+
   test('and sub expression builds $and condition', async () => {
     const conds = [{ field: 'category', op: 'is', value: null }];
     const { filters } = conditionsToAQL(conds);
diff --git a/packages/loot-core/src/server/transactions/transaction-rules.ts b/packages/loot-core/src/server/transactions/transaction-rules.ts
index 68c860fc2f1..c0913cca9d1 100644
--- a/packages/loot-core/src/server/transactions/transaction-rules.ts
+++ b/packages/loot-core/src/server/transactions/transaction-rules.ts
@@ -601,18 +601,21 @@ export function conditionsToAQL(
 
       case 'hasTags':
         const tagValues = [];
+        const seenTags = new Set();
         for (const [_, tag] of value.matchAll(/(?<!#)(#[^#\s]+)/g)) {
-          if (!tagValues.find(t => t.tag === tag)) {
+          if (!seenTags.has(tag)) {
+            seenTags.add(tag);
             tagValues.push(tag);
           }
         }
 
         return {
           $and: tagValues.map(v => {
-            const regex = new RegExp(
-              `(?<!#)${v.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')}([\\s#]|$)`,
-            );
-            return apply(field, '$regexp', regex.source);
+            const escapedTag = v
+              .replace(/[.*+?^${}()|[\]\\]/g, '\\$&')
+              .replace(/\\\$/g, '[$]');
+            const pattern = `(?<!#)${escapedTag}([\\s#]|$)`;
+            return apply(field, '$regexp', pattern);
           }),
         };
 
diff --git a/upcoming-release-notes/7324.md b/upcoming-release-notes/7324.md
new file mode 100644
index 00000000000..2a3c4255b80
--- /dev/null
+++ b/upcoming-release-notes/7324.md
@@ -0,0 +1,6 @@
+---
+category: Bugfixes
+authors: [gust0717]
+---
+
+Fixes transaction query by tag when tag starts with $

From f031f2ff52ffcd3275a0d344f1899bac257040c8 Mon Sep 17 00:00:00 2001
From: gust0717 <36779504+gust0717@users.noreply.github.com>
Date: Tue, 31 Mar 2026 22:12:03 +0100
Subject: [PATCH 2/3] Update
 packages/loot-core/src/server/transactions/transaction-rules.ts

Co-authored-by: Copilot <175728472+Copilot@users.noreply.github.com>
---
 packages/loot-core/src/server/transactions/transaction-rules.ts | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

diff --git a/packages/loot-core/src/server/transactions/transaction-rules.ts b/packages/loot-core/src/server/transactions/transaction-rules.ts
index c0913cca9d1..9eda59f307d 100644
--- a/packages/loot-core/src/server/transactions/transaction-rules.ts
+++ b/packages/loot-core/src/server/transactions/transaction-rules.ts
@@ -613,7 +613,7 @@ export function conditionsToAQL(
           $and: tagValues.map(v => {
             const escapedTag = v
               .replace(/[.*+?^${}()|[\]\\]/g, '\\$&')
-              .replace(/\\\$/g, '[$]');
+              .replace(/\\\$/g, '[$]'); // Use '[$]' instead of '\$' so AQL string unescaping doesn't turn it into a bare '$' end-of-string anchor
             const pattern = `(?<!#)${escapedTag}([\\s#]|$)`;
             return apply(field, '$regexp', pattern);
           }),

From 5858109ca8dfbe4b9c54acbcdf2673a102be5053 Mon Sep 17 00:00:00 2001
From: gust0717 <oliveiramartinsgustavo@gmail.com>
Date: Fri, 3 Apr 2026 17:45:34 +0100
Subject: [PATCH 3/3] Apply coderabbitai suggestion

---
 .../loot-core/src/server/transactions/transaction-rules.ts     | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)

diff --git a/packages/loot-core/src/server/transactions/transaction-rules.ts b/packages/loot-core/src/server/transactions/transaction-rules.ts
index c0913cca9d1..5c307c1db07 100644
--- a/packages/loot-core/src/server/transactions/transaction-rules.ts
+++ b/packages/loot-core/src/server/transactions/transaction-rules.ts
@@ -599,7 +599,7 @@ export function conditionsToAQL(
         }
         return { $or: values.map(v => apply(field, '$eq', v)) };
 
-      case 'hasTags':
+      case 'hasTags': {
         const tagValues = [];
         const seenTags = new Set();
         for (const [_, tag] of value.matchAll(/(?<!#)(#[^#\s]+)/g)) {
@@ -618,6 +618,7 @@ export function conditionsToAQL(
             return apply(field, '$regexp', pattern);
           }),
         };
+      }
 
       case 'notOneOf':
         const notValues = value;

```
</details>

---

# Submitting the Fix

The PR went through several rounds of automated and human review:

- CodeRabbit (AI bot) flagged that the solution was not obvious and requested the addition of comments in the code explaining what was done and why 
- CodeRabbit also flagged that some code organization improvements, like putting a long block of code between brackets `{}`
- CodeRabbit approved the PR
- Collaborator matt-fidd approved and merged the PR

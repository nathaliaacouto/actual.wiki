# Issue Description & Requirements
The issue addressed a UI bug on the transactions page. Specifically, when a user right-clicked a transaction row (particularly while a cell was in edit mode), the context menu would fail to close when losing focus. This behavior allowed multiple "ghost" context menus to remain open and overlap on the screen simultaneously.

## Issue Metadata

<table>
  <tr>
    <td><b>Issue</b></td>
    <td><a href="https://github.com/actualbudget/actual/issues/7113">#7113</a></td>
  </tr>
  <tr>
    <td><b>Title</b></td>
    <td>[Bug]: opening a context menu while editing a transaction field keeps it open indefinitely</td>
  </tr>
  <tr>
    <td><b>Reporter</b></td>
    <td>zdimension</td>
  </tr>
  <tr>
    <td><b>Date opened</b></td>
    <td>March 3, 2026</td>
  </tr>
  <tr>
    <td><b>Labels</b></td>
    <td>bug, good first issue, transactions</td>
  </tr>
  <tr>
    <td><b>Pull Request</b></td>
    <td><a href="https://github.com/actualbudget/actual/pull/7264">#7264 - Fix transactions table context menu bug</td>
  </tr>
  <tr>
    <td><b>PR Status</b></td>
    <td>Merged</td>
  </tr>
</table>

## User Story
As an Actual Budget user, I want the transaction context menu to close automatically when I click elsewhere or open a new menu, so that my workspace remains clean and free of overlapping UI elements.

## Expected vs Actual Behaviour
<table>
  <tr>
    <td><b>Input</b></td>
    <td>Right click on a cell in edit mode</td>
  </tr>
  <tr>
    <td><b>Expected outcome</b></td>
    <td>Context menu is shown, ifthe  user clicks somewhere else, it disappears</td>
  </tr>
  <tr>
    <td><b>Actual outcome (before fix)</b></td>
    <td>Context menu is shown, but it does not disappear, even if the user clicks somewhere else</td>
  </tr>
  <tr>
    <td><b>Root cause</b></td>
    <td>The context menu was not being treated as a modal</td>
</table>

---

# Design of the Fix
The root cause of the bug was located in the `TransactionsTable` component. The `Popover` component wrapping the context menu was originally configured with the `isNonModal={true}` property and this prevented the component from capturing external click events properly. The fix involved changing this property to behave as a standard modal and ensuring the component's internal state explicitly handles the closure event.

### UML Sequence Diagram
<img width = 600 alt="fix_diagram" src="https://github.com/user-attachments/assets/a7657a81-c520-4779-bbfe-d197ca787ab0" />


### Visually
Since the problem was in the front-end, here are videos displaying what changed visually

### Before
When a user right-clicked a transaction in edit mode, the context menu would open but fail to dismiss when clicking outside. Subsequent right-clicks on other rows would spawn additional context menus, leading to multiple menus persisting and cluttering the screen.

https://github.com/user-attachments/assets/d154dd38-fbb6-44fb-95ab-49ee0097960f

### After 
The context menu now strictly intercepts external clicks. Clicking anywhere outside the active menu, or attempting to open a new context menu, instantly updates the state and dismisses the current menu. This guarantees that only one context menu is ever active at a time.

https://github.com/user-attachments/assets/caf24762-76e0-4aed-aeaf-137ceb639ed0

---

# Source Code Files
## 1. packages/desktop-client/src/components/transactions/TransactionsTable.tsx

This file contains the frontend view and logic for the transactions table. The fix was implemented here by modifying the `<Popover>` component's properties: removing the `isNonModal` override and explicitly updating the menuOpen state hook inside the `onOpenChange` callback. This ensures the menu reliably closes when the UI signals a dismiss action.

<img width="1099" height="384" alt="Captura de Tela 2026-03-25 às 12 27 21" src="https://github.com/user-attachments/assets/af388c20-1d4b-4a60-be1c-428393cc36b8" />

## 2. upcoming-release-notes/7264.md

A release notes file was added following the project contribution guidelines, generated using `yarn generate:release-notes`.

<img width="1083" height="263" alt="Captura de Tela 2026-04-06 às 10 06 08" src="https://github.com/user-attachments/assets/c44fff14-21a3-48c7-805a-fc6ba19ea06a" />

---

# Fix Source Code

[7264.patch.txt](https://github.com/user-attachments/files/27417853/7264.patch.txt)

<details>
<summary><b>Full Patch File</b></summary>

```diff
From 5891e5f7f1a2f69a4dd4e4bc9f789ab78017cbd9 Mon Sep 17 00:00:00 2001
From: nathaliaacouto <nvc@cesar.school>
Date: Sun, 22 Mar 2026 21:19:59 +0000
Subject: [PATCH 1/2] fix: transactions table menu

---
 .../src/components/transactions/TransactionsTable.tsx       | 6 ++++--
 1 file changed, 4 insertions(+), 2 deletions(-)

diff --git a/packages/desktop-client/src/components/transactions/TransactionsTable.tsx b/packages/desktop-client/src/components/transactions/TransactionsTable.tsx
index ddb7ca390ff..96d37e1d3b4 100644
--- a/packages/desktop-client/src/components/transactions/TransactionsTable.tsx
+++ b/packages/desktop-client/src/components/transactions/TransactionsTable.tsx
@@ -1321,10 +1321,12 @@ const Transaction = memo(function Transaction({
           triggerRef={triggerRef}
           placement="bottom start"
           isOpen={menuOpen}
-          onOpenChange={() => setMenuOpen(false)}
+          onOpenChange={(isOpen) => {
+            if(!isOpen) setMenuOpen(false);
+          }}
           {...position}
           style={{ width: 200, margin: 1 }}
-          isNonModal
+          isNonModal={false}
         >
           <TransactionMenu
             transaction={transaction}

From 051775047c5bebe53ee907450d643629d1092d58 Mon Sep 17 00:00:00 2001
From: nathaliaacouto <nvc@cesar.school>
Date: Sun, 22 Mar 2026 21:27:56 +0000
Subject: [PATCH 2/2] fix: release notes

---
 .../src/components/transactions/TransactionsTable.tsx       | 4 ++--
 upcoming-release-notes/7264.md                              | 6 ++++++
 2 files changed, 8 insertions(+), 2 deletions(-)
 create mode 100644 upcoming-release-notes/7264.md

diff --git a/packages/desktop-client/src/components/transactions/TransactionsTable.tsx b/packages/desktop-client/src/components/transactions/TransactionsTable.tsx
index 96d37e1d3b4..e16f6b4ac76 100644
--- a/packages/desktop-client/src/components/transactions/TransactionsTable.tsx
+++ b/packages/desktop-client/src/components/transactions/TransactionsTable.tsx
@@ -1321,8 +1321,8 @@ const Transaction = memo(function Transaction({
           triggerRef={triggerRef}
           placement="bottom start"
           isOpen={menuOpen}
-          onOpenChange={(isOpen) => {
-            if(!isOpen) setMenuOpen(false);
+          onOpenChange={isOpen => {
+            if (!isOpen) setMenuOpen(false);
           }}
           {...position}
           style={{ width: 200, margin: 1 }}
diff --git a/upcoming-release-notes/7264.md b/upcoming-release-notes/7264.md
new file mode 100644
index 00000000000..18b77c42c65
--- /dev/null
+++ b/upcoming-release-notes/7264.md
@@ -0,0 +1,6 @@
+---
+category: Bugfixes
+authors: [nathaliaacouto]
+---
+
+This PR fixes a bug where the transaction context menu (right-click) would remain stuck on the screen if opened while a transaction cell was in edit mode.
```

</details>

---
# Submitting the Fix

The PR went through rounds of automated and human review:

- CodeRabbit (AI bot)
- matt-fidd (core contributor) approved and moved the changes to the merge queue, and the PR was subsequently merged.




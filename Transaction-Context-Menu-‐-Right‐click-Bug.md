# Issue description & Requirements
The issue was relating a bug in the transactions page. In the problem, when the user right-clicked multiple times on the transaction, various context menus would show up and stay on the screen.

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

## Expected vs Actual Behaviour
<table>
  <tr>
    <td><b>Input</b></td>
    <td>Right click on a cell in edit mode</td>
  </tr>
  <tr>
    <td><b>Expected outcome</b></td>
    <td>Context menu is shown, if user clicks somewhere else, it disappears</td>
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

### UML Sequence Diagram
<img width = 600 alt="fix_diagram" src="https://github.com/user-attachments/assets/a7657a81-c520-4779-bbfe-d197ca787ab0" />


### Visually
Since the problem was in the front-end, here are videos displaying what changed visually

### Before
When the user right-clicked in edit mode and the modal showed up, it would not go away, even when the user right-clicked again on other places of the application. If the user edited another line and right-clicked again, another context menu would show up that would not go away.

https://github.com/user-attachments/assets/d154dd38-fbb6-44fb-95ab-49ee0097960f

### After 
https://github.com/user-attachments/assets/caf24762-76e0-4aed-aeaf-137ceb639ed0

---

# Source Code Files
## 1. packages/desktop-client/src/components/transactions/TransactionsTable.tsx

This file contains the code for the transactions table frontend, this is where the context menus where not being closed. A simple change to a modal and the organization of a set was enough to fix this error.

<img width="1099" height="384" alt="Captura de Tela 2026-03-25 às 12 27 21" src="https://github.com/user-attachments/assets/af388c20-1d4b-4a60-be1c-428393cc36b8" />

## 2. upcoming-release-notes/7264.md

A release notes file was added following the project contribution guidelines, generated using `yarn generate:release-notes`

<img width="1083" height="263" alt="Captura de Tela 2026-04-06 às 10 06 08" src="https://github.com/user-attachments/assets/c44fff14-21a3-48c7-805a-fc6ba19ea06a" />

---

# Submitting the Fix

The PR went through rounds of automated and human review:

- CodeRabbit (AI bot)
- matt-fid (core contributor) approved and moved the changes to the merge queue.




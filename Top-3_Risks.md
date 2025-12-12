### 1. Incorrect or inconsistent display of financial data
* a. What is the risk?

Account balances, transaction amounts, counters, or status indicators may display incorrect, outdated, or inconsistent data.

* b. Why is it important?

This is a banking system: even minor inaccuracies in displayed financial data can lead to user errors, misinterpretation of account status, incorrect decisions, or loss of trust. Display errors often indicate deeper backend/API issues.

* c. Functionality or components affected:

Main – Accounts Section

Balance display, available funds, reserved funds

Account list loading and sorting

Main – Last Transactions

Transaction statuses, amounts, filters, sorting

Accounts tab

Balance accuracy, currency summaries
### 2. Broken navigation and non-working interactive elements

* a. What is the risk?

Buttons, text links, filters, pop-ups, or action menus may not respond, lead to the wrong section, or trigger no action.

* b. Why is it important?

Navigation issues directly block critical user flows like checking account details, sending payments, signing documents, or viewing statements. For a banking product, interruption of user workflows is a major functional risk.

* c. Functionality or components affected:

Navigation Panel

Outgoing/Incoming invoices

Statements

New payments

Accounts

Account number links

Action menus (three-dot menus)

“Open New Account” buttons

Payments

Filter menus

Submit/Sign/Delete operations

Export buttons (PDF/Excel)

### 3. Broken or insufficient validation and security controls

* a. What is the risk?

Input fields, file upload components, and authentication settings may not validate user data correctly.

* b. Why is it important?

Weak validation can lead to incorrect data submission, system inconsistency, or security vulnerabilities (e.g., uploading non-certificate files, bypassing restrictions, incorrect user credentials).

* c. Functionality or components affected:

Settings – Auth settings (1.4.5.1)

Change password

Change username

Authentication & confirmation

Accounts – Issued and received invoices – Settings – Логотип и печать (1.4.5.1.4)

Payments Module (1.3)

Filters, search fields, period selection

Forms requiring validation before signing/submitting
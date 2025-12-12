The list of the cases which are suitable for automation

1.1.   SQC-539 [E2E] Creating a New payment - golden flow.

This flow is business-critical and must always work without failures. Automating it ensures consistent validation on every build and prevents regressions early.

6.2 SQC-455 Login

This flow is stable and runs in almost every regression cycle. Automating it saves time and ensures quick detection of authentication issues.

6.3 SQC-460 Accounts list

UI list rendering is easy to validate automatically. Automation helps quickly detect broken layouts or backend list issues. (Needs API for accurate checking accounts list)

6.4 SQC-491 Cash reservation

A straightforward end-to-end scenario with clear inputs and outputs. Automation increases confidence in critical payment flows.

6.5 SQC-464 Filtering history

Filtering logic is highly predictable and ideal for UI automation. Automated tests quickly reveal broken filters after changes.

6.6 SQC-466 PDF download

File downloads are easy to automate by checking file existence and content structure. Ensures stability of export functionality.

6.7   SQC-490 Change password validation

Validation rules are deterministic and perfect for automation. Automated tests ensure fast verification of all validation states.
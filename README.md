Calculating Family Expenses using ServiceNow

Project Document
Author: Sangati Sneha
Objective
Build a ServiceNow application to record and track family expenses with auto-generated expense
numbers, basic fields (amount, date, details), and a Number Maintenance configuration. This document
explains the design, implementation steps, and how to test the app.
Scope
A minimal application to demonstrate creating a custom table, adding fields, configuring auto-numbering,
and testing by creating records and viewing list forms. Future extensions may include budgets, reports,
and dashboards.
Table Structure
Field Name Type Description
Number String Auto-generated Expense ID (via Number Maintenance)
Expense Details String Description or reason of the expense
Amount Currency/Integer Expense amount
Date Date Date of expense
Implementation Steps
1. Create a new scoped application (optional) or use Global scope in ServiceNow Studio.
2. Create a new table: Label = Family Expenses. Enable 'Create module' so a menu is added.
3. Add fields: Number (String), Expense Details (String), Amount (Currency), Date (Date).
4. Configure Number field: Open the Number dictionary entry → Advanced view → Check 'Use dynamic
default' → Choose 'Get Next Padded Number' → Update.
5. Configure Number Maintenance: System Definition → Number Maintenance → New → Table: Family
Expenses → Prefix: MFE → Submit.
6. Test: Open the module (All → → Family Expenses) → Create new records and verify numbers like
MFE0001 generate automatically.
Testing Checklist
• Create a new expense and verify the Number field is auto-generated.
• Create multiple expenses to confirm incrementing numbers.
• Verify list view shows all created records.
• If using any business rules or flows, confirm they run as expected.
Screenshots
Include screenshots of the table form, list view, and Number Maintenance screen in the GitHub repo.
Demo Video

Record a short video (2-5 minutes) showing: opening the app, creating a record, and verifying
auto-numbering. Upload the video to YouTube (unlisted) or Google Drive and paste the link in the
README.
Conclusion & Future Work
This project establishes a basic but functional ServiceNow application to track family expenses. Future
enhancements could add budgets, category-wise reporting, member-specific expenses, notifications for
budget limits, and dashboards.
Files Included in Repository
• README.md
• Calculating_Family_Expenses_using_ServiceNow.pdf (this document)
• screenshots/ (folder with screenshots)

• scripts/ (folder with business rules or client scripts, if any)
https://drive.google.com/file/d/1LMNisGjT9WuOhMgIhwN0rI44FJwNRVkH/view?usp=drivesdk

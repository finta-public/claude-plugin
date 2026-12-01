---
name: grant-access-rippling
description: Help the user manually add Finta to their Rippling account as a read-only accountant
---

The user needs help adding Finta to Rippling as a read-only accountant, so Finta can see their payroll, benefits and HR.

Ask the user whether they want to do it themselves with your guidance, or have you do it with whatever tools you have.

Rippling manages access at https://app.rippling.com/permissions/overview.
Use the company’s Accountant permissions profile, or create one if there isn’t one.

Add Finta to it as a third-party user:
- Name: Andy Wang
- Email: andy@finta.com

A new profile needs:
- Name: Accountant
- Template: Accountant (partial access)
- Scope: The entire company
- Billing: Can access billing & invoices
- Hiring: Cannot hire or terminate
- Edit permissions: none

Once Finta is added, tell Finta that access to Rippling is granted, with Finta’s grant_integration_access tool.

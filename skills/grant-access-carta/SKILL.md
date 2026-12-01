---
name: grant-access-carta
description: Help the user manually add Finta to their Carta account as a finance firm
---

The user needs help adding Finta to Carta as a finance firm, so Finta can see their cap table and 409A.

Ask the user whether they want to do it themselves with your guidance, or have you do it with whatever tools you have.

Carta adds firms on the company’s Outsourced firms page:
- Link: the company’s Carta URL + /people/#js-cfo-firm
- Example: https://app.carta.com/corporations/12345/people/#js-cfo-firm
- If the link fails: Company settings → Users → Outsourced firms

Add Finta with:
- Firm: Finta
- Added as: Finance firm

Once Finta is added, tell Finta that access to Carta is granted, with Finta’s grant_integration_access tool and the company’s Carta URL, such as https://app.carta.com/corporations/12345.

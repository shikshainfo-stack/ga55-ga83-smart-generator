# ShikshaInfo GA-55 to GA-83 Smart Generator

Browser-side prototype for preparing a draft FY 2026-27 salary tax computation from a text-based Rajasthan Government GA-55 A PDF.

## Privacy
- PDF parsing is performed in the visitor's browser using PDF.js.
- No employee PDF is uploaded to a server by this app.
- Do not add analytics or telemetry that captures employee or payroll data.

## Current scope
- Extracts basic employee details and total allowances where present.
- Requires the user to review and confirm extracted values and future salary/TDS estimates.
- Calculates an indicative New Tax Regime estimate and creates a draft PDF.
- Scanned PDFs, capital gains, business income, special-rate income, complex arrears and full government-form replication are not supported yet.

## GitHub Pages
1. Open Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch `main` and folder `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site.

## Disclaimer
This is an assistance prototype, not a government-certified GA-83 form or tax filing utility. Verify every figure and current law with official records and the official income-tax utility before approval or submission.

HARTEK CNF MANAGEMENT SYSTEM — FINAL SITE / MOBILE APP PACKAGE

ZIP ROOT ONLY — no subdirectories.
- index.html — responsive website and mobile-installable PWA
- manifest.json — app install metadata
- sw.js — offline app shell
- README.txt — setup and deployment notes

TABS
1. CNF Dashboard — generated, pending, closed, project-wise position, current approval stage and ageing.
2. CNF Preparation — CNF type (Supply/Services), CNF particulars, item-level original PO vs amended PO calculation, GST, variation, budget balance, change reasons, client approval choices, BDR, and vendor comparison fields.
3. CNF Register — generated CNFs, status, pending approver and approval action panel.
4. Closed CNFs — CNFs closed by SCM with closure remarks and date.
5. All Projects — project master. Project Head demo password: HARTEK.

SOURCE WORKBOOK MAPPING
The attached CNF.xlsx has sheets CNF, Sheet2, Calculation Sheet and CNF (2).
The form uses the workbook's Change Note Form particulars and Calculation Sheet structure:
- Existing PO / amended PO / amendment values
- Item/work description, budget, UOM, quantities, unit rates and ex-works amounts
- Quantity, rate and amount differences
- GST @ entered rate (default 18%)
- New item rows and remarks
- CNF type/category, change tick-list, schedule impact, client approval choices and BDR indicator
- Vendor comparison / selection details for new order cases
The web version computes original and revised ex-works totals, amendment value and GST from the entered rows. Budget balance = entered budget less revised ex-works value. Savings/variation are shown as calculated.

APPROVAL ROUTING
- Level 1: Project Manager
- DGM Projects: conditional, when selected as applicable
- Services CNF: Construction Manager, then Construction Head
- Supply CNF: Engineering review when the CNF relates to engineering change/calculation
- Project Head, then BU Head
- CEO when variation amount exceeds INR 25,00,000 and marked out of budget
- SCM final authority
- SCM can close with mandatory remarks, reject/return with remarks; rejection/return routes to initiator for resubmission.
The route logic is configurable in the JavaScript route() function. Confirm whether DGM is required before or after the discipline-specific review for your internal delegation matrix.

RUN / INSTALL
1. Extract ZIP.
2. Open index.html in a browser.
3. For installable/offline PWA, host files at an HTTPS URL. On iPhone Safari: Share > Add to Home Screen. On Android Chrome: Install app.
4. No nested directories are used.

PRODUCTION REQUIREMENTS — NOT INCLUDED IN A STATIC ZIP
The prototype persists data in the current browser localStorage only. It does not provide a shared central database, secure user login, actual server-to-server approval forwarding, automated outgoing mail, or background 48-hour email reminders. The email button creates a mailto draft and accepts an approver email ID; it does not send automatically.
For the requested live launch, deploy a backend API + central database, role-based authentication, approved mail service (Microsoft 365 Graph/SMTP), scheduled reminder worker, file storage, and immutable audit log. Replace the client-side demo password HARTEK with secure server-side Project Head authorization. The current 48-hour threshold is dashboard ageing indication; server scheduler is needed to send reminders while users are offline.

FINANCIAL / POLICY VALIDATION
Workbook uses GST @ 18% in its sample formula; the app defaults to 18% but permits editing. Confirm finance-approved tax treatment and whether CEO threshold is evaluated on ex-GST or incl-GST amount. This prototype uses the variation including GST for the > INR 25 lakh conditional CEO check. Confirm this policy before production.

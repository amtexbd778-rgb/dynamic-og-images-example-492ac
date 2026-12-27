# AL MAHADI ERP — Offline V6 (Watermark & Circular Reports)

## New in V6
- AL MAHADI emblem watermark on the dashboard hero, KPI cards and report cards.
- Proportional circular (donut) charts for overall financial proportions.
- Individual business report cards for every business unit, with Sales / Purchases / Expenses shown as percentage-based circular segments.
- Sales, purchases and expenses forms now include a Business Unit selector so new records are assigned to the correct business report.
- Print Reports button for a cleaner report printout.

## Included from V5
- Employee self-registration request: Full Name, Employee ID, Email.
- Duplicate email and Employee ID checks.
- Admin-only Employee Approvals queue: Approve / Reject.
- Approved employee can create a password (minimum 8 characters) and log in with Email + Password.
- Admin User Management: Suspend / Activate staff accounts.
- Business portfolio, inventory, customers, sales, purchases, expenses, employees, basic reports, local backup/import, dark/light theme, English/Arabic interface translation with RTL layout.

## Important report behavior
Older transactions without a Business Unit assignment remain unassigned and are not falsely counted under a specific business. New sales, purchases and expenses should be assigned to a business in their entry form. Business-wise charts show the proportional mix of those assigned amounts.

## Default Admin login
- Username: `admin`
- Password: `admin123`

Change the Admin password before using this prototype with operational data.

## Offline limitations and security warning
This is a single-browser, single-device prototype. Registration requests and approvals are visible only in the same browser/device. No email is sent, no email verification occurs, and there is no remote approval or multi-device sync. Passwords and ERP records are stored in browser local storage; this is not secure production authentication and is not tamper-proof. Do not enter sensitive personal, payroll, identity, banking or customer data. Export backups regularly.

For secure multi-user production use, connect server-side authentication and a database with role-based access controls, server-enforced approvals, audit logging and backups. Do not put secret API keys in the HTML file.


## V9 – Admin-controlled business units
- Removes the fixed 10-business limit; Admin can add, edit and remove as many business units as local browser storage allows.
- Fresh installations do not force a preset list of ten businesses.
- Existing V7 business units are preserved. If they were sample entries, Admin can remove the unwanted ones from Business Portfolio.
- Reports and the summary table automatically include every business unit, showing its name, Sales, Purchases, Expenses and combined total.
- Business-unit management controls are shown only to the local Admin session.

## Important V9 limitations
- There is no fixed numeric business-unit cap in the application. Practical capacity depends on available browser storage on this device.
- The Admin-only business controls are local/offline UI controls, not tamper-proof security. Do not use this as a legally certified or secure multi-user system.
- Existing V7 business units are preserved; remove unwanted sample units from Business Portfolio after signing in as Admin. Fresh installs start without forced sample businesses.


Language fix: use the language selector in the top bar. Arabic now translates the main interface labels and placeholders and switches the page to right-to-left layout. The selected language is saved in this browser.


## Language settings
Choose the language from the selector in the top bar. The selected language is saved on this device. Arabic and Urdu use right-to-left layout; English, Bengali and Hindi use left-to-right layout. User-entered names remain unchanged.

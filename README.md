# HalfPace ERP

Free, keyboard-driven accounting software in the style of the Tally workflow (Gateway, F-key vouchers, drill-down reports).

## Install
1. Copy `HalfPaceERP-Setup-<version>.zip` to the PC, right-click it > **Extract All**.
2. Open the extracted folder and double-click **Setup.cmd**. If Windows shows "Windows protected your PC", click **More info > Run anyway** (Setup is a script, not an .exe; it runs the Python that comes inside the package, which is signed by the Python Software Foundation).
3. Choose the folder (default: `D:\HalfPace ERP`, the first drive other than C with space) and whether this PC is the **main PC** (keeps the data) or **another PC on the office network**.

Setup adds HalfPace ERP to the Start Menu (and the desktop, if ticked) and to Settings > Apps, where it can be uninstalled. Nothing else needs to be installed. Running Setup again over an existing installation upgrades it and keeps all data.
Uninstall keeps the company data unless you choose to delete it (it asks twice).

## Several PCs on the office network (LAN)
- **Main PC:** Data (Alt+Y) > Users and Passwords (U): create an Administrator first, then one user per person. Then Data > LAN / Multi-user Settings (N): Alt+L turns LAN on (the app restarts). The screen shows the **address for other PCs**, e.g. `http://192.168.0.106:9050/`. Press **Alt+F** once to allow it in Windows Firewall (Windows asks for permission).
- **Other PCs:** install with "Another PC on the office network" and type that address; or just open the address in Edge/Chrome. Each person logs in with their own user name.
- Ask whoever manages the network/router to give the main PC a **fixed IP address**, so the address never changes. The main PC must be on for the others to work.
- While LAN is on, closing the window on the main PC keeps HalfPace running for others; Ctrl+Q asks whether to stop it. Setup can also start it with Windows.
- Only the main PC needs updating; other PCs get the new screens automatically.
- Roles: **Administrator** (everything, including users, restore, Tally import, updates), **Accountant** (all entries, alterations and reports, backup), **Data Entry** (new vouchers, ledgers and items only; cannot alter or delete), **View Only** (reports only). Each user can be limited to some companies.
- Every voucher records who entered and who last altered it. If another user saves a change, open reports refresh within about 10 seconds. If two people alter the *same* voucher at the same time, the last one saved wins.
- On the main PC itself the app opens without a login (as Owner) unless you turn that off with Alt+S in LAN Settings.

## Run from the source folder (without installing)
Double-click **HalfPace ERP.bat** (needs Python 3). Nothing is sent over the internet; the engine listens on this PC only unless LAN is turned on.

## Where data lives
- `data\companies\<number>.hpe` - one file per company (SQLite).
- `data\backups\` - backups from Data > Backup (Alt+Y), unless you pick another folder. `data\backups\auto\` keeps a daily copy of each company you open (last 7), plus a copy taken before every restore and Tally import.
- `data\deleted\` - companies you delete are moved here, not destroyed.
- `data\updates\` - the previous program version is kept here after an update.
- `app\` - program files. Updates replace only this folder.

## Keys
| Where | Keys |
|---|---|
| Gateway | C Create, A Alter, H Chart of Accounts, V Vouchers, K Day Book, B Balance Sheet, P Profit & Loss, S Stock Summary, D More Reports (G = GST Reports), Z Dashboard, Q Quit |
| Anywhere | Esc back, F3 select company, F2 current date, Alt+F2 period, Ctrl+G Go To, Alt+K Company menu, F1 help |
| Vouchers | F4 Contra, F5 Payment, F6 Receipt, F7 Journal, F8 Sales, Ctrl+F8 Credit Note, F9 Purchase, Ctrl+F9 Debit Note, F10 other types |
| In a voucher | Ctrl+H item invoice / accounting invoice / double entry, Alt+P save & print invoice, Alt+C create ledger or stock item from list, Ctrl+D remove line, Ctrl+A save, Alt+D delete, Alt+X cancel |
| Bills / banking | In a voucher, bill-wise details open on Accept for bill-wise ledgers (Alt+B re-opens them). Bank Reconciliation: type the bank date, Alt+S = voucher date, Ctrl+A save, Alt+R show reconciled |
| Data | Alt+Y: Backup (B), Restore (R), Backup Settings (S), Import from Tally (T), Users and Passwords (U), LAN / Multi-user Settings (N). Alt+O: Import menu (T Tally, I Invoices, B Bank Statement) |
| Import Invoices | Alt+F select PDF / photos, Enter review in the voucher (Ctrl+A accept), Ctrl+A accept all invoices whose figures agree, Alt+R read again, Alt+D remove |
| Import Bank Statement | Banking > Import Bank Statement (or Alt+O > B). Enter change ledger (similar lines follow), Space include / skip, Alt+V open the matching voucher, Ctrl+A save |
| Users / LAN | Users: Alt+C create, Enter alter, Alt+D delete. LAN Settings: Alt+L LAN on/off, Alt+P port, Alt+S login on this PC, Alt+F allow in firewall. Alt+K > Change Password (P), Log Out (L) |
| Cheques | Banking > Cheque Printing: Enter prints the selected payment's cheque, Alt+C cheque number, Alt+L layout. Cheque Register lists all bank payments |
| Payroll | Salary Run: F2 month, change payable days + Enter, Ctrl+A post, Alt+S print pay slips, Alt+D delete run |
| GST reports | F2 return period, Alt+F5 / Alt+F6 previous / next month, Alt+J export portal JSON, Alt+H HSN summary |
| GSTIN auto-fill | In Company or Ledger creation type the GSTIN (in Name or GSTIN/UIN): PAN and State fill in; with Data > GSTIN Lookup Settings set up, name, address and pincode too. Alt+L look up again / open GST portal search |
| GSTR-2B Reconciliation | GST Reports > R (or Go To). Alt+F import 2B file, F2 month, Tab filter (needs action / all / each status), Enter act on the line (enter a missing invoice, accept a match or difference, open the voucher), Alt+V open voucher, Alt+L link to another voucher, Alt+I ignore, Alt+U undo, Alt+S supplier-wise, Alt+T tolerance, Alt+E export CSV, Alt+D remove month |
| Reports | Enter drill down, F2 period, Alt+F1 detailed, Alt+B opening/transactions columns, Alt+E export CSV, Alt+P print |

Dates can be typed as `1-4-26`, `1/4`, `1.4.2026` or `1 apr`. Amount fields accept sums like `1000*18%`.

## Roadmap
- **Phase 1 (v0.1, done):** companies, Gateway, groups/ledgers/voucher types, all accounting vouchers, Day Book, Ledger, Group Summary, Trial Balance, P&L, Balance Sheet, Cash/Bank books, registers, dashboard, statistics.
- **Phase 2 (v0.2, done):** inventory (stock groups, items, units with GST UQC, godowns, opening stock, weighted-average valuation), item invoices with automatic CGST/SGST or IGST and round-off, Stock Summary and Stock Item Vouchers, tax invoice printing, GSTR-1 (with HSN summary, documents issued and a data-check list) and GSTR-3B, both with portal JSON export (Alt+J).
  The GSTR JSON format has not yet been checked against the GST portal. Test-upload one month's file on the portal or in the GST offline tool before relying on it.
- **Phase 3 (v0.3, done):** bill-wise details (New Ref / Agst Ref / Advance / On Account, opening bills with Alt+B in Ledger Alteration), Bills Receivable / Payable / Ledger outstandings with ageing, bank reconciliation (Gateway > Banking), TDS (nature-of-payment master, auto TDS in vouchers, deduction register, section summary and payable, not-deducted check), payroll (Gateway > Payroll: employees, pay heads with PF/ESI/PT, salary run that posts a Payroll voucher, pay sheet and pay slips), e-invoice (NIC schema 1.1) and e-way bill bulk JSON, with IRN / Ack / EWB numbers printed on the invoice.
  Getting an IRN directly needs a paid GSP account, so HalfPace creates the JSON for upload on the portals. TDS rates and thresholds are editable; check them against the current Finance Act. The e-way bill JSON version string has not been confirmed with the portal.
- **Phase 4 (v0.4, done):** backup and restore (.hpb files; restore as a new company or replace one), daily automatic backup, import of groups, ledgers (with opening bills), voucher types, units, stock groups, godowns, stock items and vouchers (accounting and item invoices, bill-wise and bank dates) from Tally ERP 9 / TallyPrime XML, Help > Check for Updates from GitHub releases (checksum verified, previous version kept), cheque printing in CTS-2010 layout with adjustable positions per bank, cheque register.
  Not imported from Tally yet: Stock Journal, Physical Stock, Delivery/Receipt Notes, orders, payroll vouchers, compound units, batches.
- **v0.5 (done):** Windows installer with its own Python (no separate install; D: drive by default), Start Menu/desktop shortcuts and uninstaller, multi-user over LAN with logins, roles and company limits, who-entered/altered on vouchers, live refresh between PCs, automated test suite (`py tests\run_tests.py 3`).
- **Phase 5 (v0.6, done):** smart import.
  - Invoices: PDF or photo/scan (several at once). Reads GSTIN (with checksum correction), invoice number and date, taxable value, CGST/SGST/IGST/cess, round-off and total, and checks that they add up. Decides purchase or sales from your own GSTIN, finds or creates the party (state from GSTIN) and picks the purchase/sales ledger from what you used before. Review opens the normal voucher screen; duplicates (same party and invoice number) are refused.
  - Bank statements: PDF (also password-protected and scanned), Excel .xls/.xlsx, CSV. Withdrawal/deposit is confirmed by the running balance, so a misread figure is flagged. Lines already in the books (same amount, cheque number) are matched and marked reconciled; new lines become Payment / Receipt / Contra with a suggested ledger: your earlier choices first, then a ledger named in the narration, then past entries, then common items (bank charges, interest, GST, TDS, salary, electricity...). Receipts and payments are set against a pending bill when the narration names it or the amount matches one bill.
  - Reading happens on this PC with the OCR built into Windows 10/11 (English); nothing is uploaded. Check every imported entry; reading a poor scan can go wrong.
- **Phase 6 (v0.7, done):** GSTR-2B reconciliation.
- **v0.7.1:** GSTIN auto-fill and lookup, fixes for unresponsive lists, error log for the app window.
- **v0.7.2:** Login help and forgotten-password reset at the main PC (one-time code in the data folder).
- **v0.7.3:** Smart invoice import: own sales invoices become full Sales vouchers (own number, buyer, stock items, GST, IRN / e-way bill); digital PDFs read exactly; Sales / Purchase from the company's own GSTIN.
  - Import GSTR-2B as downloaded from the portal: JSON (also zipped) or the Excel file; GSTR-2A JSON and a plain CSV with the same columns work too. Each month is kept in the company file.
  - Supplier invoices, credit/debit notes (and their amendments), imports (bill of entry) and ISD are matched with purchases, debit notes, and journal/payment entries that carry input tax: by supplier GSTIN and invoice number (INV/001 = INV-1), then by amount when the number differs, then by number when the GSTIN in the books differs.
  - Status per line: matched, mismatch (exact taxable/IGST/CGST/SGST/cess differences, IGST vs CGST+SGST), probable match, not in books, not in 2B (supplier has not filed), ignored. Notes for reverse charge, ITC not available, a purchase booked in another month.
  - ITC as per 2B vs books for the month, supplier-wise summary for follow-ups, CSV export. A line not in the books opens as a filled purchase (or debit note for a supplier's credit note) for review. Decisions (accept, link, ignore) are kept when the same month is imported again.
  - Matching across months: an invoice booked in June and reported in July 2B is matched in July and not shown as missing in June.

## For developers
- Engine: `app\server.py` (stdlib HTTP), `app\core\api.py` (all API methods and report engine), `app\core\db.py` (schema).
- Schema changes go into `MIGRATIONS` in `db.py` as a new step at the end; old steps are never edited, so existing company files upgrade automatically.
- UI: `app\web\` (plain HTML/CSS/JS, no build step).
- Test engine against a throwaway data folder: set `HPERP_DATA` and run `py app\server.py 9061`.
- Tests: `py tests\run_tests.py 3` runs every feature 3 times against a fresh data folder each time (also the LAN/login checks, using this PC's network address, smart import against `tests\fixtures\smart\`, and the engine start/stop rules). `py tests\make_fixtures.py` rebuilds the sample invoices and statements (needs Pillow and Excel); `py tests\make_2b_fixtures.py` rebuilds the sample GSTR-2B/2A files.
- Engine lifetime: the window tells the engine when it closes (`/closing`), and the launcher also watches the window's browser; the engine then stops within about 15 s. Without either signal it stops after 30 minutes with no request (a minimised window pings about once a minute). With LAN on it never stops by itself.
- Installer: `py tools\make_icon.py` (icon), then `py tools\make_installer.py` builds `dist\HalfPaceERP-Setup-<version>\` and its zip, bundling the Python this script runs with (pruned to about 34 MB). `installer\installer.pyw --silent --dir <folder> [--mode client --server-url <address>]` installs without the window.

## Publishing an update
1. Bump `app\version.json` (version, notes).
2. Run `py tools\make_release.py`. It writes to `dist\`: `HalfPaceERP-app-<version>.zip` (what the updater installs), its `.sha256`, and `HalfPaceERP-<version>.zip` (full package for new users).
3. Create a GitHub release with tag `v<version>` and attach the three files, for example:
   `gh release create v0.7.3 dist\HalfPaceERP-app-0.7.3.zip dist\HalfPaceERP-app-0.7.3.zip.sha256 dist\HalfPaceERP-0.7.3.zip --title "HalfPace ERP 0.7.3" --notes-file dist\notes.md`
   Also attach `dist\HalfPaceERP-Setup-<version>.zip` for new installs.
4. On each computer, set the repository once in Help > Update Settings (or put it in `app\update.json` before building, so every copy knows it). The app then checks once a day at startup and installs with one confirmation; company data is never touched.

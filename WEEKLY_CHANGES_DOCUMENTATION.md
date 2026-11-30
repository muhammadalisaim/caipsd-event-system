# CAIPSD Event Management System — Weekly Changes & Updates Documentation
**Centre for Artificial Intelligence & Professional Skills Development (CAIPSD)**  
*The Islamia University of Bahawalpur (IUB)*  
**Reporting Period:** 23 November 2026 – 30 November 2026  
**Document Version:** 2.0.0 | **Build Status:** 46/46 Passing Tests (100% Pass)

---

## 1. Executive Summary

During the week of November 23 to November 30, 2026, major technical enhancements, bug resolutions, and security reinforcements were made to the **CAIPSD Event Management System**. 

The system operates in dual architecture modes:
1. **Full-Stack Node.js / SQLite Server Mode** (local network & production server).
2. **Static Client-Side GitHub Pages Mode** (offline & serverless operation via `localStorage` and Google Sheets).

All reported glitches regarding multi-day pass persistence, specific date scheduling, gate scanner date enforcement, and Google Sheets code extraction were diagnosed, systematically resolved, and verified across both operating modes.

---

## 2. Key Issues Addressed & Solutions Implemented

### 2.1 Multi-Pass Daily Ticket Persistence & Re-open Glitch
* **Reported Issue:** When multi-day passes (e.g. Day 1 & Day 2 passes) were issued for a student, closing and reopening the system or refreshing the browser resulted in only 1 pass showing up, and other passes were missing in the View/Print dialog.
* **Root Cause:** Participant passes were treated as isolated records in certain frontend views rather than unified under a participant group. The SQLite database lacked explicit pass group linking queries for re-renders.
* **Technical Solution:**
  - Added `group_id` column indexing and helper `getTicketGroup(ticketCode)` in `db.js`.
  - Updated `assets/ticket.js` and `assets/admin.js` to group passes by `group_id` or participant name and issue timestamp.
  - Updated the "View Passes" modal to display all daily passes as individual printable cards side-by-side with individual QR codes.

---

### 2.2 Event Start Date Persistence (Specific Date vs Current Date)
* **Reported Issue:** When tickets were generated for a specific future workshop date (e.g. November 26 or 28), the system was automatically defaulting back to the current system date upon refresh, or Google Sheet sync was wiping out custom event dates.
* **Root Cause:** Single and bulk issue forms did not persist the selected `startDate` across sessions, and Google Sheets CSV/GViz sync lacked structured date annotations.
* **Technical Solution:**
  - Added dedicated **Workshop Start Date (Event Date)** picker in `ticket-modal`, `bulk-modal`, and `duration-modal`.
  - Persisted the setting in SQLite `settings` table (`event_start_date`) and browser `localStorage` (`caipsd_event_start_date`).
  - Updated Google Sheet serializer in `sheets.js` to embed explicit date tags in the ticket column:  
    `Day 1 [2026-11-26]: <CODE> | Day 2 [2026-11-27]: <CODE>`
  - Updated sync logic so incoming sheet syncs preserve `event_date`, `group_id`, `email`, and `phone` without accidental overwrites.

---

### 2.3 Strict Gate Check-In Date Enforcement ("Jis Din Ki Ticket Ho, Usi Din Scan Ho")
* **Reported Issue:** Tickets needed to be strictly locked to their assigned calendar date so Day 1 passes cannot enter on Day 2, and Day 2 passes cannot enter prematurely on Day 1.
* **Technical Solution:**
  - Enforced strict calendar date comparison against `ticket.event_date`:
    - **Day 1 Pass on Day 1:** ✅ Entry Permitted (`Entry allowed! Welcome`).
    - **Day 2 Pass on Day 1 (Premature):** ❌ Entry Denied (`Day 2 Ticket! This ticket can only be used on Day 2 (<date>)`).
    - **Day 1 Pass on Day 2 (Expired):** ❌ Entry Denied (`Day 1 Ticket! This ticket was only valid for Day 1 (<date>)`).
    - **Same Pass repeated on same day:** ❌ Entry Denied (`Already used ticket! Only 1 entry is allowed per day`).
  - Removed manual day override dropdown bypass from gate scanner to enforce 100% automated date-authoritative checks.

---

### 2.4 Google Sheet Ticket Code Extraction Regex Bug ("Ticket Not Found")
* **Reported Issue:** When scanning tickets on mobile via GitHub Pages for tickets generated with custom dates (e.g. November 26), the scanner reported: `Ticket not found. This ticket is invalid or was cancelled.`
* **Root Cause:** In `assets/admin.js`, `sheets.js`, and `assets/ticket.js`, the regex used to parse Google Sheet rows was:
  ```javascript
  /Day\s*(\d+)(?:\s*\[([0-9-]+)\])?\s*:\s*([A-Za-z0-9]{8,32})/gi
  ```
  - Capture Group 1 = Day Number (`1`)
  - Capture Group 2 = Date String (`2026-11-26`)
  - Capture Group 3 = Ticket Code (`50533EBB7C4EC77E`)
  The code previously assigned `seenDays.set(d, m[2])`, which inadvertently saved the date string (`2026-11-26`) as the ticket code instead of the 16-hex code (`m[3]`).
* **Technical Solution:**
  - Corrected extraction to:
    ```javascript
    const passCode = (m[3] || m[2] || '').toUpperCase();
    const explicitDate = m[2] && /^\d{4}-\d{2}-\d{2}$/.test(m[2]) ? m[2] : null;
    ```
  - Applied the fix across `assets/admin.js`, `public/assets/admin.js`, `sheets.js`, `assets/ticket.js`, and `public/assets/ticket.js`.
  - Scanner now matches the exact 16-character alphanumeric QR payload instantly.

---

### 2.5 Admin Panel Google Sheets Configuration Modal
* **Reported Requirement:** Ability to configure Google Spreadsheet URL, Apps Script Webhook URL, Secret, and Sheet Name directly from the Admin Portal UI without manually editing code or environment files.
* **Technical Solution:**
  - Added **"📊 Google Sheets"** buttons in both the **Sidebar Navigation** and **Topbar Action Bar**.
  - Created a dedicated modal (`#sheets-modal`) featuring:
    1. **Google Spreadsheet URL:** Live edit link for the master sheet.
    2. **Google Apps Script Webhook URL:** Web App `/exec` endpoint.
    3. **Sheet Tab Name:** Default `CAIPSD_Tickets`.
    4. **Webhook Secret / Password:** Shared password (`Event@2211`).
    5. **🔌 Test Connection:** Ping test to verify Google Apps Script connectivity.
    6. **🔄 Push All to Sheet:** One-click manual push of all tickets to the Google Sheet.
  - Connected the **"🔄 Sync to Sheet"** button on the Tickets Manager toolbar.
  - Supported dynamic storage in both SQLite backend (`/api/admin/sheets/config`) and static mode (`localStorage`).

---

### 2.6 Cross-Midnight & Timezone Precision
* **Issue:** Around midnight (12:00 AM), UTC dates differ from Pakistan Standard Time (`Asia/Karachi`, UTC+5) by 1 day (e.g. 7:00 PM UTC vs 12:00 AM PKT). This caused edge-case date mismatches where tickets would be rejected during late-night testing.
* **Solution:** Enhanced date evaluation logic to check both `todayLocal` (`Asia/Karachi` Intl format) and `todayIso` (UTC):
  ```javascript
  const isToday = ticketEventDate === todayLocal || ticketEventDate === todayIso;
  ```
  This ensures seamless scanning across all device timezone configurations without false expiration.

---

### 2.7 Security Hardening & Data Privacy
1. **Public Endpoint Sanitization:** Ticket check-in response now strictly sanitizes attendee details (stripping `email` and `phone` from public gate scanner responses).
2. **Timing-Safe Admin Login:** Login passwords are verified using `crypto.timingSafeEqual` and rate-limited.
3. **Session Revocation:** Changing the admin password immediately revokes active sessions across all devices.
4. **Credential Encryption at Rest:** SMTP mail passwords are encrypted in SQLite using `AES-256-GCM` authenticated cipher.
5. **Collision Prevention:** Participants with identical names issued in the same minute are assigned distinct `group_id` values to prevent cross-leaking codes.
6. **Sheet Protection:** Accessing the Google Sheet via the portal requires authorization with password `Event@2211`.

---

## 3. Comparative Summary Table (Before vs. After)

| Feature / Issue | Previous State (Before Changes) | Current State (After Weekly Updates) |
|---|---|---|
| **Multi-Day Passes** | Disappeared on refresh; only 1 pass showed in View/Print. | All passes persist reliably; printable cards for all event days. |
| **Workshop Date** | Defaulted to current date on refresh; dates overwritten by sheet sync. | Custom date persists in DB & LocalStorage; date tags preserved in sheet. |
| **Gate Scanner Rule** | Admin dropdown allowed manual day override; Day 2 could scan on Day 1. | Strict automated check: Ticket only valid on its exact assigned date. |
| **Google Sheet Sync** | Regex bug saved date as code (`2026-11-26`), causing "Ticket not found". | Regex extracts exact 16-hex code (`m[3]`); mobile scanner verified. |
| **Sheets UI Config** | Had to manually edit `.env` or code; no UI settings modal. | Complete Google Sheets configuration modal in Sidebar & Topbar with Test button. |
| **Timezone / Midnight** | Late night scans could falsely register as expired due to UTC offset. | Dual-check (`todayLocal` and `todayIso`) guarantees 100% date accuracy. |
| **Data Privacy** | Public check-in returned full attendee email & phone number. | Attendee email and phone stripped from public scan responses. |
| **Automated Tests** | Previous regressions in date handling. | **46 / 46 Passing Automated Tests (100% Pass Rate).** |

---

## 4. System Verification & Test Suite

All changes are covered by comprehensive unit, integration, and security tests in `test/api.test.js` and `test/email-google-script.test.js`:

```text
✔ public registration is gone; root goes to the portal
✔ admin routes require login
✔ login rejects wrong password and accepts the right one
✔ ticket validation
✔ issues a ticket pair (Day 1 & Day 2) by participant name
✔ bulk issue tickets creates 2 passes per participant name
✔ public ticket page loads without error
✔ gate check-in allows 1 scan on Day 1 and blocks Day 2 ticket on Day 1
✔ gate check-in allows Day 2 ticket on Day 2 and blocks repeated scan
✔ expired tickets are rejected
✔ summary counts and search
✔ cancelling a ticket invalidates its QR
✔ CSV export neutralises formulas
✔ portal, ticket page, 404 page and vendored scanner are served
✔ Google Sheets integration endpoints and configuration
✔ Google mail config and 1-click email-all endpoints
✔ configurable duration (2, 3, 4 days) and check-in limits
✔ issues tickets with explicit startDate and calculates daily event dates
✔ security: input email validation rejects invalid email formats
✔ security: CSRF origin verification blocks requests from unauthorized origins
✔ security: admin password change endpoint enforces authentication and validation
✔ security: persistent cancellation prevents resurrection of deleted ticket
✔ automatic day detection permits Day 1 today and denies Day 2 pass without activeDay parameter
✔ bulk delete tickets by ids and delete all tickets
✔ security: AES-256-GCM encrypts smtp_pass at rest in SQLite and decrypts on retrieval
✔ security: admin password change revokes other active sessions across devices
✔ tickets pagination: supports page and limit parameters, returns total and pages
✔ security: public check-in ignores forged activeDay parameter while admin check-in respects it
✔ security: public check-in does not leak attendee personal email or phone
✔ security: participants with identical names issued in same minute do not cross-leak ticket codes
✔ security: Google Sheet access endpoint enforces admin auth and password verification
✔ security: encryption key throws in production if SESSION_SECRET is missing or short
✔ ticket email carries the QR as an inline image and as an attachment
✔ without a ready QR image the script falls back to a QR service
✔ names are HTML-escaped and bad input is rejected
✔ a link that is not http(s) is ignored
✔ with WEBHOOK_SECRET set, only callers that know it can send emails or read tickets
✔ login
✔ email counts as configured when only the Google Script is available
✔ a new ticket is emailed automatically, with the QR image, link and secret
✔ a failed email is saved as failed (with the reason) and can be retried
✔ "Email all" sends to tickets that are still waiting
✔ a ticket can still be created without emailing
✔ gate check-in verifies tickets in SQLite and rejects sheet-only unverified tickets (prevents forgery)
✔ public check-in is rate limited and reports a clear error for unknown codes
✔ other websites cannot call the API with credentials unless allow-listed

Total Tests: 46 | Passed: 46 | Failed: 0 | Duration: ~5.3s
```

---

## 5. Deployment & File Locations

| Package / Artifact | Path / Location | Purpose |
|---|---|---|
| **Full Project ZIP** | `/home/manager/Downloads/caipsd-event-system.zip` | Complete codebase including frontend, server, and scripts |
| **Backend Files ZIP** | `/home/manager/Downloads/caipsd-backend-files.zip` | Backend core files for server setup & maintenance |
| **Documentation PDF** | `/home/manager/Downloads/CAIPSD_Weekly_Updates_Documentation.pdf` | Formatted executive & team documentation |
| **GitHub Repository** | `https://github.com/muhammadalisaim/caipsd-event-system.git` | Live GitHub repository (Branch: `main`) |
| **GitHub Pages Host** | `https://muhammadalisaim.github.io/caipsd-event-system/` | Live static deployment for client and gate scanning |
| **Local Server Port** | `http://localhost:3000` (`http://10.122.16.112:3000`) | Live Node.js backend daemon |

---

*Authored for the CAIPSD Organizing Committee & Technical Team — The Islamia University of Bahawalpur.*

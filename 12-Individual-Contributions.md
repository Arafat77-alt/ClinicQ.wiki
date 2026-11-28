# 12. Individual Contributions

**Owner:** Arafat(A) compiles
**Status:** DONE



## What this page must contain

- [ ] Format: "[Name] (GitHub: @username) contributed [X] merged pull requests (#list) and led [modules/features]. Beyond feature implementation, [Name] was responsible for [non-code deliverables]."
- [ ] PR numbers must match the GitHub pull request list.

## Content

# 12. Git Evidence & Contribution Log

**Owner:** Shibly Arafat Chowdhury (2211452)  
**Status:** Done  

## 12.1 Repository Summary & Release Baseline

* **Repository:** `https://github.com/Arafat77-alt/ClinicQ`
* **Final Release Branch & Commit (`main`):** `ebc64fa` (*Merge pull request #43 from Arafat77-alt/fix/wire-booking-and-leave-notifications*)
* **Total Merged Pull Requests:** 43 (`PR #1` – `PR #43`)
* **Total Non-Merge Commits:** 71 (`git shortlog -sn --no-merges`)

---

## 12.2 Team Feature Ownership & Contribution Matrix

| Team Member (ID) | GitHub Author | Commits | User Stories & Requirements | Implemented Features, PRs & Key Files | Report & QA Contributions |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Shibly Arafat Chowdhury** (`2211452`) | `Arafat77-alt` | **42** | **AUTH-01 to AUTH-06**, **BOOK-01 to BOOK-05**, **ADMIN-01 to ADMIN-03**, **SEC-01 to SEC-03**, **USAB-04** | • Django project architecture, Docker setup, authentication & RBAC (`accounts`), patient OTP registration/login, staff lockout, and password reset<br>• Doctor search, slot availability, online booking/rescheduling/cancellation, and doctor leave management (`booking`, `scheduling`)<br>• **Cross-Module Bug Fixes & UI Polish:** Restored missing Complete/Skip consultation controls and plain-language form errors (**PR #37**, **PR #40**), fixed Call-Next bracketed refusal text (**PR #41**), added the global **Show / Hide** password toggle and `DEBUG` **SMS Sandbox** OTP popup (**PR #42**, `9e92560`), and wired `send_booking_confirmation`, `send_cancellation_confirmation`, and `send_leave_notice` into booking and leave workflows (**PR #43**, closing `AT-D07` and `AT-D08`) | • Report Sections 4, 7, 10, 11 & 12<br>• Cross-tested Fahim's features (`AT-F01` to `AT-F08`)<br>• Final Wiki aggregation and release verification (**PR #43**) |
| **Muhtasim Haque Munim** (`2321118`) | `Munim` (`@munim456`) | **15** | **AUTH-00**, **SEC-04**, **QUE-01, QUE-06, QUE-07, QUE-11**, **NOT-00, NOT-01, NOT-03** | • **PR #4, #11:** Guardian rules (`AUTH-00`) and OTP expiry/3-attempt/15-min block rules (`SEC-04`)<br>• **PR #28, #29, #30, #36, #40, #41:** Receptionist check-in (`QUE-01`), doctor live queue (`QUE-06`), call next + plain-text refusal fix (`QUE-07`), and public "Now Serving" display (`QUE-11`)<br>• **PR #8, #31, #32:** Console `send_sms`/`send_email` helpers (`NOT-00`), `Notification` model, booking confirmation (`NOT-01`), and leave notice (`NOT-03`) | • Report Section 8 (Nielsen's 10 Usability Heuristics, Lighthouse & WAVE accessibility audits)<br>• Reported `NOT-01` / `NOT-03` wiring findings in test log |
| **Sakif Ishmam** (`2220681`) | `Ishmam2222` | **10** | **QUE-04, QUE-08**, **SCH-01**, **SYS-02 (COMP-02)**, **MAIN-03, MAIN-04**, **BR-10, BR-12, PERF-03** | • **PR #19, #27:** Rolling 20-visit 5-minute EWT range (`BR-12`), 3s live queue refresh (`PERF-03`), and consultation complete/skip logic (`BR-10`, `queueing/estimate.py`, `live.py`, `completion.py`)<br>• **PR #20:** Admin doctor profiles (`SCH-01`, `D1`/`D2` codes, deactivation guard)<br>• **PR #21:** 360px phone layout, table wrappers & `44 × 44 px` touch targets (`templates/base.html`, `accounts/test_phone_layout.py`)<br>• **PR #22:** Ruff config (`pyproject.toml`), PR template & GitHub Actions CI (`.github/workflows/ci.yml`) | • Report Sections 5, 6 & 9 (Coding Standards, Sphinx autodoc build, Static Analysis: Ruff 0 errors, Bandit 0 issues across 4,783 LOC, Pylint 9.97/10)<br>• Documented 5 code review findings and fixes |
| **Mozammel Rahman Fahim** | `2321341` (`@RahmanFahim`) | **4** | **SYS-04**, **QUE-03, QUE-09, QUE-10**, **VIS-01**, **BR-08, BR-09, BR-10, BR-14, BR-15, PRIV-05** | • **PR #23:** A4 printable daily doctor schedule (`reports/`)<br>• **PR #24:** Receptionist walk-in registration & sequential token generator (`D1-001`, `queueing/walkin.py`)<br>• **PR #25:** Emergency priority flagging with audit reason (`BR-08`/`09`), remove/return queue actions (`BR-10`), and "Today's queues" board (`queueing/queue_actions.py`)<br>• **PR #26:** Doctor consultation visit notes (`consultation` app) with role privacy (`PRIV-05`) and 24-hour edit window (`BR-15`) | • GitHub Wiki structure & Report Sections 1–3 (`PR #34`, SRS v1.2 & expanded SDS with 25 use cases)<br>• Trello board synchronization<br>• Cross-tested Ishmam's features (`AT-C01` to `AT-C10`), catching the `QUE-08` button bug fixed in `PR #40` |

---

## 12.3 Git Shortlog & Recent Main Branch Commits

```text
$ git shortlog -sn --no-merges
    41  Arafat77-alt
    15  Munim
    10  Ishmam2222
     4  Fahim

$ git log -n 5 --oneline
ebc64fa (HEAD -> main, origin/main) Merge pull request #43 from Arafat77-alt/fix/wire-booking-and-leave-notifications
0e1a597 Merge pull request #42 from Arafat77-alt/polish/password-toggle-and-sandbox-otp
9e92560 UI: add global password visibility toggle and debug SMS OTP popup
aeb4343 Merge pull request #41 from Arafat77-alt/fix/QUE-07-message-format





---
[← Back to Home](Home)

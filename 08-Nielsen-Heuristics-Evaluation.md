# 8. Nielsen's Heuristics Evaluation

**Owner:** Munim (B)
**Status:** Done

## 8.1 Evaluation Setup and Evaluators (USAB-01)

To satisfy SRS requirement *USAB-01* ("A heuristic evaluation by at least 3 team members shall find no unresolved severity 3 or 4 problems"), three team members evaluated ClinicQ's desktop and mobile (360 px width, *COMP-02*) interfaces after the UI freeze. Each evaluator confirmed to the team that they carried out their part.

**Evaluators:**
1. **Muhtasim Haque Munim (2321118):** patient booking, live queue status and the public waiting-room display
2. **Shibly Arafat Chowdhury (2211452):** receptionist check-in, walk-in intake, emergency flag and the printed schedule
3. **Sakif Ishmam (2220681):** doctor live queue, complete and skip controls, and admin staff and doctor management

**Tools used:**
- **Google Lighthouse** (Accessibility category) in Chrome, run on 28 November 2026.
- **WAVE (WebAIM)** browser extension.
- **Chrome DevTools Device Toolbar** at 360 px width, to check sideways scrolling and touch-target size (*SYS-02*, *COMP-02*).

**Manual evaluation:** The ten heuristics were checked by hand across the four roles, with most attention to #1 Visibility of system status, #3 User control and freedom, #4 Consistency and standards, #5 Error prevention, #7 Flexibility and efficiency of use, and #9 Help users recognize, diagnose and recover from errors (*USAB-06*).

### Severity scale (0-4)
- **0:** Not a usability problem
- **1:** Cosmetic problem only
- **2:** Minor problem, low priority
- **3:** Major problem, high priority
- **4:** Catastrophe, must be fixed before release

---

## 8.2 Heuristic Findings and Corrective Actions

All severity 3 and 4 findings were resolved before release, leaving **0 unresolved severity 3 or 4 issues** (*USAB-01*). Remaining severity 2 findings are listed as not fixed.

| # | Screen / Flow | Issue Found | Heuristic Violated | Severity | Fix Applied and Verification |
|:---:|:---|:---|:---|:---:|:---|
| 1 | Doctor live queue | After "Call next", no Complete or Skip buttons were shown, so the doctor could not finish a visit or skip a patient. | #1 Visibility of system status; #3 User control and freedom | 4 | Complete and Skip controls added (PR #37) and tested (PR #38). The Complete visit button was later corrected on the current main branch (PR #40). |
| 2 | Mobile views (360 px) | Buttons and tables had no minimum touch-target size or scroll wrapper, causing cramped taps and sideways scrolling (*COMP-02*). | #4 Consistency and standards; #7 Flexibility and efficiency of use | 3 | Minimum 44 px size on buttons and inputs, and horizontal scroll on tables, in templates/base.html. Tested in accounts/test_phone_layout.py. |
| 3 | Staff and queue forms | Invalid submissions showed inconsistent or technical error text (*USAB-06*). | #9 Help users recognize, diagnose and recover from errors | 3 | Plain-language inline errors (PR #37). |
| 4 | Reception walk-in and home dashboard | A duplicate validation alert appeared on walk-in submission, and neighbouring buttons were too close together on mobile. | #4 Consistency and standards; #8 Aesthetic and minimalist design | 2 | Duplicate banner removed and button spacing added (PR #35, commit 1b0b6ba). |
| 5 | Patient live queue and public display | Waiting patients needed to see position and waiting time update without a reload (*PERF-03*). | #1 Visibility of system status | 1 | Automatic 3-second update of position and waiting-time range (BR-12), PR #27 and PR #36. |
| 6 | Patient booking and cancellation | Booking needed protection against double booking and against cancelling within 2 hours of the slot (*BR-01*, *BR-04*). | #5 Error prevention | 1 | Database uniqueness constraint (*REL-02*, PR #6) and 2-hour cancellation rule (PR #17). |
| 7 | Doctor live queue (Call next) | The refusal message "A patient is already in consultation. Complete or skip that patient before calling the next one." was shown inside square brackets and quotation marks, like a raw list. | #9 Help users recognize, diagnose and recover from errors; #8 Aesthetic and minimalist design | 2 | Fixed in PR #41 (commit 83c883f): the message text is now shown without brackets, with a test in queueing/test_call_next.py. 347 tests pass and Ruff is clean. Verified on screen. |
| 8 | Doctor live queue | One text element has insufficient contrast against its background (Lighthouse and WAVE). | #8 Aesthetic and minimalist design (accessibility, *USAB-04*) | 2 | Not fixed before the deadline. Listed for follow-up. |
| 9 | All audited pages | Lighthouse reported buttons without an accessible name and elements with a positive tabindex value. | #7 Flexibility and efficiency of use (accessibility, *USAB-04*) | 2 | Not fixed before the deadline. Cause not confirmed. |
| 10 | Staff login, add staff, and first-time password change (`/login/`, `/staff/`, `/password_change/`) | Masked password inputs prevented staff and admins from verifying complex temporary or reset passwords while typing, increasing lockout risk (*SEC-03*, *USAB-04*). | #5 Error prevention; #7 Flexibility and efficiency of use | 2 | Fixed in PR #42 (commit `9e92560`): added a global accessible **Show / Hide** password toggle (`aria-pressed`, 44 px touch target) across all password fields in `templates/base.html`. |
| 11 | Patient registration and OTP login (`/patient/register/verify/`, `/patient/login/verify/`) | In local sandbox environments without a live SMS gateway, testers had to inspect server logs to read their 6-digit OTP code. | #1 Visibility of system status | 1 | Fixed in PR #42 (commit `9e92560`): added a `DEBUG`-only **SMS Sandbox** notification popup in `accounts/views.py` and `templates/base.html` that displays the OTP and auto-dismisses once the entered digits match. |

Evidence for finding 7 :

<img width="937" height="896" alt="07-Evidence for finding 7" src="https://github.com/user-attachments/assets/1dd853e6-e089-42e4-aef3-7d75975b8cb2" />


---
## 8.3 Automated Results (Lighthouse and WAVE)

Both tools were run on 28 November 2026 against the local build at 127.0.0.1:8000, using made-up demo data.

| Page | Role | Lighthouse Accessibility | WAVE |
|---|---|---|---|
| Check in a patient (mobile view) | Receptionist | 91 | 0 errors, 0 contrast errors, 0 alerts |
| Find a doctor | Receptionist | 91 | 0 errors, 0 contrast errors, 0 alerts |
| Today's schedule (print page) | Receptionist | 88 | 0 errors, 0 contrast errors, 0 alerts |
| My live queue | Doctor | 82 | 0 errors, 1 contrast error, 1 alert |

Mobile (360 px) runs on Check in a patient: Lighthouse Accessibility 91 (failed items: buttons without an accessible name, tabindex value greater than 0); WAVE 0 errors, 0 contrast errors, 0 alerts, AIM score 10/10. See the screenshots below.

**Summary:** Scores range from 82 to 91, and WAVE found no hard errors on the pages tested. The doctor's live queue scored lowest because of one low-contrast element, and WAVE suggested a caption for its table. Lighthouse reported two failures on every page: buttons without an accessible name and a positive tabindex value.

**Positive points:** the page language is declared, each page has one h1 and a logical heading order, the schedule is a real table with header cells, form fields are labelled, status is shown with text and not by colour alone, and the emergency notice ("call 999") is visible.

**Recommended follow-up (not done before the deadline):** darken the low-contrast text to at least 4.5:1, add captions to the queue and schedule tables, and give icon-only buttons an accessible name.

<img width="1907" height="885" alt="08-mobile-lighthouse" src="https://github.com/user-attachments/assets/b04612a3-c764-45cb-943b-49a766a482e1" />

<img width="1912" height="906" alt="08-lighthouse-find_doctor" src="https://github.com/user-attachments/assets/eee91c5e-b801-4d6c-858c-b28ba14f3d34" />

<img width="1917" height="907" alt="08-wave-find_doctor" src="https://github.com/user-attachments/assets/c491e5a0-9c20-44a0-b13a-d430c5ab45f2" />

<img width="1895" height="912" alt="08-receptionist_wave" src="https://github.com/user-attachments/assets/e8924f28-9925-4272-bd54-16ff793a0d2b" />

<img width="1915" height="912" alt="08-receptionist_lighthouse" src="https://github.com/user-attachments/assets/10feb2a8-4512-4019-af40-2b16fe07f318" />

<img width="1892" height="890" alt="08-wave-doctor-queue" src="https://github.com/user-attachments/assets/e7c4d801-f1a6-47bb-84ef-64642e893e3d" />

<img width="1887" height="947" alt="08-lighthouse-doctor-queue png" src="https://github.com/user-attachments/assets/20540e7d-6686-482f-80fa-28fab66187b4" />

<img width="452" height="807" alt="08-mobile-wave" src="https://github.com/user-attachments/assets/6f2fdc44-2a0d-4ec0-9493-18d34068362c" />

---

## 8.4 Limitations

Automated tools find only part of the problems. The screenshots show the top of each Lighthouse report, so more failed items may exist. The patient "My appointments" page was checked by hand and not with Lighthouse or WAVE. Manual keyboard and screen-reader testing was not carried out.

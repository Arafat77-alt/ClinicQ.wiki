# 1. Software Requirements Specification (SRS)

**Owner:** Fahim (C)  
**Status:** Done  
**Document:** ClinicQ Software Requirements Specification, **version 1.2**  
**Base document:** [`docs/SRS/ClinicQ_SRS.pdf`](https://github.com/Arafat77-alt/ClinicQ/blob/main/docs/SRS/ClinicQ_SRS.pdf) (v1.1, submitted 28 October 2026)

The full SRS (purpose, scope, risks, personas, 62 user stories with Given / When / Then confirmations,
non-functional requirements, 16 business rules, data requirements, release plan) is the PDF above. This
page records **what changed in version 1.2** and adds the **implementation traceability** that links every
requirement to the pull request and the tests that deliver it.

Contents
- [1.1 Revision history](#11-revision-history)
- [1.2 Changes in version 1.2](#12-changes-in-version-12)
- [1.3 Traceability: Must stories to pull requests and tests](#13-traceability-must-stories-to-pull-requests-and-tests)
- [1.4 Foundation and quality pull requests](#14-foundation-and-quality-pull-requests)
- [1.5 Should and Could stories: status](#15-should-and-could-stories-status)
- [1.6 Business rules to tests](#16-business-rules-to-tests)
- [1.7 Non-functional requirements: evidence](#17-non-functional-requirements-evidence)
- [1.8 Actual delivery against the release plan](#18-actual-delivery-against-the-release-plan)
- [1.9 Appendix C (v1.2): elicitation and validation log](#19-appendix-c-v12-elicitation-and-validation-log)
- [1.10 Check against the faculty SRS guideline](#110-check-against-the-faculty-srs-guideline)

---

## 1.1 Revision history

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | October 2026 | ClinicQ team | First draft. Reviewed for consistency; the findings are listed in SRS Appendix A.5. |
| 1.1 | 28 Oct 2026 | ClinicQ team | Consistency review: stories, rules, non-functional requirements, risks and release plan cross-checked; dependency fixes in A.5 (QUE-10, NOT-03 and SYS-04 raised to Must). Submitted version. |
| 1.2 | 25 Nov 2026 | Mozammel Rahman Fahim | Queue-entry states aligned with the design and the code (§3.3, §1.6); implementation traceability added (A.6, this page); actual delivery recorded (B.1); Appendix C updated with real validation activities only; Should/Could status recorded. |

## 1.2 Changes in version 1.2

Each change below is written so it can be copied into the SRS document.

### Change 1: Queue entry states (§3.3, below the appointment lifecycle table)

The sentence in v1.1, *"Queue entry states: Waiting, Called (In Consultation), Skipped (returns to Waiting),
Done, Removed."*, did not match the SDS queue entry state diagram or the implemented model
(`queueing/models.py`, `QueueEntry.State`). It is replaced with:

> **Queue entry states.** A queue entry is in exactly one of these states:
>
> | State | Meaning | Can change to |
> |---|---|---|
> | Waiting | Checked in (or registered as a walk-in) and waiting to be called. | Called, In Consultation, Removed |
> | Called | The doctor has called the patient, who has not yet arrived in the room. | In Consultation, Waiting (skip, first time), Reception to decide (second skip) |
> | In Consultation | The doctor is seeing the patient. At most one per doctor (BR-11). | Completed, Waiting (skip, first time), Reception to decide (second skip) |
> | Reception to decide | Skipped twice (BR-10). Only reception can act. | Waiting (returned behind current waiters), Removed |
> | Completed | The consultation is finished and its duration is recorded. | Final |
> | Removed | Taken out of the queue by reception, with a reason. The appointment becomes Cancelled. | Final |
>
> In Release 1, **Call next** (QUE-07) moves the first waiting patient directly to *In Consultation*
> (one click). *Called* is kept for a later "call, then start" flow and for the waiting-room display (QUE-11).
> "Skipped" is an event, not a state: a skipped patient returns to *Waiting* or moves to *Reception to decide*.

### Change 2: New terms (§1.6 Definitions)

| Term | Meaning |
|---|---|
| Called | A queue state: the doctor has called the patient's token but the consultation has not started. |
| Reception to decide | A queue state for a patient who was skipped twice. Only a receptionist can return them to the queue or remove them (BR-10). |
| Effective time | The time used to order the queue (BR-08): the slot start for on-time appointment patients, the check-in time for walk-ins and late arrivals, and "now" after a skip or a return. |

### Change 3: New Appendix A.6, implementation traceability

Sections [1.3](#13-traceability-must-stories-to-pull-requests-and-tests) to
[1.7](#17-non-functional-requirements-evidence) of this page are added to the SRS as Appendix A.6.

### Change 4: New Appendix B.1, actual delivery

Section [1.8](#18-actual-delivery-against-the-release-plan) is added after the release plan.

### Change 5: Appendix C

C.1 is kept unchanged. C.2 is replaced by the version in [1.9](#19-appendix-c-v12-elicitation-and-validation-log).

### Change 6: Cover page and page headers

"v1.1 (draft)" becomes "v1.2"; the date becomes the final submission date.

---

## 1.3 Traceability: Must stories to pull requests and tests

All 26 **Must** stories of Release 1 are mapped to the merged pull request that delivered them.
PR numbers, authors and merge dates are taken from the GitHub pull request list of
`Arafat77-alt/ClinicQ`. "Opened by" is the GitHub account that opened the pull request.

| Story | Title (short) | Pts | PR | Branch | Opened by | Merged (UTC) | Automated tests | Acceptance test |
|---|---|---|---|---|---|---|---|---|
| AUTH-01 | Patient registers with mobile number and OTP | 5 | [#16](https://github.com/Arafat77-alt/ClinicQ/pull/16) | `feature/AUTH-01-02-patient-otp` | Arafat77-alt | 19 Nov 2026 | `accounts/test_patient_auth.py`, `accounts/test_otp.py` | AT-B01, AT-B02 |
| AUTH-02 | Patient logs in with OTP and logs out | 3 | [#16](https://github.com/Arafat77-alt/ClinicQ/pull/16) | `feature/AUTH-01-02-patient-otp` | Arafat77-alt | 19 Nov 2026 | `accounts/test_patient_auth.py` | AT-B03, AT-B04 |
| AUTH-05 | Admin creates staff accounts | 5 | [#7](https://github.com/Arafat77-alt/ClinicQ/pull/7) | `feature/AUTH-05-staff-accounts` | Arafat77-alt | 14 Nov 2026 | `accounts/tests.py` | — |
| AUTH-06 | Staff login, lock after 5 wrong passwords, reset | 3 | [#9](https://github.com/Arafat77-alt/ClinicQ/pull/9) | `feature/AUTH-06-staff-login` | Arafat77-alt | 15 Nov 2026 | `accounts/tests.py` | — |
| SCH-01 | Admin adds and edits doctor profiles | 3 | [#20](https://github.com/Arafat77-alt/ClinicQ/pull/20) | `feature/SCH-01-doctor-profiles` | Ishmam2222 | 21 Nov 2026 | `scheduling/test_profiles.py` | AT-C01 to AT-C03 |
| SCH-02 | Doctor sets weekly availability | 5 | [#10](https://github.com/Arafat77-alt/ClinicQ/pull/10) | `feature/SCH-02-weekly-availability` | Arafat77-alt | 15 Nov 2026 | `scheduling/tests.py` | AT-B09 |
| SCH-03 | Doctor marks leave; appointments moved | 5 | [#14](https://github.com/Arafat77-alt/ClinicQ/pull/14) | `feature/SCH-03-doctor-leave` | Arafat77-alt | 18 Nov 2026 | `scheduling/test_leave.py` | AT-B10 |
| BKG-01 | Search doctors by name or specialty | 3 | [#12](https://github.com/Arafat77-alt/ClinicQ/pull/12) | `feature/BKG-01-02-search-and-slots` | Arafat77-alt | 17 Nov 2026 | `booking/test_availability.py` | — |
| BKG-02 | See a doctor's free slots | 3 | [#12](https://github.com/Arafat77-alt/ClinicQ/pull/12) | `feature/BKG-01-02-search-and-slots` | Arafat77-alt | 17 Nov 2026 | `booking/test_availability.py` | AT-B05 |
| BKG-03 | Book a free slot with a reason | 8 | [#17](https://github.com/Arafat77-alt/ClinicQ/pull/17) | `feature/BKG-03-patient-booking` | Arafat77-alt | 19 Nov 2026 | `booking/test_patient_booking.py`, `booking/tests.py` | AT-B06 |
| BKG-04 | See my appointments | 3 | [#17](https://github.com/Arafat77-alt/ClinicQ/pull/17) | `feature/BKG-03-patient-booking` | Arafat77-alt | 19 Nov 2026 | `booking/test_patient_booking.py` | — |
| BKG-05 | Cancel before the cut-off | 3 | [#17](https://github.com/Arafat77-alt/ClinicQ/pull/17) | `feature/BKG-03-patient-booking` | Arafat77-alt | 19 Nov 2026 | `booking/test_patient_booking.py` | AT-B07, AT-B08 |
| BKG-09 | Receptionist books by phone | 5 | [#13](https://github.com/Arafat77-alt/ClinicQ/pull/13) | `feature/BKG-09-reception-booking` | Arafat77-alt | 17 Nov 2026 | `booking/test_reception.py` | — |
| QUE-01 | Receptionist checks in a booked patient | 5 | [#28](https://github.com/Arafat77-alt/ClinicQ/pull/28) | `feature/QUE-01-checkin` | munim456 | 22 Nov 2026 | `queueing/test_checkin.py` | AT-D01 to AT-D03 |
| QUE-03 | Register a walk-in and give a token | 5 | [#24](https://github.com/Arafat77-alt/ClinicQ/pull/24) | `feature/QUE-03-walk-in` | RahmanFahim | 22 Nov 2026 | `queueing/test_walkin.py` | AT-A04 to AT-A06 |
| QUE-04 | Patient sees token, position and estimate live | 8 | [#19](https://github.com/Arafat77-alt/ClinicQ/pull/19), [#27](https://github.com/Arafat77-alt/ClinicQ/pull/27) | `feature/QUE-04-estimate`, `feature/QUE-08-completion` | Ishmam2222 | 21 and 22 Nov 2026 | `queueing/test_estimate.py`, `queueing/test_live.py` | AT-C09, AT-C10 |
| QUE-06 | Doctor sees live queue | 5 | [#29](https://github.com/Arafat77-alt/ClinicQ/pull/29) | `feature/QUE-06-doctor-queue` | munim456 | 23 Nov 2026 | `queueing/test_doctor_queue.py` | AT-D04 |
| QUE-07 | Doctor calls the next patient | 5 | [#30](https://github.com/Arafat77-alt/ClinicQ/pull/30), [#41](https://github.com/Arafat77-alt/ClinicQ/pull/41) | `feature/QUE-07-call-next` | munim456 | 23 Nov 2026 | `queueing/test_call_next.py` | AT-D05, AT-D06 |
| QUE-08 | Doctor completes or skips | 5 | [#27](https://github.com/Arafat77-alt/ClinicQ/pull/27), [#40](https://github.com/Arafat77-alt/ClinicQ/pull/40) | `feature/QUE-08-completion` | Ishmam2222 | 22 Nov 2026 | `queueing/test_completion.py` | AT-C06 to AT-C08 |
| QUE-09 | Flag an emergency with a reason | 3 | [#25](https://github.com/Arafat77-alt/ClinicQ/pull/25) | `feature/QUE-09-10-emergency-and-remove` | RahmanFahim | 22 Nov 2026 | `queueing/test_queue_actions.py` | AT-A07, AT-A08 |
| QUE-10 | Move or remove a patient with a reason | 3 | [#25](https://github.com/Arafat77-alt/ClinicQ/pull/25) | `feature/QUE-09-10-emergency-and-remove` | RahmanFahim | 22 Nov 2026 | `queueing/test_queue_actions.py` | AT-A09, AT-A10 |
| VIS-01 | Doctor records visit notes | 5 | [#26](https://github.com/Arafat77-alt/ClinicQ/pull/26) | `feature/VIS-01-visit-notes` | RahmanFahim | 22 Nov 2026 | `consultation/test_visit_notes.py` | AT-A11, AT-A12 |
| NOT-01 | Confirmation when booked, cancelled or rescheduled | 3 | [#31](https://github.com/Arafat77-alt/ClinicQ/pull/31) | `feature/NOT-01-booking-confirmation` | munim456 | 23 Nov 2026 | `notifications/test_booking_confirmation.py` | AT-D07 |
| NOT-03 | Notice when the doctor goes on leave | 3 | [#32](https://github.com/Arafat77-alt/ClinicQ/pull/32) | `feature/NOT-03-leave-notice` | munim456 | 23 Nov 2026 | `notifications/test_leave_notice.py` | AT-D08 |
| SYS-02 | Whole system usable on a phone | 3 | [#21](https://github.com/Arafat77-alt/ClinicQ/pull/21) (with [#18](https://github.com/Arafat77-alt/ClinicQ/pull/18)) | `feature/SYS-02-phone-layout` | Ishmam2222 | 21 Nov 2026 | `accounts/test_phone_layout.py` | AT-C04, AT-C05 |
| SYS-04 | Print today's schedule per doctor | 2 | [#23](https://github.com/Arafat77-alt/ClinicQ/pull/23) | `feature/SYS-04-print-schedule` | RahmanFahim | 22 Nov 2026 | `reports/tests.py` | AT-A01 to AT-A03 |

**Coverage of Release 1:** 26 of 26 Must stories (109 points) have a merged pull request with automated
tests. On 28 Nov 2026 the full suite on `main` (commit `aeb4343`) ran 347 tests, all passing. The *Acceptance test* column points to the rows of the [Acceptance Test Log](Acceptance-Test-Log),
which records whether each confirmation criterion was demonstrated (Definition of Done, Appendix D).

**Notes for reviewers**
- Some files were committed straight to `main` instead of through a pull request. They are recorded here so
  the trace is complete: `25998df` (SCH-01 page templates), `5b35f32` (QUE-04 live status page template),
  `1c36025` (URL wiring) and `61fac2a` (CI workflow and pull request template), all on 22 Nov 2026;
  `f3b67f6`, `549412e`, `73730ec`, `40b6ab8` (CI fixes) and `cfbbaa6` (mobile layout rules), all on 24 Nov 2026.
  (Commit IDs are those on `main` after its history was rewritten on 28 Nov 2026.)
- QUE-08: the business rules and tests are in PR #27. Cross-testing on 27 Nov 2026 (AT-C06 to AT-C08) found that the
  doctor's page had no Complete or Skip button. **Complete** was added by PR [#40](https://github.com/Arafat77-alt/ClinicQ/pull/40)
  (27 Nov). **Skip** is still not offered on the doctor's page; see the Acceptance Test Log, Bug 1.

## 1.4 Foundation and quality pull requests

These pull requests have no user story of their own. They build the models, rules and tooling the stories
depend on.

| PR | Title | Opened by | Merged (UTC) | Supports |
|---|---|---|---|---|
| [#1](https://github.com/Arafat77-alt/ClinicQ/pull/1) | Sprint 0: Django skeleton with Docker Compose | Arafat77-alt | 8 Nov 2026 | C-04, MAIN-01 |
| [#2](https://github.com/Arafat77-alt/ClinicQ/pull/2) | AUTH-00: custom user model with role field | Arafat77-alt | 11 Nov 2026 | SEC-01, all roles |
| [#3](https://github.com/Arafat77-alt/ClinicQ/pull/3) | AUTH-00: Patient model with clear duplicate mobile number message | Arafat77-alt | 11 Nov 2026 | A-10, USAB-06 |
| [#4](https://github.com/Arafat77-alt/ClinicQ/pull/4) | AUTH-00: block self-guardianship and limit guardian choices | munim456 | 18 Nov 2026 | AUTH-04 (partial) |
| [#5](https://github.com/Arafat77-alt/ClinicQ/pull/5) | SCH-00: Doctor model with unique code and role check | Arafat77-alt | 14 Nov 2026 | SCH-01, BR-14 |
| [#6](https://github.com/Arafat77-alt/ClinicQ/pull/6) | BKG-00: Appointment model with no-double-booking constraint | Arafat77-alt | 14 Nov 2026 | BR-01, REL-02, R-01 |
| [#8](https://github.com/Arafat77-alt/ClinicQ/pull/8) | NOT-00: console versions of send_sms and send_email | munim456 | 17 Nov 2026 | NOT-01, NOT-03 |
| [#11](https://github.com/Arafat77-alt/ClinicQ/pull/11) | SEC-04: one-time password rules | munim456 | 17 Nov 2026 | SEC-04, AUTH-01 |
| [#15](https://github.com/Arafat77-alt/ClinicQ/pull/15) | QUE-00: queue entry model, token numbers and queue order | Arafat77-alt | 18 Nov 2026 | BR-08 to BR-11, BR-14 |
| [#18](https://github.com/Arafat77-alt/ClinicQ/pull/18) | Polish shared base layout, navigation, forms and mobile navbar | Arafat77-alt | 19 Nov 2026 | SYS-02, COMP-02 |
| [#22](https://github.com/Arafat77-alt/ClinicQ/pull/22) | MAIN-03: Ruff config, PR template and GitHub Actions CI | Ishmam2222 | 21 Nov 2026 | MAIN-03, MAIN-04 |
| [#33](https://github.com/Arafat77-alt/ClinicQ/pull/33) | Docs: configure Sphinx autodoc and generate API documentation | Arafat77-alt | 24 Nov 2026 | MAIN-03 |

**Bug-fix pull requests after the feature freeze (24 November):**

| PR | Title | Opened by | Merged (UTC) | Fixes |
|---|---|---|---|---|
| [#35](https://github.com/Arafat77-alt/ClinicQ/pull/35) | Fix: button spacing on home dashboard, duplicate walk-in error removed | Arafat77-alt | 25 Nov 2026 | UI issues from cross-testing |
| [#37](https://github.com/Arafat77-alt/ClinicQ/pull/37) | Fix: add doctor complete/skip controls and clean form validation errors | Arafat77-alt | 26 Nov 2026 | QUE-08 (see note) |
| [#38](https://github.com/Arafat77-alt/ClinicQ/pull/38) | Test: unit tests for doctor live queue complete and skip endpoints | Arafat77-alt | 26 Nov 2026 | QUE-08 (see note) |
| [#40](https://github.com/Arafat77-alt/ClinicQ/pull/40) | Fix doctor live queue actions on current main | munim456 | 27 Nov 2026 | QUE-08: Complete button |
| [#41](https://github.com/Arafat77-alt/ClinicQ/pull/41) | QUE-07: format call-next refusal as plain text | munim456 | 28 Nov 2026 | QUE-07 message shown as a Python list |

*Note:* GitHub lists #37 and #38 as merged, but their changes are not in the current history of `main` (they were lost
when the history of `main` was rewritten); #40 restored the Complete action. PR #34 (opened by RahmanFahim, 25 Nov)
merged no file changes.

## 1.5 Should and Could stories: status

Release 2 (Should) and Release 3 (Could) were a prioritised backlog, not a commitment (SRS Appendix B).
The feature freeze on 24 November ended development. Their status:

| Story | Priority | Status | Evidence |
|---|---|---|---|
| AUTH-04 Family members (dependents) | Should | **Partial** | Guardian–dependent model (#3, #4); a guardian can book for a dependent (#17, test `BKG-03 + AUTH-04` in `booking/test_patient_booking.py`). No patient page to add a dependent yet. |
| QUE-13 Better estimate from history | Should | **Partial** | The estimate uses the doctor's last 20 completed consultations, or the slot length when there are fewer than 5 (`queueing/estimate.py`, #19). |
| VIS-02 Doctor views patient history | Should | **Partial** | The visit notes page lists earlier visits the doctor may read under PRIV-05 (#26). Logging of refused attempts is not built. |
| VIS-07 Correct a note | Should | **Partial** | The author can change their own notes for 24 hours (BR-15, #26). Visible amendments after 24 hours are not built. |
| AUTH-03, AUTH-07, AUTH-08, AUTH-09 | Should | Not built | — |
| SCH-04, SCH-05 | Should | Not built | Grace period and cut-off are constants in code (`queueing/services.py`, `queueing/checkin.py`). |
| SCH-06, BKG-08, BKG-11, QUE-02, QUE-15, VIS-06, NOT-05, ADM-04 | Could | Not built | — |
| QUE-11 "Now serving" waiting-room display | Should | **Built** | PR [#36](https://github.com/Arafat77-alt/ClinicQ/pull/36) (munim456, 25 Nov 2026), `queueing/display.py`, `queueing/test_public_display.py`; public page `/queue/display/`. |
| BKG-06, BKG-07, BKG-10, QUE-05, QUE-12, QUE-14, VIS-03, VIS-04, VIS-05, NOT-02, NOT-04, ADM-01, ADM-02, ADM-03, SYS-01, SYS-03, SYS-05 | Should | Not built | — |

## 1.6 Business rules to tests

Every Release 1 business rule has unit tests (MAIN-02). Test files were found by searching the test code for
each rule number.

| Rule | Summary | Test files |
|---|---|---|
| BR-01 | A slot holds at most one active appointment | `booking/tests.py`, `booking/test_availability.py`, `booking/test_patient_booking.py` |
| BR-03 | Booking window and notice (patients 30 min, reception until slot end) | `booking/test_availability.py`, `booking/test_patient_booking.py`, `booking/test_reception.py` |
| BR-04 | Cancel up to 2 hours before | `booking/test_patient_booking.py` |
| BR-05 | Check-in window, grace and late arrival | `queueing/tests.py`, `queueing/test_checkin.py` |
| BR-06 | No-show limit (slot + 60 min) | `queueing/test_checkin.py` (check-in refused; automatic no-show, QUE-14, not built) |
| BR-08 | Queue order | `queueing/tests.py`, `queueing/test_walkin.py`, `queueing/test_checkin.py`, `queueing/test_queue_actions.py`, `queueing/test_doctor_queue.py`, `queueing/test_call_next.py` |
| BR-09 | Emergency priority with reason | `queueing/tests.py`, `queueing/test_queue_actions.py` |
| BR-10 | Skip rule (2 skips, then reception) | `queueing/tests.py`, `queueing/test_completion.py`, `queueing/test_queue_actions.py`, `queueing/test_call_next.py` |
| BR-11 | One patient in consultation per doctor | `queueing/tests.py`, `queueing/test_call_next.py` |
| BR-12 | Estimated waiting time range | `queueing/test_estimate.py` |
| BR-13 | Doctor leave | `scheduling/test_leave.py` |
| BR-14 | Token numbers per doctor per day | `queueing/tests.py`, `queueing/test_walkin.py`, `queueing/test_checkin.py`, `scheduling/tests.py` |
| BR-15 | Clinical notes: author only, 24 hours | `consultation/test_visit_notes.py` |
| BR-02, BR-07, BR-16 | Release 2 and 3 rules | Not built (BKG-07, ADM-04) |

## 1.7 Non-functional requirements: evidence

| Requirement | How it is met | Where |
|---|---|---|
| SEC-01 Role check on the server for every request | `role_required(...)` and `patient_required` decorators; other roles get a plain 403 page | `accounts/permissions.py`; tested in every app's page tests |
| SEC-04 OTP: 5 minutes, 3 attempts | OTP rules service | `accounts/services/otp.py`, `accounts/test_otp.py` (#11) |
| SEC-05 Session timeout (patients 30 min, staff 15 min) | Inactivity middleware | `accounts/middleware.py` (#16) |
| REL-02 No double booking, even at the same moment | Database partial unique constraint `uniq_active_slot_per_doctor` | `booking/models.py` (#6), `booking/tests.py` |
| PRIV-05 Only the right doctors read clinical notes | `can_read_visit_record`; VisitRecord is not in the admin site | `consultation/services.py`, `consultation/test_visit_notes.py` (#26) |
| PERF-03 Queue screens update within 5 seconds | The browser asks for fresh data every 3 seconds | `queueing/templates/queueing/doctor/live_queue.html`, `queueing/templates/queueing/reception/live_status.html` (#27, #29) |
| COMP-02 360px width, 44 × 44 px touch targets | Shared layout rules | `templates/base.html` (#18, #21, `964db4d`), `accounts/test_phone_layout.py` |
| MAIN-02 Unit tests for every business rule | See 1.6; coverage figure in [Section 11](11-Unit-Testing) | `*/test*.py` |
| MAIN-03 Coding standard and documentation | Ruff in CI, docstrings naming story and rule, Sphinx | `pyproject.toml`, `.github/workflows/ci.yml` (#22), `docs/` (#33) |
| MAIN-04 Every change through a reviewed pull request | GitHub pull requests; exceptions listed in the notes under 1.3 | [Section 10](10-Git-Evidence) |

## 1.8 Actual delivery against the release plan

The SRS planned six one-week sprints for Release 1 (Appendix B). Actual merge dates of the story pull requests:

| Planned sprint | Stories | Actual merge dates (UTC) |
|---|---|---|
| Sprint 0 | Skeleton, models | #1 on 8 Nov; models #2 to #6 on 11–18 Nov |
| Sprint 1 | AUTH-01, AUTH-02, AUTH-05, AUTH-06, SCH-01 | 14 Nov (#7), 15 Nov (#9), 19 Nov (#16), 21 Nov (#20) |
| Sprint 2 | SCH-02, SCH-03, BKG-01, BKG-02, SYS-02 | 15 Nov (#10), 17 Nov (#12), 18 Nov (#14), 21 Nov (#21) |
| Sprint 3 | BKG-03, BKG-04, BKG-05, BKG-09 | 17 Nov (#13), 19 Nov (#17) |
| Sprint 4 | QUE-01, QUE-03, QUE-06, QUE-07 | 22 Nov (#24, #28), 23 Nov (#29, #30) |
| Sprint 5 | QUE-04, QUE-08, QUE-09, VIS-01 | 21 Nov (#19), 22 Nov (#25, #26, #27) |
| Sprint 6 | NOT-01, NOT-03, QUE-10, SYS-04 | 22 Nov (#23, #25), 23 Nov (#31, #32) |

Feature freeze: 24 November 2026. Documentation (Sphinx, #33) merged the same day. After the freeze: bug fixes #35, #40, #41
(and #37, #38, see 1.4) and one Should story, QUE-11 (#36).

## 1.9 Appendix C (v1.2): elicitation and validation log

**C.1 How these requirements were developed.** Unchanged from v1.1.

**C.2 Validation.** Version 1.1 listed validation activities the team planned to do. Following the rule in
C.2 ("do not invent entries; record only what actually happened"), v1.2 records only activities that took
place. Planned activities that did not happen are listed as **not carried out**, not deleted, so the gap is visible.

| Activity | With whom | Date | What we learned / changed |
|---|---|---|---|
| Consistency review of v1.0 (stories, rules, NFRs, risks, release plan) | Team | Before 28 Oct 2026 | Five dependency problems fixed (SRS A.5): QUE-10, NOT-03 and SYS-04 raised to Must; QUE-07 and NOT-03 criteria rewritten. |
| Submission of SRS v1.1 | Course instructor | 28 Oct 2026 | The instructor approved SRS v1.1; no changes were requested. |
| Peer acceptance testing of all Must stories against the Given / When / Then criteria | Team (each member tests another's work) | 24–25 Nov 2026 | See [Acceptance Test Log](Acceptance-Test-Log). Fahim's tests of Ishmam's features (AT-C01 to AT-C10) passed for doctor profiles, duplicate-code message, deactivate-instead-of-delete and the live waiting-time range, and found two problems: the doctor's queue page had no Complete or Skip button (QUE-08), so a consultation could not be finished and Call next stayed blocked; and the patient's appointment list has no link to the live status page. Both were reported to the team; Complete was added in PR #40. No requirement wording changed. |
| Interview with a receptionist | — | — | Not carried out within the course timeline. |
| Interview with a doctor | — | — | Not carried out within the course timeline. |
| Interviews with patients (at least 5) | — | — | Not carried out within the course timeline. |
| Review with a clinic manager | — | — | Not carried out within the course timeline. |
| Paper-wireframe walk-through with 3 stakeholders | — | — | Not carried out within the course timeline. |

> **Fahim:** if any of the "Not carried out" activities did actually happen (even informally, for example asking
> a family member who works at a clinic), replace the row with the real person's role, the date and what changed.
> Never fill in a row that did not happen.

## 1.10 Check against the faculty SRS guideline

Each item was checked against the SRS document (v1.1 sections, plus the v1.2 changes on this page).

| Item | SRS location | Present |
|---|---|---|
| Purpose, intended audience, intended use, product scope | §1.1–1.4 | ✔ |
| Risks with likelihood × impact rating | §1.5 | ✔ |
| Definitions and acronyms (with the v1.2 additions) | §1.6 + Change 2 | ✔ |
| References and document conventions | §1.7–1.8 | ✔ |
| User classes, user needs, operating environment, constraints, assumptions | §2.1–2.5 | ✔ |
| Functional requirements as user stories with Given / When / Then confirmations, MoSCoW priority and points | §3.1 (62 stories) | ✔ |
| Measurable non-functional requirements (ISO/IEC 25010) with a verification method | §3.2 | ✔ |
| Numbered business rules linked to stories | §3.3 (BR-01 to BR-16) | ✔ |
| External interfaces | §3.4 | ✔ |
| Data requirements | §3.5 | ✔ |
| Traceability: stories ↔ roles, rules, risks, SDS, and (v1.2) implementation | Appendix A, A.6 | ✔ |
| Release plan and actual delivery | Appendix B, B.1 | ✔ |
| Elicitation and validation log with real entries only | Appendix C (v1.2) | ✔ |
| Definition of Ready and Definition of Done | Appendix D | ✔ |
| Version number, revision history, page headers | Cover, 1.1, Change 6 | ✔ |

---
[← Back to Home](Home) · Next: [2. Software Design Specification](02-Software-Design-Specification)

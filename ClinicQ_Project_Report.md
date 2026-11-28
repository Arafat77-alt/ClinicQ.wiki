
**[ClinicQ Home](Home)**

**Report sections**
1. [SRS](01-Software-Requirements-Specification)
2. [SDS](02-Software-Design-Specification)
3. [Trello and Discord](03-Trello-and-Discord-Evidence)
4. [Architectural Pattern](04-Architectural-Pattern)
5. [Coding Standards](05-Coding-Standards)
6. [Documentation Tool](06-Source-Code-Documentation-Tool)
7. [UI Design](07-UI-Design)
8. [Nielsen's Heuristics](08-Nielsen-Heuristics-Evaluation)
9. [Code Review Tools](09-Code-Review-Tools-and-Findings)
10. [Git Evidence](10-Git-Evidence)
11. [Unit Testing](11-Unit-Testing)
12. [Individual Contributions](12-Individual-Contributions)

**Testing**
- [Acceptance Test Log](Acceptance-Test-Log)



<div style='page-break-after: always;'></div>


# 1. Software Requirements Specification (SRS)

**Owner:** Fahim (C)  
**Status:** In review  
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
| QUE-07 | Doctor calls the next patient | 5 | [#30](https://github.com/Arafat77-alt/ClinicQ/pull/30) | `feature/QUE-07-call-next` | munim456 | 23 Nov 2026 | `queueing/test_call_next.py` | AT-D05, AT-D06 |
| QUE-08 | Doctor completes or skips | 5 | [#27](https://github.com/Arafat77-alt/ClinicQ/pull/27) | `feature/QUE-08-completion` | Ishmam2222 | 22 Nov 2026 | `queueing/test_completion.py` | AT-C06 to AT-C08 |
| QUE-09 | Flag an emergency with a reason | 3 | [#25](https://github.com/Arafat77-alt/ClinicQ/pull/25) | `feature/QUE-09-10-emergency-and-remove` | RahmanFahim | 22 Nov 2026 | `queueing/test_queue_actions.py` | AT-A07, AT-A08 |
| QUE-10 | Move or remove a patient with a reason | 3 | [#25](https://github.com/Arafat77-alt/ClinicQ/pull/25) | `feature/QUE-09-10-emergency-and-remove` | RahmanFahim | 22 Nov 2026 | `queueing/test_queue_actions.py` | AT-A09, AT-A10 |
| VIS-01 | Doctor records visit notes | 5 | [#26](https://github.com/Arafat77-alt/ClinicQ/pull/26) | `feature/VIS-01-visit-notes` | RahmanFahim | 22 Nov 2026 | `consultation/test_visit_notes.py` | AT-A11, AT-A12 |
| NOT-01 | Confirmation when booked, cancelled or rescheduled | 3 | [#31](https://github.com/Arafat77-alt/ClinicQ/pull/31) | `feature/NOT-01-booking-confirmation` | munim456 | 23 Nov 2026 | `notifications/test_booking_confirmation.py` | AT-D07 |
| NOT-03 | Notice when the doctor goes on leave | 3 | [#32](https://github.com/Arafat77-alt/ClinicQ/pull/32) | `feature/NOT-03-leave-notice` | munim456 | 23 Nov 2026 | `notifications/test_leave_notice.py` | AT-D08 |
| SYS-02 | Whole system usable on a phone | 3 | [#21](https://github.com/Arafat77-alt/ClinicQ/pull/21) (with [#18](https://github.com/Arafat77-alt/ClinicQ/pull/18)) | `feature/SYS-02-phone-layout` | Ishmam2222 | 21 Nov 2026 | `accounts/test_phone_layout.py` | AT-C04, AT-C05 |
| SYS-04 | Print today's schedule per doctor | 2 | [#23](https://github.com/Arafat77-alt/ClinicQ/pull/23) | `feature/SYS-04-print-schedule` | RahmanFahim | 22 Nov 2026 | `reports/tests.py` | AT-A01 to AT-A03 |

**Coverage of Release 1:** 26 of 26 Must stories (109 points) have a merged pull request with automated
tests. The *Acceptance test* column points to the rows of the [Acceptance Test Log](Acceptance-Test-Log),
which records whether each confirmation criterion was demonstrated (Definition of Done, Appendix D).

**Notes for reviewers**
- Some files were committed straight to `main` instead of through a pull request. They are recorded here so
  the trace is complete: `dd7a094` (SCH-01 page templates), `dfd3bc6` (QUE-04 live status page template),
  `bece462` (URL wiring) and `e2f807d` (CI workflow and pull request template), all on 22 Nov 2026;
  `beca6f4`, `563fdff`, `8fe5c05`, `edcdcc1` (CI fixes) and `964db4d` (mobile layout rules), all on 24 Nov 2026.
- QUE-08: the business rules and tests are in PR #27. Whether the doctor can trigger **Complete** and **Skip**
  from a page is checked by AT-C06 to AT-C08. *If a bug is logged there, link it here.*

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
| BKG-06, BKG-07, BKG-10, QUE-05, QUE-11, QUE-12, QUE-14, VIS-03, VIS-04, VIS-05, NOT-02, NOT-04, ADM-01, ADM-02, ADM-03, SYS-01, SYS-03, SYS-05 | Should | Not built | — |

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

Feature freeze: 24 November 2026. Documentation (Sphinx, #33) merged the same day.

## 1.9 Appendix C (v1.2): elicitation and validation log

**C.1 How these requirements were developed.** Unchanged from v1.1.

**C.2 Validation.** Version 1.1 listed validation activities the team planned to do. Following the rule in
C.2 ("do not invent entries; record only what actually happened"), v1.2 records only activities that took
place. Planned activities that did not happen are listed as **not carried out**, not deleted, so the gap is visible.

| Activity | With whom | Date | What we learned / changed |
|---|---|---|---|
| Consistency review of v1.0 (stories, rules, NFRs, risks, release plan) | Team | Before 28 Oct 2026 | Five dependency problems fixed (SRS A.5): QUE-10, NOT-03 and SYS-04 raised to Must; QUE-07 and NOT-03 criteria rewritten. |
| Submission of SRS v1.1 | Course instructor | 28 Oct 2026 | ✏️ *Fahim: write the feedback received, or "No written feedback received".* |
| Peer acceptance testing of all Must stories against the Given / When / Then criteria | Team (each member tests another's work) | 24–25 Nov 2026 | See [Acceptance Test Log](Acceptance-Test-Log). ✏️ *Fahim: summarise the failures found and the requirement changes they caused, if any.* |
| Interview with a receptionist | — | — | Not carried out within the course timeline. |
| Interview with a doctor | — | — | Not carried out within the course timeline. |
| Interviews with patients (at least 5) | — | — | Not carried out within the course timeline. |
| Review with a clinic manager | — | — | Not carried out within the course timeline. |
| Paper-wireframe walk-through with 3 stakeholders | — | — | Not carried out within the course timeline. |

> **Fahim:** if any of the "Not carried out" activities did actually happen (even informally, for example asking
> a family member who works at a clinic), replace the row with the real person's role, the date and what changed.
> Never fill in a row that did not happen.

## 1.10 Check against the faculty SRS guideline

✏️ *Fahim: open the faculty's "How to Write an SRS" guideline and tick each item only after checking it in the
v1.2 document. Add any item from the guideline that is missing from this list.*

| Item | SRS location | Checked |
|---|---|---|
| Purpose, audience, intended use, scope | §1.1–1.4 | ☐ |
| Definitions and acronyms (with the v1.2 additions) | §1.6 | ☐ |
| References | §1.7 | ☐ |
| User classes, needs, environment, constraints, assumptions | §2.1–2.5 | ☐ |
| Functional requirements as user stories with testable confirmations, priority and size | §3.1 | ☐ |
| Measurable non-functional requirements with a verification method | §3.2 | ☐ |
| Business rules, numbered and linked to stories | §3.3 | ☐ |
| External interfaces | §3.4 | ☐ |
| Data requirements | §3.5 | ☐ |
| Traceability (stories ↔ rules ↔ risks ↔ implementation) | Appendix A, A.6 | ☐ |
| Release plan and actual delivery | Appendix B, B.1 | ☐ |
| Elicitation and validation log with real entries only | Appendix C | ☐ |
| Definition of Ready and Done | Appendix D | ☐ |
| Revision history and version on every page header | Cover, headers, 1.1 | ☐ |

---
[← Back to Home](Home) · Next: [2. Software Design Specification](02-Software-Design-Specification)



<div style='page-break-after: always;'></div>


# 2. Software Design Specification (SDS)

**Owner:** Fahim (C)  
**Status:** In review  
**Document:** ClinicQ Software Design Specification, **version 1.1**  
**Base document:** [`docs/SDS/ClinicQ-SDS.pdf`](https://github.com/Arafat77-alt/ClinicQ/blob/main/docs/SDS/ClinicQ-SDS.pdf) (v1.0, 28 October 2026)

Version 1.1 expands the v1.0 SDS in four ways:
1. Detailed narratives for all 25 use cases.
2. Four state diagrams that match the code: Appointment, Queue Entry, Doctor Leave, and Consultation / Visit Record.
3. The **Architecture** subsection promised in SRS Appendix A.4.
4. The physical data design.

Each use case states whether it is implemented in Release 1 and by which pull request.

The diagrams written in Mermaid below render directly on GitHub. PNG copies for the PDF report are in
[`images/diagrams/`](images/diagrams) (appointment-implemented, queue-entry-implemented, doctor-leave,
visit-record, architecture-layers, deployment, er-diagram).

Contents
- [2.1 Use case diagram and actors](#21-use-case-diagram-and-actors)
- [2.2 Use case list and implementation status](#22-use-case-list-and-implementation-status)
- [2.3 Detailed use case narratives](#23-detailed-use-case-narratives)
- [2.4 State diagrams](#24-state-diagrams)
- [2.5 Data flow diagram (Level 0)](#25-data-flow-diagram-level-0)
- [2.6 Architecture](#26-architecture)
- [2.7 Data design](#27-data-design)
- [2.8 Revision history](#28-revision-history)

---

## 2.1 Use case diagram and actors

![Figure 2.1: ClinicQ use case diagram](images/use-case-diagram.png)

*Figure 2.1: Use case diagram. Four human actors and two external systems around the ClinicQ system boundary.*

| Actor | Type | Responsibilities | Login in Release 1 |
|---|---|---|---|
| Patient | Primary, human | Registers, searches doctors, books and cancels appointments, follows the live queue | Mobile number + OTP (`/patient/login/`) |
| Receptionist | Primary, human | Books by phone, checks in patients, registers walk-ins, manages the queue, prints the schedule | Email + password (`/login/`) |
| Doctor | Primary, human | Sets availability and leave, calls patients, completes or skips, writes visit notes | Email + password |
| Clinic Administrator | Primary, human | Manages staff accounts and doctor profiles | Email + password; also Django admin site |
| Notification Service | External system | Delivers SMS / email; in Release 1 messages are printed to the console and kept as in-app `Notification` records | — |
| Waiting-Room Display | External system | Shows "now serving" tokens without names (designed; QUE-11 not built) | — |

## 2.2 Use case list and implementation status

| UC | Name | Primary actor | SRS stories | Status | PR |
|---|---|---|---|---|---|
| UC-01 | Register Account | Patient | AUTH-01, SEC-04 | Implemented | #16, #11 |
| UC-02 | Manage Profile and Data | Patient | AUTH-03, AUTH-04, SYS-05 | Partial (dependents only) | #3, #4, #17 |
| UC-03 | Change Mobile Number | Patient | AUTH-08 | Designed, not built | — |
| UC-04 | Search Doctors | Patient | BKG-01, BKG-02 | Implemented | #12 |
| UC-05 | Book Appointment | Patient | BKG-03, NOT-01 | Implemented | #17, #31 |
| UC-06 | Manage My Appointments | Patient | BKG-04, BKG-05, BKG-06 | Implemented (no reschedule) | #17 |
| UC-07 | Check In and View Live Queue | Patient | QUE-02, QUE-04 | Live view implemented; self check-in not built | #19, #27 |
| UC-08 | View Visit History | Patient | VIS-05 | Designed, not built | — |
| UC-09 | Book Appointment by Call | Receptionist | BKG-09 | Implemented | #13 |
| UC-10 | Check In or Register Walk-in Patient | Receptionist | QUE-01, QUE-03 | Implemented | #28, #24 |
| UC-11 | Manage Queue | Receptionist | QUE-09, QUE-10 | Implemented | #25 |
| UC-12 | Record Vitals | Receptionist | VIS-06 | Designed, not built | — |
| UC-13 | Update Patient Mobile Number | Receptionist | AUTH-09 | Designed, not built | — |
| UC-14 | Print Daily Schedule | Receptionist | SYS-04 | Implemented | #23 |
| UC-15 | Set Availability and Leave | Doctor | SCH-02, SCH-03, NOT-03 | Implemented | #10, #14, #32 |
| UC-16 | View Queue and Call Next Patient | Doctor | QUE-06, QUE-07 | Implemented | #29, #30 |
| UC-17 | Complete or Skip Consultation | Doctor | QUE-08 | Business rules implemented; see note in UC-17 | #27 |
| UC-18 | Record Visit Notes and Prescription | Doctor | VIS-01, VIS-03 | Notes implemented; prescription not built | #26 |
| UC-19 | View Patient History | Doctor | VIS-02 | Partial | #26 |
| UC-20 | Manage Staff Accounts | Clinic Administrator | AUTH-05, AUTH-06 | Implemented | #7, #9 |
| UC-21 | Manage Doctors and Clinic Rules | Clinic Administrator | SCH-01, SCH-04, SCH-05 | Doctors implemented; clinic rules not built | #20 |
| UC-22 | View Reports and Audit Log | Clinic Administrator | ADM-01–03, AUTH-07 | Designed, not built | — |
| UC-23 | Process Data Requests | Clinic Administrator | SYS-05 | Designed, not built | — |
| UC-24 | Send Notification | Notification Service | NOT-01, NOT-03 | Implemented (console and in-app) | #8, #31, #32 |
| UC-25 | Show Queue on Waiting-Room Display | Waiting-Room Display | QUE-11 | Designed, not built | — |

## 2.3 Detailed use case narratives

Each narrative uses the same structure: goal, actors, stories and rules, preconditions, trigger, main
success scenario, alternative and exception flows, postconditions and status. Page addresses are the real
ClinicQ URLs. Error messages are written in plain words (USAB-06).

### 2.3.1 Patient use cases

#### UC-01: Register Account
- **Goal:** A new patient creates an account without visiting the clinic.
- **Actors:** Patient (primary); Notification Service (sends the OTP).
- **Stories / rules:** AUTH-01, SEC-04, USAB-02, A-10 (one patient per mobile number).
- **Preconditions:** The patient has a Bangladeshi mobile number that is not already registered.
- **Trigger:** The patient opens **Register** (`/patient/register/`).
- **Main success scenario:**
  1. The patient enters full name, mobile number (`01XXXXXXXXX` or `+8801XXXXXXXXX`) and date of birth.
  2. The system normalises the number to `+8801XXXXXXXXX` and checks that no online account already uses it.
  3. The system creates a one-time code and sends it (console SMS in Release 1).
  4. The patient enters the code on `/patient/register/verify/` within 5 minutes.
  5. The system creates the login account with the Patient role and logs the patient in. If reception had
     already created a Patient record for this number (phone booking or walk-in), the account is linked to
     that record instead of creating a duplicate (A-10).
- **Alternative / exception flows:**
  - 2a. The number is not a Bangladeshi mobile number: "Enter a Bangladeshi mobile number in the form +8801XXXXXXXXX."
  - 2b. An online account already exists for the number: "This mobile number is already registered." The patient is told to log in instead.
  - 4a. Wrong code: the patient may try again, up to 3 attempts (SEC-04).
  - 4b. Code older than 5 minutes: "This code has expired. Please ask for a new code."
  - 4c. Third wrong code: registration for this number is blocked for 15 minutes with a clear message.
- **Postconditions:** A `User` (role Patient) linked to a `Patient` record exists; the patient is logged in.
- **Status:** Implemented (#16, OTP rules #11).

#### UC-02: Manage Profile and Data
- **Goal:** The patient keeps personal details up to date and manages family members.
- **Actors:** Patient.
- **Stories / rules:** AUTH-03 (profile), AUTH-04 (dependents), SYS-05 (data copy / deletion), PRIV-05.
- **Preconditions:** The patient is logged in.
- **Trigger:** The patient opens their profile.
- **Main success scenario (designed):**
  1. The patient edits name, age, gender, address or emergency contact and saves.
  2. The system validates the fields, saves them and writes an audit entry (SEC-06).
  3. The patient adds a dependent (name, date of birth); the dependent shares the guardian's mobile number.
- **Alternative flows:** 3a. A dependent cannot be their own guardian, and only a patient without a guardian can be a guardian (database constraints, #3/#4).
- **Postconditions:** Profile updated; dependents can be chosen when booking.
- **Status:** **Partial.** Guardian–dependent data model and booking for a dependent are implemented (#3, #4, #17). Profile editing, adding dependents from a patient page, and data requests (SYS-05) are not built; dependents are added by staff in the admin site.

#### UC-03: Change Mobile Number
- **Goal:** The patient moves their account to a new mobile number.
- **Actors:** Patient; Notification Service.
- **Stories / rules:** AUTH-08, SEC-04, SEC-06, A-10.
- **Preconditions:** Logged in; the new number is not used by another patient.
- **Main success scenario (designed):** 1. The patient enters the new number. 2. The system sends an OTP to the new number. 3. The patient enters it within 5 minutes. 4. The number is changed and the change is logged; future logins use the new number.
- **Exceptions:** Number already in use → plain message; wrong OTP 3 times → blocked for 15 minutes.
- **Status:** Designed, not built (Should, Release 2).

#### UC-04: Search Doctors
- **Goal:** Find a suitable doctor and see when they are free.
- **Actors:** Patient (also any visitor; no login needed because no personal data is shown).
- **Stories / rules:** BKG-01, BKG-02, BR-03, BR-13.
- **Preconditions:** At least one active doctor with a weekly schedule.
- **Trigger:** **Find a doctor** (`/booking/doctors/`).
- **Main success scenario:**
  1. The visitor types a name or specialty.
  2. The system lists matching **active** doctors with specialty and room.
  3. The visitor opens a doctor (`/booking/doctors/<id>/`).
  4. The system generates the doctor's slots from the weekly sessions and breaks (SCH-02) and shows the free ones for the coming days, in Dhaka time.
- **Alternative flows:**
  - 2a. No match: the system lists the available specialties instead.
  - 4a. Slots that are taken, inside a leave (BR-13), in the past, or within 30 minutes are not offered to patients (BR-03).
- **Postconditions:** None (read-only).
- **Status:** Implemented (#12).

#### UC-05: Book Appointment
- **Goal:** Get a confirmed time and a reference number.
- **Actors:** Patient; Notification Service.
- **Stories / rules:** BKG-03, NOT-01, BR-01, BR-03, REL-02, AUTH-04.
- **Preconditions:** The patient is logged in; the slot is free.
- **Trigger:** The patient clicks a free time on the doctor's page.
- **Main success scenario:**
  1. The system shows the confirmation page (`/booking/doctors/<id>/book/`) with the chosen time.
  2. The patient chooses who the visit is for (self or a dependent) and may add a reason.
  3. The patient confirms.
  4. The system re-checks that the slot is still free and saves an Appointment (type Online, status Booked) with a unique reference number.
  5. The system creates a confirmation message with doctor, date, time and reference (NOT-01).
  6. The confirmation page shows the reference number.
- **Exception flows:**
  - 4a. Two patients confirm the same slot at the same moment: the database constraint `uniq_active_slot_per_doctor` accepts only one; the other patient sees that the slot was just taken and chooses another (REL-02).
  - 4b. The slot became unavailable (past, on leave): plain message, choose another time.
- **Postconditions:** Appointment in state **Booked**; slot no longer offered; notification recorded.
- **Status:** Implemented (#17, #31; constraint #6).

#### UC-06: Manage My Appointments
- **Goal:** See upcoming and past appointments and cancel when plans change.
- **Actors:** Patient; Notification Service.
- **Stories / rules:** BKG-04, BKG-05, BKG-06, BR-04, NOT-01.
- **Preconditions:** Logged in.
- **Trigger:** **My appointments** (`/booking/appointments/mine/`).
- **Main success scenario:**
  1. The system lists upcoming and past appointments of the patient and their dependents.
  2. The patient clicks **Cancel** on an upcoming appointment and confirms.
  3. The system checks that the slot is more than 2 hours away (BR-04), sets the status to **Cancelled** and frees the slot.
  4. A cancellation message is recorded (NOT-01).
- **Exception flows:** 3a. Less than 2 hours away: the cancellation is refused and the patient is told to call reception.
- **Postconditions:** Appointment Cancelled; slot free again.
- **Status:** Implemented (#17). Reschedule in one step (BKG-06) is not built: the patient cancels and books again.

#### UC-07: Check In and View Live Queue
- **Goal:** Know one's token, position and approximate wait, so one can decide whether to wait or step out.
- **Actors:** Patient.
- **Stories / rules:** QUE-02 (self check-in), QUE-04, BR-12, PERF-03.
- **Preconditions:** The patient has been checked in by reception (UC-10).
- **Trigger:** The patient opens the live status page for their appointment (`/queue/live/<appointment id>/`).
- **Main success scenario:**
  1. The system confirms the appointment belongs to the patient or a dependent.
  2. The page shows the token (for example `D1-004`), the number of patients ahead and an estimate as a range, such as "about 20–30 min" (BR-12).
  3. Every 3 seconds the page asks the server for fresh data, so changes appear within 5 seconds (PERF-03).
- **Alternative flows:** 1a. Someone else's appointment: access refused (403).
- **Postconditions:** None (read-only).
- **Status:** Live view implemented (#19 estimate, #27 page). Self check-in by QR (QUE-02, Could) is not built; check-in is done by reception.

#### UC-08: View Visit History
- **Goal:** The patient reads summaries of earlier visits.
- **Actors:** Patient.
- **Stories / rules:** VIS-05, PRIV-05.
- **Main success scenario (designed):** The patient opens **My visits**; the system shows completed visits with date, doctor and the advice part of the notes. Clinical findings are shown only as the doctor chooses to share them.
- **Status:** Designed, not built (Should). Visit records exist (UC-18) but have no patient page.

### 2.3.2 Receptionist use cases

#### UC-09: Book Appointment by Call
- **Goal:** Book for a caller in under a minute.
- **Actors:** Receptionist; Notification Service.
- **Stories / rules:** BKG-09, BR-01, BR-03, USAB-03.
- **Preconditions:** Receptionist logged in.
- **Trigger:** **Book an appointment by phone** (`/booking/reception/book/`).
- **Main success scenario:**
  1. The receptionist searches by mobile number or name.
  2. The system lists matching patients (guardian first, then dependents sharing the number).
  3. The receptionist chooses the patient, or registers a new one with name, number and age.
  4. The receptionist chooses a doctor, then a free time. Reception may book until the slot ends (BR-03).
  5. The system saves an Appointment (type Reception, status Booked) and shows the reference number to read to the caller.
- **Exception flows:** 3a. Number already used by another patient → plain message. 5a. Someone booked the slot a moment earlier → "Someone else has just booked this time. Choose another time."
- **Postconditions:** Appointment Booked.
- **Status:** Implemented (#13).

#### UC-10: Check In or Register Walk-in Patient
- **Goal:** Put an arriving patient into the right place in the doctor's queue.
- **Actors:** Receptionist.
- **Stories / rules:** QUE-01, QUE-03, BR-05, BR-06, BR-08, BR-14.
- **Preconditions:** Receptionist logged in.
- **Trigger:** **Check in** (`/queue/reception/check-in/`) or **Register a walk-in** (`/queue/reception/walk-in/`).
- **Main success scenario (appointment):**
  1. The receptionist finds today's appointment by reference, name or number.
  2. The system checks the window: check-in opens 60 minutes before the slot (BR-05).
  3. The system creates a queue entry with the next token for that doctor today (BR-14), sets the effective time to the slot start (on time) and sets the appointment to **Checked-In**.
  4. The token is shown, for example `D2-014`.
- **Main success scenario (walk-in):**
  1. The receptionist types name, phone and age, chooses a doctor, and optionally a reason (one screen).
  2. The system reuses the patient if the number is known, otherwise creates one.
  3. The system creates an Appointment (type Walk-in, no slot, status Checked-In) and a queue entry with the next token; the effective time is the arrival time (BR-08).
  4. The token and the number of patients ahead are shown (second and last screen).
- **Alternative / exception flows:**
  - A2a. Arrival after slot + 15 minutes but before slot + 60: checked in as a **late arrival**, queued from the check-in time, not a no-show; the receptionist is told why.
  - A2b. After slot + 60 minutes (no-show limit, BR-06): check-in refused; the receptionist is offered to register a walk-in.
  - W2a. The same patient is already in this doctor's queue today: refused with the existing token (prevents a double click giving two tokens).
  - W2b. Doctor inactive: "This doctor is not taking patients at the moment."
  - Two receptionists give a token at the same moment: the database refuses the duplicate token and the next number is used.
- **Postconditions:** QueueEntry in **Waiting**; appointment Checked-In.
- **Status:** Implemented (QUE-01 #28, QUE-03 #24).

#### UC-11: Manage Queue
- **Goal:** Handle exceptions fairly: emergencies, patients who left, patients skipped twice.
- **Actors:** Receptionist (primary); Doctor (may flag emergencies in their own queue).
- **Stories / rules:** QUE-09, QUE-10, BR-08, BR-09, BR-10, SAFE-02.
- **Preconditions:** Logged in; patients in today's queues.
- **Trigger:** **Today's queues** (`/queue/reception/today/`).
- **Main success scenario (emergency):**
  1. The receptionist clicks **Emergency** next to a waiting patient and writes a reason.
  2. The system locks the entry, checks it is still Waiting, and stores the flag, reason, who and when.
  3. The patient moves to the front; several emergencies are ordered by flag time (BR-09). The doctor's view shows a red alert.
- **Main success scenario (remove):**
  1. The receptionist clicks **Remove** and gives a reason (default "Left the clinic").
  2. The entry becomes **Removed**; the appointment becomes **Cancelled**; the patients behind move up.
- **Main success scenario (reception to decide):**
  1. A patient skipped twice appears under "Reception to decide".
  2. The receptionist chooses **Return to the queue** (patient waits again behind current waiters; skip count stays 2) or **Remove** with a reason.
- **Exception flows:** Empty reason → "A reason is required." Patient no longer waiting (for example just called) → plain message, no change. A doctor trying to act on another doctor's queue → 403.
- **Postconditions:** Queue order updated; who, when and why recorded on the entry.
- **Status:** Implemented (#25).

#### UC-12: Record Vitals
- **Goal:** Record blood pressure, weight and temperature before the consultation.
- **Actors:** Receptionist.
- **Stories / rules:** VIS-06, PRIV-05.
- **Main success scenario (designed):** For a checked-in patient, the receptionist enters the measurements; the system validates the ranges and attaches them to the visit; the doctor sees them in the visit notes.
- **Status:** Designed, not built (Could).

#### UC-13: Update Patient Mobile Number
- **Goal:** Correct a patient's number after checking identity.
- **Actors:** Receptionist.
- **Stories / rules:** AUTH-09, A-12, SEC-06.
- **Main success scenario (designed):** The receptionist finds the patient, confirms the identity check, enters the new number; the system validates uniqueness, saves it and writes an audit entry.
- **Status:** Designed, not built (Should).

#### UC-14: Print Daily Schedule
- **Goal:** Keep the clinic running on paper if the system or internet fails (risk R-09).
- **Actors:** Receptionist.
- **Stories / rules:** SYS-04, R-09.
- **Preconditions:** Receptionist logged in.
- **Trigger:** **Print today's schedule** (`/reports/schedule/print/`).
- **Main success scenario:**
  1. The system collects today's appointments of every active doctor (and of inactive doctors who still have appointments today), in every status, grouped by doctor. Walk-ins are listed after timed appointments.
  2. The page shows one section per doctor: time, patient, phone, status, reference.
  3. The receptionist clicks **Print**; print rules hide the navigation and start each doctor on a new A4 sheet.
- **Alternative flows:** 1a. A doctor with no appointments gets a sheet saying "No appointments for this doctor today."
- **Postconditions:** None (read-only).
- **Status:** Implemented (#23).

### 2.3.3 Doctor use cases

#### UC-15: Set Availability and Leave
- **Goal:** Offer the right slots and protect patients when the doctor is away.
- **Actors:** Doctor; Notification Service.
- **Stories / rules:** SCH-02, SCH-03, NOT-03, BR-01, BR-13.
- **Preconditions:** Doctor logged in with a doctor profile.
- **Trigger:** **My weekly availability** (`/schedule/availability/`) or **My leave** (`/schedule/leave/`).
- **Main success scenario (availability):**
  1. The doctor adds a session: weekday, start, end and slot length (for example Monday 17:00–21:00, 15 min → 16 slots).
  2. The doctor may add breaks inside the session.
  3. The system validates and saves; slots are generated from the rules (none are stored).
- **Main success scenario (leave):**
  1. The doctor enters whole days, or part of one day.
  2. The system saves the leave; no slots are offered in that period.
  3. Booked appointments inside the period become **Needs Rescheduling** and each patient is notified (NOT-03).
- **Exception flows:** End before start, sessions that overlap, a session shorter than one slot, or a break outside its session → plain messages.
- **Postconditions:** Updated schedule; affected appointments flagged; notifications recorded.
- **Alternative flow (delete leave):** Deleting a leave reopens the times; appointments already moved stay Needs Rescheduling and reception helps rebook them.
- **Status:** Implemented (#10, #14, #32).

#### UC-16: View Queue and Call Next Patient
- **Goal:** Know who is next and move the queue with one click.
- **Actors:** Doctor.
- **Stories / rules:** QUE-06, QUE-07, BR-08, BR-11, PERF-03.
- **Preconditions:** Doctor logged in; patients checked in.
- **Trigger:** The doctor opens the live queue (`/queue/doctor/live/`).
- **Main success scenario:**
  1. The system shows today's waiting patients in BR-08 order (emergencies first) with name, age, reason and waiting time; the list refreshes every 3 seconds.
  2. The doctor clicks **Call next**.
  3. The system locks the queue, checks nobody is already active (BR-11), and moves the first waiting patient to **In Consultation**; the appointment becomes In Consultation.
- **Exception flows:** 3a. A patient is already in consultation: "A patient is already in consultation. Complete or skip that patient before calling the next one." 3b. Nobody waiting: "Nobody is waiting right now."
- **Postconditions:** One entry In Consultation; the patient's live page shows it within 5 seconds.
- **Status:** Implemented (#29, #30).

#### UC-17: Complete or Skip Consultation
- **Goal:** Keep the queue accurate when a consultation ends or a patient does not answer.
- **Actors:** Doctor.
- **Stories / rules:** QUE-08, BR-10, QUE-10.
- **Preconditions:** The patient is Called or In Consultation with this doctor.
- **Main success scenario (complete):** 1. The doctor clicks **Complete**. 2. The entry becomes **Completed**, the duration is recorded (`completed_at − started_at`), and the appointment becomes **Completed**. The duration feeds the average used by the estimate (BR-12).
- **Main success scenario (skip):** 1. The doctor clicks **Skip**. 2. First skip: the patient returns to **Waiting** with effective time = now (behind all current waiters). 3. Second skip: the patient moves to **Reception to decide** (UC-11). 4. A third skip is refused with a plain message.
- **Postconditions:** The doctor is free to call the next patient (BR-11).
- **Status:** Business rules and tests implemented in `queueing/completion.py` (#27). ✏️ *Fahim: after cross-test AT-C06 to AT-C08, state here whether the doctor's page offers the Complete and Skip buttons, and link the fix if a bug was logged.*

#### UC-18: Record Visit Notes and Prescription
- **Goal:** Complete the patient's record for this visit.
- **Actors:** Doctor.
- **Stories / rules:** VIS-01, VIS-03, BR-15, PRIV-05.
- **Preconditions:** The patient is **In Consultation** with this doctor.
- **Trigger:** **Write visit notes** on the queue page (`/consultation/queue-entry/<entry id>/notes/`).
- **Main success scenario:**
  1. The doctor writes complaint, findings, diagnosis and advice.
  2. The doctor saves; the system stores a VisitRecord linked to the appointment with the doctor and the time.
  3. The page confirms "Notes saved at HH:MM" and lists earlier visits this doctor may read.
- **Alternative / exception flows:**
  - 2a. All four fields empty → "The notes are empty. Write at least one of …"
  - 2b. The patient is not in consultation → new notes refused.
  - 2c. The author corrects the notes within 24 hours → saved over the same record (BR-15); after 24 hours → refused.
  - Another doctor, a receptionist or the admin opens the page → 403.
- **Postconditions:** One VisitRecord per appointment.
- **Status:** Notes implemented (#26). Prescriptions (VIS-03) not built.

#### UC-19: View Patient History
- **Goal:** Treat the patient with the context of earlier visits.
- **Actors:** Doctor.
- **Stories / rules:** VIS-02, PRIV-05, SEC-01.
- **Main success scenario:** 1. On the notes page, the doctor sees the patient's earlier visits. 2. The doctor opens one (`/consultation/records/<id>/`). 3. The system allows it only if the doctor wrote it or has the patient in their queue today.
- **Exception flows:** Otherwise → 403. (Logging the refused attempt, VIS-02 criterion 2, is not built.)
- **Status:** Partial (#26).

### 2.3.4 Administrator use cases

#### UC-20: Manage Staff Accounts
- **Goal:** Give staff their own accounts with the right role.
- **Actors:** Clinic Administrator; staff member.
- **Stories / rules:** AUTH-05, AUTH-06, SEC-01, SEC-02, SEC-04.
- **Trigger:** **Manage staff accounts** (`/staff/`).
- **Main success scenario:**
  1. The admin adds a receptionist or doctor with name, email, role and a temporary password.
  2. On first login (`/login/`), the staff member must choose a new password.
  3. Staff log in with email and password; password reset by email is available.
- **Exception flows:** 5 wrong passwords in a row lock the account for 15 minutes (AUTH-06); the admin can deactivate an account (`/staff/<id>/deactivate/`).
- **Status:** Implemented (#7, #9).

#### UC-21: Manage Doctors and Clinic Rules
- **Goal:** Keep doctor profiles correct so patients find the right doctor.
- **Actors:** Clinic Administrator.
- **Stories / rules:** SCH-01, SCH-04, SCH-05.
- **Trigger:** **Doctors** (`/schedule/doctors/`).
- **Main success scenario:**
  1. The admin adds a doctor profile: linked doctor account, code (D1, D2 …), specialty, room, default slot length.
  2. The doctor appears in the patient search.
  3. The admin edits a profile.
- **Exception flows:** Duplicate code → plain message; linked account without the doctor role → refused; delete a doctor with future appointments → the system offers **Deactivate** instead; a deactivated doctor disappears from search and booking.
- **Status:** Doctors implemented (#20, templates in `dd7a094`). Clinic rules (SCH-04) and closed days (SCH-05) not built.

#### UC-22: View Reports and Audit Log
- **Goal:** Oversee clinic activity and sensitive actions.
- **Actors:** Clinic Administrator.
- **Stories / rules:** ADM-01, ADM-02, ADM-03, AUTH-07, SEC-06.
- **Main success scenario (designed):** The admin opens the dashboard (daily appointments, no-shows, waiting times) and the audit log (who did what and when) with filters.
- **Status:** Designed, not built. (Queue actions already store who and when on the entry, which a future audit log can read.)

#### UC-23: Process Data Requests
- **Goal:** Honour a patient's request for a copy or deletion of their data.
- **Actors:** Clinic Administrator; Patient.
- **Stories / rules:** SYS-05, PRIV-02, SEC-06.
- **Main success scenario (designed):** The patient requests a copy or deletion; the admin approves; the system produces a readable file, or anonymises personal details while keeping records the clinic must keep.
- **Status:** Designed, not built.

### 2.3.5 External-system use cases

#### UC-24: Send Notification
- **Goal:** Tell the patient when something about their appointment changes.
- **Actors:** Notification Service (secondary); triggered by UC-05, UC-06, UC-15.
- **Stories / rules:** NOT-01, NOT-03, REL-04.
- **Main success scenario:**
  1. A booking, cancellation or leave event occurs.
  2. The system builds the message (doctor, date, time, reference; for leave, a link to the appointment).
  3. The system stores a `Notification` record and sends it with `send_sms` / `send_email`.
- **Exception flows:** No contact channel → kept as an in-app message.
- **Status:** Implemented (#8, #31, #32). Release 1 prints SMS and email to the server console instead of using a real gateway.

#### UC-25: Show Queue on Waiting-Room Display
- **Goal:** Patients in the waiting room see which token is being served.
- **Actors:** Waiting-Room Display.
- **Stories / rules:** QUE-11, QUE-15, PRIV-03, COMP-03.
- **Main success scenario (designed):** A public screen shows, per doctor, the current token and the next few tokens, readable from 5 metres, with **no names** (PRIV-03).
- **Status:** Designed, not built (Should).

---

## 2.4 State diagrams

The four lifecycles below are drawn from the code in Release 1. Each diagram lists where its rules live.

### 2.4.1 Appointment

![Figure 2.2: Appointment state diagram (v1.0)](images/state-appointment.png)

*Figure 2.2: Appointment state diagram from SDS v1.0. The version below is aligned with the implementation.*

```mermaid
stateDiagram-v2
    [*] --> Booked : patient books online (UC-05) / reception books by phone (UC-09)
    [*] --> CheckedIn : walk-in registered (UC-10)
    Booked --> CheckedIn : reception checks in [within window, BR-05]
    Booked --> Cancelled : patient cancels [more than 2 h before, BR-04]
    Booked --> NeedsRescheduling : doctor saves leave covering the slot (BR-13)
    Booked --> NoShow : not checked in by slot + 60 min (BR-06, QUE-14, Release 2)
    NeedsRescheduling --> Cancelled : patient or reception cancels
    CheckedIn --> InConsultation : doctor clicks Call next (QUE-07)
    CheckedIn --> Cancelled : reception removes patient from queue (QUE-10)
    InConsultation --> Completed : doctor completes (QUE-08)
    Completed --> [*]
    Cancelled --> [*]
    NoShow --> [*]
```

*Figure 2.3: Appointment lifecycle (implemented). Code: `booking/models.py` (`Appointment.Status`),
`booking/patient_booking.py`, `scheduling/leave.py`, `queueing/checkin.py`, `queueing/walkin.py`,
`queueing/call_next.py`, `queueing/completion.py`, `queueing/queue_actions.py`. Only Booked, Checked-In and
In Consultation occupy a slot (BR-01).*

### 2.4.2 Queue entry

![Figure 2.4: Queue entry state diagram (v1.0)](images/state-queue-entry.png)

*Figure 2.4: Queue entry state diagram from SDS v1.0.*

```mermaid
stateDiagram-v2
    [*] --> Waiting : check-in or walk-in / token issued (BR-14)
    Waiting --> InConsultation : Call next [nobody active, BR-11]
    Waiting --> Called : call (reserved for a two-step call)
    Called --> InConsultation : patient arrives
    Waiting --> Removed : reception removes [reason required]
    InConsultation --> Completed : Complete / duration recorded
    InConsultation --> Waiting : Skip [skip count becomes 1] / effective time = now
    Called --> Waiting : Skip [skip count becomes 1]
    InConsultation --> ReceptionToDecide : Skip [skip count becomes 2]
    Called --> ReceptionToDecide : Skip [skip count becomes 2]
    ReceptionToDecide --> Waiting : reception returns / effective time = now
    ReceptionToDecide --> Removed : reception removes [reason required]
    Completed --> [*]
    Removed --> [*]
```

*Figure 2.5: Queue entry lifecycle (implemented). The database enforces four of the rules, so no page or
script can break them: a unique token per doctor per day, at most one Called / In Consultation entry per
doctor (BR-11), skip count ≤ 2 (BR-10), and a reason for every emergency and removal. Code:
`queueing/models.py`, `queueing/services.py`, `queueing/call_next.py`, `queueing/completion.py`,
`queueing/queue_actions.py`.*

**Difference from v1.0:** in Release 1, *Call next* goes straight to In Consultation in one click; *Called*
is kept in the model for a later two-step call and the waiting-room display. The emergency flag is an
attribute of a Waiting entry (it changes the order, not the state).

### 2.4.3 Doctor leave

```mermaid
stateDiagram-v2
    [*] --> Upcoming : doctor saves leave [start in the future] / slots hidden, appointments → Needs Rescheduling, patients notified
    [*] --> InEffect : doctor saves leave [start already reached]
    Upcoming --> InEffect : start date/time reached
    InEffect --> Ended : end date/time passed
    Upcoming --> Deleted : doctor deletes leave / times open for booking again
    InEffect --> Deleted : doctor deletes leave
    Ended --> [*]
    Deleted --> [*]
```

*Figure 2.6: Doctor leave lifecycle. A leave covers whole days (no times) or part of one day (start and end
time). Its state is not stored: it follows from the dates and the current time. The side effects happen when
the leave is saved (BR-13, NOT-03). Deleting a leave does not move appointments back; reception helps those
patients rebook. Code: `scheduling/models.py` (`DoctorLeave`), `scheduling/leave.py`, `scheduling/views.py`.*

The v1.0 **Doctor Schedule** (Active / On leave) and **User Account** (Registered / Active / Locked)
diagrams remain valid and are kept as supporting figures:

![Figure 2.7: Doctor schedule state diagram (v1.0)](images/state-doctor-schedule.png)

![Figure 2.8: User account state diagram (v1.0)](images/state-user-account.png)

### 2.4.4 Consultation / visit record

```mermaid
stateDiagram-v2
    [*] --> NoNotes : patient enters In Consultation (Call next)
    NoNotes --> Editable : doctor saves notes [at least one field] / author and time stored
    Editable --> Editable : author corrects notes [less than 24 h since first save]
    Editable --> Locked : 24 hours after first save (BR-15)
    NoNotes --> [*] : consultation completed without notes
    Locked --> [*]
```

*Figure 2.9: Visit record lifecycle. New notes can only be written while the patient is In Consultation with
that doctor. Only the author may change them, within 24 hours. In every state, only the author and a doctor
who has the patient in their queue today may read them (PRIV-05); receptionists and the administrator never
can. Code: `consultation/models.py`, `consultation/services.py`.*

---

## 2.5 Data flow diagram (Level 0)

![Figure 2.10: DFD Level 0](images/dfd-level-0.png)

*Figure 2.10: Context-level data flow diagram. ClinicQ is one process; external entities exchange the flows below.*

| From → To | Data | Implemented by |
|---|---|---|
| Patient → ClinicQ | Name, mobile number, OTP; search text; booking (slot, reason, who for); cancellation | UC-01, UC-04 to UC-06 |
| ClinicQ → Patient | Doctor list and free slots; reference number; appointment list; token, position, estimate | UC-04 to UC-07 |
| Receptionist → ClinicQ | Caller details; phone booking; check-in; walk-in; emergency (reason); removal (reason); return | UC-09 to UC-11 |
| ClinicQ → Receptionist | Patient matches; tokens; today's queues; printable schedule | UC-09 to UC-11, UC-14 |
| Doctor → ClinicQ | Weekly sessions and breaks; leave; Call next; Complete / Skip; visit notes | UC-15 to UC-18 |
| ClinicQ → Doctor | Live queue with emergencies highlighted; readable earlier visits | UC-16, UC-19 |
| Administrator → ClinicQ | Staff accounts; doctor profiles; deactivation | UC-20, UC-21 |
| ClinicQ → Notification Service | Message text, recipient, channel | UC-24 |
| ClinicQ → Waiting-Room Display | Tokens only, no names (designed) | UC-25 |

---

## 2.6 Architecture

The SRS (constraint C-04, MAIN-01, Appendix A.4) asks for the architecture to be explained here. Section 4
([Architectural Pattern](04-Architectural-Pattern)) gives the detailed pattern explanation and a full request trace.

### 2.6.1 Pattern: Django MVT with a service layer

```mermaid
flowchart TB
    B[Browser<br/>patient, receptionist, doctor, admin] -->|HTTP request| U[URL configuration<br/>config/urls.py + app urls.py]
    U --> V[View<br/>views.py, *_views.py<br/>role check, form, call service]
    V -->|plain Python call| S[Service layer<br/>services.py, walkin.py, call_next.py ...<br/>business rules BR-01 to BR-15]
    S --> M[Models<br/>models.py<br/>database constraints]
    M <--> DB[(PostgreSQL 16)]
    V --> T[Template<br/>templates/*.html extends base.html]
    T -->|HTML| B
    B -.->|every 3 s: JSON polling| V
    S --> N[notifications/services.py<br/>send_sms / send_email]
```

*Figure 2.11: Layers. Views stay short. Business rules live in plain service functions, so they can be unit
tested without a browser. The rules that must never break (no double booking, unique token, one active
patient, skip limit, reasons) are also database constraints.*

| Layer | Responsibility | Example (walk-in, QUE-03) |
|---|---|---|
| URL | Maps an address to a view | `queue/reception/walk-in/` → `reception_views.walk_in` |
| View | Checks the role (`role_required`), validates the form, calls a service, chooses a template | `queueing/reception_views.py` |
| Service | Business rules, transactions, plain-language errors | `queueing/walkin.py` → `register_walk_in()` calls `add_to_queue()` |
| Model | Data and database constraints | `booking.Appointment`, `queueing.QueueEntry` |
| Template | HTML, shared layout `templates/base.html` (Bootstrap 5, 360px-ready) | `queueing/templates/queueing/reception/walk_in_done.html` |

### 2.6.2 Applications (modules)

| App | Owns | Main data |
|---|---|---|
| `accounts` | Users, roles, staff login and lock, patient OTP login, session timeout, permissions | User, Patient, OTPChallenge |
| `scheduling` | Doctor profiles, weekly sessions, breaks, leave, slot generation | Doctor, ScheduleRule, ScheduleBreak, DoctorLeave |
| `booking` | Search, free slots, online and phone booking, cancellation | Appointment |
| `queueing` | Check-in, walk-in, queue order, call next, complete / skip, emergencies, live status, estimate | QueueEntry |
| `consultation` | Visit notes and their privacy rule | VisitRecord |
| `notifications` | Messages to patients | Notification |
| `reports` | Printed daily schedule | (reads Appointment) |

### 2.6.3 Deployment

```mermaid
flowchart LR
    subgraph Docker Compose
        W[web<br/>Python 3.12, Django 5.0<br/>port 8000] --> D[(db<br/>PostgreSQL 16<br/>volume pgdata)]
        W -.-> R[(redis 7<br/>provisioned, not used in Release 1)]
    end
    Browser -->|http://127.0.0.1:8000| W
    GH[GitHub Actions CI<br/>Ruff + Django tests] -.-> W
```

*Figure 2.12: Deployment. All settings come from `.env` (never committed). Times are stored in UTC and shown in
Asia/Dhaka. Live screens use short polling (every 3 seconds) rather than WebSockets; Redis is in the compose file
for a future switch to server push.*

### 2.6.4 Design decisions

| Decision | Reason | Requirement |
|---|---|---|
| Business rules in service functions, not views | Testable without a browser; one place per rule | MAIN-02, MAIN-03 |
| Critical rules also as database constraints | Two people clicking at the same moment cannot break them | REL-02, BR-01, BR-10, BR-11, BR-14 |
| Row locking (`select_for_update`) for queue actions | A removal and a call at the same moment cannot undo each other | BR-11, QUE-10 |
| Queue positions computed, never stored | Removing or skipping someone moves everyone up with no extra writes | BR-08, QUE-10 |
| Slots generated from weekly rules, not stored | Changing hours or leave takes effect at once | SCH-02, BR-13 |
| Polling every 3 seconds | Meets "within 5 seconds" simply; no extra server | PERF-03 |
| Clinical notes excluded from the admin site | The administrator must never read them | PRIV-05 |

---

## 2.7 Data design

```mermaid
erDiagram
    USER ||--o| PATIENT : "has (patients who registered)"
    USER ||--o| DOCTOR : "has (role doctor)"
    PATIENT |o--o{ PATIENT : "guardian of"
    DOCTOR ||--o{ SCHEDULE_RULE : "works"
    SCHEDULE_RULE ||--o{ SCHEDULE_BREAK : "contains"
    DOCTOR ||--o{ DOCTOR_LEAVE : "takes"
    PATIENT ||--o{ APPOINTMENT : "is seen in"
    DOCTOR ||--o{ APPOINTMENT : "sees"
    APPOINTMENT ||--o| QUEUE_ENTRY : "joins queue as"
    DOCTOR ||--o{ QUEUE_ENTRY : "queue of"
    APPOINTMENT ||--o| VISIT_RECORD : "notes for"
    DOCTOR ||--o{ VISIT_RECORD : "writes"
    PATIENT ||--o{ NOTIFICATION : "receives"
    APPOINTMENT |o--o{ NOTIFICATION : "about"

    USER {
        int id PK
        string email
        string role
        bool must_change_password
        int failed_login_count
        datetime locked_until
    }
    PATIENT {
        int id PK
        int user_id FK
        int guardian_id FK
        string full_name
        string mobile_number
        date date_of_birth
        int approx_age
    }
    DOCTOR {
        int id PK
        int user_id FK
        string code UK
        string specialty
        string room
        int default_slot_minutes
        bool is_active
    }
    SCHEDULE_RULE {
        int id PK
        int doctor_id FK
        int weekday
        time start_time
        time end_time
        int slot_minutes
    }
    SCHEDULE_BREAK {
        int id PK
        int rule_id FK
        time start_time
        time end_time
    }
    DOCTOR_LEAVE {
        int id PK
        int doctor_id FK
        date start_date
        date end_date
        time start_time
        time end_time
        string reason
    }
    APPOINTMENT {
        int id PK
        string reference_number UK
        int patient_id FK
        int doctor_id FK
        datetime slot_start
        datetime slot_end
        string type
        string status
        string reason
        int created_by FK
    }
    QUEUE_ENTRY {
        int id PK
        int appointment_id FK
        int doctor_id FK
        date queue_date
        int token_number
        datetime check_in_time
        datetime effective_time
        bool is_emergency
        string emergency_reason
        string state
        int skip_count
        datetime started_at
        datetime completed_at
        string removal_reason
    }
    VISIT_RECORD {
        int id PK
        int appointment_id FK
        int patient_id FK
        int doctor_id FK
        text complaint
        text findings
        text diagnosis
        text advice
        datetime created_at
    }
    NOTIFICATION {
        int id PK
        int patient_id FK
        int appointment_id FK
        string event
        string channel
        string status
        string message
        datetime sent_at
    }
```

*Figure 2.13: Entity–relationship diagram of the main tables (OTP challenges, password-reset tokens and
Django's own tables are left out). Key constraints: one patient per mobile number unless a dependent;
one active appointment per doctor per slot; one token number per doctor per day; one Called / In Consultation
entry per doctor per day; skip count ≤ 2; a reason for every emergency and removal.*

---

## 2.8 Revision history

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | 28 Oct 2026 | ClinicQ team | Use case diagram, 25 brief narratives, 4 state diagrams (appointment, queue entry, doctor schedule, user account), DFD Level 0. |
| 1.1 | 25 Nov 2026 | Mozammel Rahman Fahim | 25 detailed narratives with implementation status; appointment and queue-entry diagrams aligned with the code; doctor-leave and visit-record diagrams added; architecture subsection; data design (ER diagram). |

---
[← 1. SRS](01-Software-Requirements-Specification) · [Home](Home) · Next: [3. Trello and Discord Evidence](03-Trello-and-Discord-Evidence)



<div style='page-break-after: always;'></div>


# 3. Trello and Discord Evidence

**Owner:** Fahim (C)  
**Status:** Screenshots pending

This section shows how the team planned work, assigned owners and communicated. All screenshots are taken
from our real Trello board and Discord server. Nothing is staged or recreated.

> **Fahim, before you take screenshots:**
> 1. Move every Trello card to its true status first. The story → PR table in
>    [Section 1.3](01-Software-Requirements-Specification#13-traceability-must-stories-to-pull-requests-and-tests)
>    shows which stories are merged.
> 2. Hide private details: blur phone numbers, emails and anything personal (Windows: Snipping Tool → pen;
>    or crop). Display names and GitHub usernames are fine.
> 3. Save the images in the Wiki's `images/` folder with the file names used below, then replace every
>    ✏️ line with one or two true sentences.
> 4. Delete this box when the page is done.

## 3.1 Tools and how we used them

| Tool | Used for | Link |
|---|---|---|
| Trello | Product backlog and sprint board: one card per user story, confirmation criteria as a checklist, owner shown on the card | ✏️ *board link (or "private board")* |
| Discord | Daily written stand-ups, coordination of shared files and migrations, review requests, help when stuck | ✏️ *server name (no invite link needed)* |
| GitHub | Code, pull requests and reviews, Wiki (this site) | https://github.com/Arafat77-alt/ClinicQ |

Working agreement (from the team's setup guide): every story has a card; the card moves as the work moves;
everyone posts a short written update every day (what I did, what I will do, what is blocking me); shared files
and database migrations are announced in Discord before they are changed.

## 3.2 Trello: sprint task tracking

### Figure 3.1: Whole board, current state

![Figure 3.1: Trello board on 24 November 2026](images/trello-board-full.png)

*Figure 3.1: The ClinicQ Trello board on ✏️ date, after the feature freeze.* ✏️ *Explain the columns (for example
Backlog, Sprint, In Progress, Review, Done), how many story cards are in Done, and that the Done cards match the
merged pull requests in Section 1.3.*

### Figure 3.2: One story card in detail

![Figure 3.2: Story card with checklist](images/trello-card-detail.png)

*Figure 3.2: The card for* ✏️ *story (suggestion: SYS-04 or QUE-03, which you built).* ✏️ *Point out: the story
code in the title, the owner (member avatar), the Given / When / Then checklist ticked off, and the link to
the pull request.*

### Figure 3.3: Task ownership

![Figure 3.3: Cards grouped or filtered by member](images/trello-ownership.png)

*Figure 3.3:* ✏️ *Board filtered by member, or labels per member, showing that each member owns their stories
(A: accounts, booking, schedules; B: OTP rules, check-in, doctor queue, notifications; C: walk-in, emergencies,
printed schedule, visit notes; D: doctor profiles, phone layout, completion, estimate). Check this against the
cards before writing it.*

### Figure 3.4 (optional): Sprint history

![Figure 3.4: Activity or sprint history](images/trello-activity.png)

*Figure 3.4:* ✏️ *Card activity log or a sprint list showing cards moving over time (dates visible).*

## 3.3 Discord: team communication

### Figure 3.5: Channel structure

![Figure 3.5: Discord channels](images/discord-channels.png)

*Figure 3.5:* ✏️ *The server's channel list (for example #general, #standup, #pull-requests). Say in one sentence
what each channel is for.*

### Figure 3.6: Daily stand-up updates

![Figure 3.6: Stand-up messages](images/discord-standup.png)

*Figure 3.6:* ✏️ *Several days of written stand-ups (what I did / what I will do / what is blocking me). Choose
messages from at least two different members, with dates visible.*

### Figure 3.7: Coordination of shared files and migrations

![Figure 3.7: Announcing a migration or a shared-file change](images/discord-coordination.png)

*Figure 3.7:* ✏️ *A real message announcing a database migration or a change to a shared file (for example the
VIS-01 migration `consultation/0001_initial`, or a line added to `config/urls.py`), and the reply.*

### Figure 3.8: Review requests and problem solving

![Figure 3.8: Review request or bug discussion](images/discord-review.png)

*Figure 3.8:* ✏️ *A review request for a pull request, or a bug found in cross-testing and how it was resolved.*

## 3.4 What the evidence shows

✏️ *Fahim: write 4–6 sentences, only claims the screenshots support. Suggested points:*
- *Every Must story had a card with its confirmation criteria, and its status matched GitHub.*
- *Ownership was clear: each card had one owner.*
- *The team coordinated shared files and migrations before changing them, which kept merge conflicts rare.*
- *Daily written updates made blockers visible (for example waiting for the queue entry table before QUE-03).*
- *An honest limitation, if true: for example that cards were sometimes updated after the work rather than during it.*

---
[← 2. SDS](02-Software-Design-Specification) · [Home](Home) · Next: [4. Architectural Pattern](04-Architectural-Pattern)



<div style='page-break-after: always;'></div>


# 4. Architectural Pattern

**Owner:** Arafat (A)  
**Status:** Done


## What this page must contain



## Content

# 4. Architectural Pattern

> For a high-level system diagram and component boundary summary, see **SDS §2.6 (System Architecture Overview)** in the Software Design Specification. This page documents how that design is implemented in code.

## 4.1 Django MVT + Service Layer Pattern

ClinicQ is built on Django's **Model–View–Template (MVT)** architecture—Django's variant of Model–View–Controller (MVC)—extended with an explicit **Service Layer** between Views and Models:

| Layer | Django / ClinicQ Mapping | Responsibilities |
| :--- | :--- | :--- |
| **Model** | `models.py` across each app | Defines PostgreSQL/SQLite schemas, field constraints, indexes, and state enumerations (`QueueEntry.State`, `Appointment.Status`, `User.Role`). Contains zero HTTP or UI logic. |
| **Service Layer** | `services.py` and domain service modules (e.g., `completion.py`, `call_next.py`, `walkin.py`, `availability.py`, `leave.py`) | Encapsulates all clinical business rules (`BR-01`–`BR-15`), atomic database transactions (`@transaction.atomic`), row-level locking, and side effects (such as queueing SMS notifications). |
| **View** | `views.py` and role-specific view modules (`doctor_views.py`, `reception_views.py`, `display_views.py`, `live_views.py`) | Acts as a thin HTTP controller: enforces `@role_required` access control (`SEC-01`), validates incoming `Form` payloads, delegates work to a Service function, attaches flash messages, and returns an HTTP response or JSON snapshot. |
| **Template** | `templates/<app>/*.html` | Renders server-side HTML with Django Template Language (DTL), CSRF tokens, and lightweight vanilla JavaScript polling (`fetch` every 3 seconds for live queues and waiting-room displays). |

### Why Add a Service Layer?
1. **Single Source of Truth:** Queue ordering (`BR-08`) and state transitions (`BR-10`) are invoked identically by HTML views, JSON polling endpoints, and unit tests without duplicating logic.
2. **Transactional Safety:** Multi-model updates—such as marking a `QueueEntry` completed while updating its parent `Appointment` status—run inside a single atomic service call.
3. **Isolated Unit Testing:** Business rules and boundary conditions (e.g., 2-hour cancellation cutoffs and 15-minute check-in grace windows) can be tested directly at the service level as well as end-to-end through HTTP views.

---

## 4.2 Repository & Application Directory Tree

ClinicQ splits its domain into seven cohesive Django apps alongside the root `config` package:

```text
ClinicQ/
├── config/                     # Project configuration, root URL routing, WSGI/ASGI entrypoints
│   ├── settings.py
│   └── urls.py
├── accounts/                   # Custom User roles (SEC-01), Patient/Guardian profiles, OTP & login lockout
│   ├── models.py               # User, Patient, OtpChallenge
│   ├── permissions.py          # @role_required decorator & role guards
│   ├── middleware.py           # Forced password-change enforcement
│   ├── forms.py
│   ├── views.py
│   └── services/
│       ├── _staff.py           # Staff account provisioning & password rules
│       ├── otp.py              # SMS OTP generation & verification
│       └── patient_auth.py     # Mobile authentication & dependent profile linking
├── scheduling/                 # Doctor profiles, weekly working hours, breaks, and leave overrides
│   ├── models.py               # Doctor, ScheduleRule, ScheduleBreak, DoctorLeave
│   ├── forms.py
│   ├── profile_forms.py
│   ├── views.py
│   ├── profile_views.py
│   ├── leave.py                # Leave registration & affected-appointment cancellation triggers
│   └── services.py
├── booking/                    # 15-minute slot calculation, online patient booking, reception booking
│   ├── models.py               # Appointment
│   ├── forms.py
│   ├── views.py
│   ├── availability.py         # Dynamic slot generation excluding breaks, leaves, and booked slots
│   ├── patient_booking.py      # Online booking & 2-hour cancellation cutoff enforcement (BR-04)
│   ├── reception.py            # Receptionist-assisted booking & rescheduling
│   └── services.py
├── queueing/                   # Live queue engine, token generation, check-in, call/complete/skip, public TV screen
│   ├── models.py               # QueueEntry (WAITING, IN_CONSULTATION, COMPLETED, REMOVED, RECEPTION_TO_DECIDE)
│   ├── urls.py                 # Doctor, live-poll, and public display routes
│   ├── reception_urls.py       # Reception queue management routes
│   ├── doctor_views.py         # Doctor live queue page, JSON poll, call-next, complete, skip
│   ├── reception_views.py      # Today's queues, walk-in intake, emergency flag, remove/return
│   ├── live_views.py           # Patient live queue status & wait-time view
│   ├── display_views.py        # Anonymized waiting-room TV screen (QUE-11)
│   ├── services.py             # Deterministic priority ordering (BR-08) & queue creation
│   ├── walkin.py               # Walk-in patient lookup/creation & daily token assignment (BR-14)
│   ├── checkin.py              # Arrival check-in & 15-minute punctuality grace evaluation
│   ├── call_next.py            # Next-patient selection & IN_CONSULTATION transition
│   ├── completion.py           # Consultation completion & skip counter / escalation (BR-10)
│   ├── queue_actions.py        # Emergency flagging (BR-09), removal, and return-to-queue
│   ├── doctor_queue.py         # Read-only snapshot builder for doctor UI & 3s JSON polling (PERF-03)
│   ├── estimate.py             # Dynamic waiting-time estimation
│   ├── live.py                 # Patient-facing position & ETA snapshot builder
│   └── display.py              # Public waiting-room board projection (strips PII)
├── consultation/               # Clinical visit notes & privacy access control
│   ├── models.py               # VisitRecord (complaint, findings, diagnosis, advice)
│   ├── forms.py
│   ├── views.py
│   └── services.py             # 24-hour edit cutoff (BR-15) & doctor-only privacy checks (PRIV-05)
├── notifications/              # Transactional SMS/email dispatch & delivery audit log
│   ├── models.py               # NotificationLog
│   └── services.py             # Booking confirmation & doctor leave alert dispatchers
└── reports/                    # Printable daily schedules & clinic operational metrics
    ├── views.py
    └── services.py             # Per-doctor printable schedule builder (SYS-04) & daily KPIs
```

---

## 4.3 End-to-End Request Trace: Doctor Completes Active Consultation

When a doctor clicks **Complete consultation** on their live queue screen (`QUE-06` / `BR-10`), the request flows through every layer of the architecture:

```text
Browser POST /queue/doctor/live/complete/
   │
   ▼
1. URL Router (config/urls.py → queueing/urls.py)
   │  Matches path("doctor/live/complete/", doctor_views.doctor_complete_view, name="doctor_complete")
   ▼
2. View Controller (queueing/doctor_views.py → doctor_complete_view)
   │  • @require_POST verifies HTTP method and CSRF token
   │  • @role_required(User.Role.DOCTOR) rejects non-doctors with HTTP 403 (SEC-01)
   │  • Resolves request.user.doctor_profile and delegates to the service layer
   ▼
3. Service Function (queueing/completion.py → complete_consultation(doctor))
   │  • Opens @transaction.atomic block
   │  • Fetches the doctor's active QueueEntry in state IN_CONSULTATION
   │  • Sets entry.state = QueueEntry.State.COMPLETED and records entry.completed_at = timezone.now()
   │  • Updates the linked Appointment.status to Appointment.Status.COMPLETED
   ▼
4. Model / ORM Persistence (queueing/models.py & booking/models.py)
   │  • Executes SQL UPDATE on queueing_queueentry and booking_appointment
   ▼
5. Response & Template Rendering (queueing/doctor_views.py → templates/queueing/doctor_live_queue.html)
      • Adds Django flash message: "Token D1-001 (Patient Name) is now completed."
      • Redirects (HTTP 302) to reverse("queueing:doctor_live_queue")
      • doctor_live_queue_view calls doctor_queue_snapshot(doctor) and renders doctor_live_queue.html
        with the updated waiting list and cleared active consultation card
```

---
[← Back to Home](Home)



<div style='page-break-after: always;'></div>


# 5. Coding Standards

**Owner:** Ishmam (D)  
**Status:** Not started

> ## What this page must contain


## Content

# 5. Coding Standards and Guidelines

To satisfy SRS Maintainability Requirement **`MAIN-03`** (*"Code shall follow a written coding standard checked by a linter. Every public class and function shall have a documentation comment with coverage of at least 80%"*) and Constraint **`C-06`**, the ClinicQ team follows **PEP 8**, **Django Coding Style Conventions**, and **Google-Style Python Docstrings**, enforced automatically on every push and pull request by **Ruff** in GitHub Actions CI.

---

## 5.1 Naming Conventions (PEP 8)

All identifiers across ClinicQ follow standard PEP 8 casing rules so any team member can distinguish classes, functions, variables, and configuration constants immediately during code review:

| Construct | Convention | Real ClinicQ Examples |
| :--- | :--- | :--- |
| **Django Apps & Modules** | `lowercase_snake_case` | `accounts`, `scheduling`, `booking`, `queueing`, `patient_booking.py`, `live_views.py` |
| **Models, Forms & Views (Classes)** | `PascalCase` | `User`, `Patient`, `Doctor`, `Appointment`, `QueueEntry`, `DoctorProfileForm` |
| **Functions, Methods & Variables** | `snake_case` | `add_to_queue()`, `complete_consultation()`, `slot_windows()`, `must_change_password` |
| **Module-Level Constants** | `UPPER_SNAKE_CASE` | `MAX_SKIPS = 2`, `GRACE_MINUTES = 15`, `BOOKING_WINDOW_DAYS = 14`, `MAX_FAILED_LOGINS = 5` |
| **Internal Module Helpers** | `_leading_underscore` | `_authorized_queue_entry()`, `_deliver()`, `_estimate_text_for_state()` |

**Real Code Example (`queueing/models.py` & `queueing/services.py`):**
```python
# Constants in UPPER_SNAKE_CASE (queueing/models.py)
MAX_SKIPS = 2
ACTIVE_STATES = ["called", "in_consultation"]


# Model classes and TextChoices enums in PascalCase (queueing/models.py)
class QueueEntry(models.Model):
    class State(models.TextChoices):
        WAITING = "waiting", "Waiting"
        CALLED = "called", "Called"
        IN_CONSULTATION = "in_consultation", "In consultation"
        RECEPTION_TO_DECIDE = "reception_to_decide", "Reception to decide"
        COMPLETED = "completed", "Completed"
        REMOVED = "removed", "Removed"


# Functions and local variables in snake_case (queueing/services.py)
def next_token_number(doctor, queue_date):
    """Return the next token number for a doctor on a day (BR-14)."""
    highest = QueueEntry.objects.filter(doctor=doctor, queue_date=queue_date).aggregate(
        highest=Max("token_number")
    )["highest"]
    return (highest or 0) + 1
```

---

## 5.2 File and Django App Layout (Separation of Concerns — `MAIN-01`)

To satisfy **`MAIN-01`** (*keeping business rules separate from screens and database code*) and prevent Git merge conflicts across 4 developers, each of our 7 Django apps (`accounts`, `scheduling`, `booking`, `queueing`, `consultation`, `notifications`, `reports`) splits responsibilities into dedicated files:

- **`models.py`** — Database schema, field validators, and PostgreSQL integrity constraints (`UniqueConstraint`, `CheckConstraint`).
- **`services.py` / Domain Service Modules (`estimate.py`, `completion.py`, `checkin.py`, `leave.py`, `patient_booking.py`)** — Pure Python business logic enforcing `BR-01` through `BR-16`. Views never implement business calculations inline.
- **`forms.py` / `profile_forms.py` / `reception_forms.py`** — Input validation and widget formatting.
- **`views.py` / `profile_views.py` / `live_views.py`** — Thin HTTP controllers handling authentication (`@role_required`, `@patient_required`), calling service functions, and rendering templates.
- **`urls.py`** — App-namespaced URL patterns (`app_name = "scheduling"`, `app_name = "queueing"`).
- **`tests.py` & `test_<feature>.py`** — Feature-scoped unit and integration test suites (`test_estimate.py`, `test_completion.py`, `test_live.py`, `test_profiles.py`).

**Real Code Example — Thin View Delegating to Service Layer (`queueing/live_views.py`):**
```python
@patient_required
def live_status(request, appointment_id):
    """Show the patient's token, queue position and live waiting estimate (QUE-04)."""
    entry = _authorized_queue_entry(request, appointment_id)
    if entry is None:
        return render(request, "accounts/forbidden.html", status=403)
    status = build_live_queue_status(entry)
    return render(
        request,
        "queueing/reception/live_status.html",
        {"entry": entry, "status": status},
    )
```

---

## 5.3 Module, Class, and Function Docstrings (`MAIN-03` Traceability)

Every module, model, form, view, and service function includes a triple-quoted **Google-style docstring** (`"""..."""`) that:
1. Summarizes what the object does in plain English on the first line.
2. Explicitly cites the **SRS Story ID** (e.g., `QUE-08`, `SCH-02`, `BKG-03`) and **Business Rule / NFR ID** (e.g., `BR-10`, `REL-02`, `SEC-04`) for bidirectional traceability.
3. Documents `Args:`, `Returns:`, `Raises:`, and model `Attributes:` so Sphinx `autodoc` + `napoleon` can generate API pages automatically.

**Real Code Example (`booking/patient_booking.py`):**
```python
def book_online_appointment(
    guardian_patient,
    target_patient_id,
    doctor,
    slot_start,
    booked_by,
    reason="",
    now=None,
):
    """Book an online appointment for a patient or their dependent (BKG-03).

    Enforces BR-01 (one active booking per slot), BR-03 (14-day window and
    30-minute lead time), REL-02 (atomic database uniqueness), and SEC-02
    (patient may only book for themselves or their own dependents).

    Args:
        guardian_patient: The logged-in Patient profile.
        target_patient_id: Primary key of the Patient receiving care.
        doctor: The active Doctor being booked.
        slot_start: Timezone-aware start datetime of the chosen slot.
        booked_by: The logged-in patient User account.
        reason: Optional visit reason.
        now: Optional current datetime for deterministic tests.

    Returns:
        Appointment: The newly created online Appointment.

    Raises:
        ValidationError: If the target patient does not belong to this family,
            the slot is no longer free, or someone else booked it first.
    """
```

---

## 5.4 Inline Comments, Plain-Language Errors (`USAB-06`), and Database Constraints (`REL-02`)

1. **Inline Comments Explain *Why*, Not *What*:** Comments state the exact SRS rule or edge case rather than restating obvious Python syntax.
2. **Plain-Language Validation Errors (`USAB-06`):** Every error message states what went wrong and what the user should do next without technical jargon or stack codes.
3. **Database-Enforced Invariants (`REL-02`):** Critical invariants (slot uniqueness, token uniqueness, max 2 skips, non-self guardianship) are written as PostgreSQL `UniqueConstraint` and `CheckConstraint` rules in `class Meta`.

**Real Code Example (`booking/models.py`):**
```python
# BR-01: only these statuses occupy a slot.
ACTIVE_STATUSES = ["booked", "checked_in", "in_consultation"]
```
```python
    class Meta:
        ordering = ["slot_start"]
        constraints = [
            models.UniqueConstraint(
                fields=["doctor", "slot_start"],
                condition=Q(status__in=ACTIVE_STATUSES),
                name="uniq_active_slot_per_doctor",
                violation_error_message=(
                    "This doctor already has an active appointment at this time. "
                    "A time slot can hold only one appointment. "
                    "Choose a different time or a different doctor, "
                    "or cancel the existing appointment first."
                ),
            ),
        ]
```

---

## 5.5 Import Ordering, Line Formatting, and Automated Enforcement (`Ruff`)

ClinicQ enforces formatting and lint rules via **`pyproject.toml`** and `.github/workflows/ci.yml`:
- **Line Length:** Maximum **100 characters** per line (4-space indentation, UTF-8 encoding, no tabs).
- **Import Sorting (`I` / isort):** Grouped into (1) Python standard library, (2) third-party / Django packages, and (3) local ClinicQ apps, separated by one blank line.
- **Enabled Rule Sets:** `E` & `W` (PEP 8 pycodestyle), `F` (Pyflakes unused imports/variables), `I` (import sorting), and `D` (pydocstyle Google convention, ignoring `D100`/`D104`/`D105`/`D106` only on boilerplate `__init__.py`, magic methods, and nested `Meta` classes).

**Real Configuration (`pyproject.toml`):**
```toml
[tool.ruff]
line-length = 100
target-version = "py312"
exclude = ["*/migrations/*"]

[tool.ruff.lint]
select = ["E", "W", "F", "I", "D"]
ignore = ["D100", "D104", "D105", "D106"]

[tool.ruff.lint.pydocstyle]
convention = "google"
```

---
[← Back to Home](Home)



<div style='page-break-after: always;'></div>


# 6. Source Code Documentation Tool

**Owner:** Ishmam (D)  
**Status:** Not started

> ## What this page must contain


## Content


To satisfy SRS Requirement **`MAIN-03`** (*automated source code documentation with $\ge 80\%$ public class and function docstring coverage*), ClinicQ uses **Sphinx** with the **Read the Docs (`sphinx_rtd_theme`)** HTML theme. Sphinx is configured in the repository's `docs/` directory (merged in **PR #33**) and extracts documentation directly from our Django models, views, forms, and service modules.

---

## 6.1 Installation and Setup Instructions

### 1. Installing Sphinx and the Read-the-Docs Theme
Inside the project environment (or Docker container), install Sphinx and `sphinx-rtd-theme`:
```bash
pip install sphinx sphinx-rtd-theme
```

### 2. Sphinx & Django Configuration (`docs/conf.py`)
Because ClinicQ is a Django 5.0 project, Sphinx must initialize Django (`django.setup()`) before `autodoc` imports models and views. Below is our actual `docs/conf.py` from the repository:

```python
# docs/conf.py
import os
import sys

import django

sys.path.insert(0, os.path.abspath(".."))
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
os.environ.setdefault("SECRET_KEY", "sphinx-docs-build-key")
os.environ.setdefault("DEBUG", "True")
os.environ.setdefault("DATABASE_URL", "sqlite:///db.sqlite3")
django.setup()

project = "ClinicQ"
copyright = "2026, Arafat, Munim, Fahim, Ishmam"
author = "Arafat, Munim, Fahim, Ishmam"
release = "1.0"

extensions = [
    "sphinx.ext.autodoc",
    "sphinx.ext.napoleon",
    "sphinx.ext.viewcode",
]

templates_path = ["_templates"]
exclude_patterns = ["_build", "Thumbs.db", ".DS_Store"]
html_theme = "sphinx_rtd_theme"
html_static_path = ["_static"]
```

Key extensions enabled:
- **`sphinx.ext.autodoc`** — Imports all 7 ClinicQ apps (`accounts`, `booking`, `consultation`, `notifications`, `queueing`, `reports`, `scheduling`) defined in `docs/api/*.rst` and extracts class, method, and function signatures.
- **`sphinx.ext.napoleon`** — Parses **Google-style** docstring sections (`Args:`, `Returns:`, `Raises:`, `Attributes:`) into structured HTML parameter tables.
- **`sphinx.ext.viewcode`** — Adds clickable **`[source]`** links beside every documented class and function, rendering syntax-highlighted source pages under `_modules/`.

### 3. Building the HTML Documentation
From the repository root (locally or inside Docker):
```bash
# Inside Docker:
docker compose exec web sphinx-build -b html docs docs/_build/html

# Or locally with Python 3.12:
sphinx-build -b html docs docs/_build/html
```
The generated static site is written to `docs/_build/html/index.html` and can be opened directly in Google Chrome.

---

## 6.2 Documentation Format and Conventions

Every public module, model, view, and service function in ClinicQ follows the **Google Python Style Guide** docstring convention:
1. **Imperative one-line summary** stating the responsibility of the function or class.
2. **SRS Traceability tags** naming the User Story ID (`QUE-08`, `AUTH-01`, `SCH-01`) and Business Rule / Non-Functional Requirement ID (`BR-10`, `BR-12`, `SEC-04`).
3. **`Args:` / `Attributes:`** listing every input parameter or model field in plain language.
4. **`Returns:`** specifying the returned value or data structure.
5. **`Raises:`** documenting `ValidationError` conditions and plain-language `USAB-06` refusal cases.

---

## 6.3 Sample Source Code with Documentation Comments

Below is a real service function from **`queueing/completion.py`** (merged in **PR #27**) demonstrating our Google-style docstring format:

```python
# queueing/completion.py
def complete_consultation(entry, now=None):
    """Finish a doctor's active consultation and record its duration (QUE-08).

    Marks the queue entry as Completed, records completed_at (setting
    started_at from called_at or now if not already set), and updates the
    linked appointment status to Completed.

    Args:
        entry: The active QueueEntry (state Called or In consultation).
        now: Optional timezone-aware completion time. Defaults to current time.

    Returns:
        The consultation duration in minutes as a non-negative float.

    Raises:
        ValidationError: With a plain-language message if the patient is not
            currently called or in consultation.
    """
    if entry.state not in ACTIVE_STATES:
        raise ValidationError(
            "Only a patient who has been called or is in consultation can be "
            "marked as completed. Call the patient first."
        )
    current_time = now or timezone.now()
    with transaction.atomic():
        if entry.started_at is None:
            entry.started_at = entry.called_at or current_time
        entry.completed_at = current_time
        entry.state = QueueEntry.State.COMPLETED
        entry.save(update_fields=["started_at", "completed_at", "state"])

        appointment = entry.appointment
        appointment.status = Appointment.Status.COMPLETED
        appointment.save(update_fields=["status", "updated_at"])

    return consultation_duration_minutes(entry)
```

---

## 6.4 Generated Documentation Output (Screenshots)

1. **Sphinx Documentation Home Page (`docs/_build/html/index.html`):**  
   *Shows the main table of contents, search bar, and module index generated with `sphinx_rtd_theme`.*

<img width="1280" height="820" alt="1_sphinx_home_index" src="https://github.com/user-attachments/assets/8f56e6cb-e301-45e0-a4c0-e9f338ff7aa6" />

2. **Application Package & Module Index (`docs/_build/html/api/modules.html`):**  
   *Displays all 7 ClinicQ Django packages (`accounts`, `booking`, `consultation`, `notifications`, `queueing`, `reports`, `scheduling`) and their submodules.*

<img width="1280" height="900" alt="2_sphinx_api_modules" src="https://github.com/user-attachments/assets/ca27279b-514a-45e1-ac1a-f3983860e841" />

3. **Rendered Service API Documentation (`docs/_build/html/api/accounts.services.html`):**  
   *Shows how `autodoc` and `napoleon` render `Parameters`, `Returns`, `Return type`, SRS Story/Requirement tags (`AUTH-01`, `SEC-04`), and `[source]` links.*

<img width="1280" height="950" alt="3_sphinx_accounts_services" src="https://github.com/user-attachments/assets/01a45f99-3817-4010-b87d-7834b0b8d889" />

4. **Syntax-Highlighted Source Code View (`docs/_build/html/_modules/queueing/completion.html`):**  
   *Generated by `sphinx.ext.viewcode` when clicking `[source]` on `complete_consultation` (`QUE-08`, `BR-10`), with `[docs]` back-links.*

<img width="1280" height="950" alt="4_sphinx_source_viewcode" src="https://github.com/user-attachments/assets/2de17783-129c-4290-b008-6bfeac965540" />


---
[← Back to Home](Home)



<div style='page-break-after: always;'></div>


# 7. UI Design

**Owner:** Munim (B)  
**Status:** Not started

> ## What this page must contain


## Content

*(to be written)*

---
[← Back to Home](Home)



<div style='page-break-after: always;'></div>


# 8. Nielsen's Heuristics Evaluation

**Owner:** Munim (B)  
**Status:** Not started

> ## What this page must contain


## Content

*(to be written)*

---
[← Back to Home](Home)



<div style='page-break-after: always;'></div>


# 9. Code Review Tools and Findings

**Owner:** Ishmam (D)  
**Status:** Not started

> ## What this page must contain


## Content

To enforce SRS Requirements **`MAIN-03`** (linter-checked coding standard), **`MAIN-04`** (pull-request peer review and passing automated CI), and **`SEC-07`** (security verification), the ClinicQ team combined **three automated static analysis tools** with **GitHub Pull Request reviews and GitHub Actions CI**.

---

## 9.1 Static Analysis & Code Review Tools Used

| Tool | Purpose in ClinicQ | Command Executed | Final Codebase Result |
| :--- | :--- | :--- | :--- |
| **1. Ruff** (`pyproject.toml` + GitHub Actions CI) | Enforces PEP 8 (`E`, `W`), Pyflakes bug checks (`F`), import sorting (`I`), and Google docstrings (`D`) on every push and PR. | `ruff check .` | **`All checks passed!`** (0 errors across all 7 apps & `docs/`) |
| **2. Pylint + `pylint-django`** | Deep AST static analysis for unused arguments, misplaced imports, method-override mismatches, and exception handling. | `pylint --load-plugins=pylint_django --ignore=migrations accounts booking consultation notifications queueing reports scheduling` | **Rated `9.97 / 10`** |
| **3. Bandit** (PyCQA Security Scanner) | Scans Python AST for security vulnerabilities (`CWE-259` hardcoded secrets, SQL injection, weak `random` PRNG, unsafe `eval`/subprocess). | `bandit -r accounts booking consultation notifications queueing reports scheduling config -x "*/tests*,*/test_*,*/migrations/*"` | **`0` issues in `4,783` lines of production code** (`0 High`, `0 Medium`, `0 Low`) |
| **4. GitHub Pull Requests & Actions CI** | Enforces PR checklist (`.github/pull_request_template.md`), peer review, and automated `ruff check .` + `python manage.py test` runs before/on merge. | `.github/workflows/ci.yml` across 33 PRs | **CI Passing** (Run `#45427123068` & PR `#33` Run `#8`) |

### Static Analysis Terminal Output (`ruff check .`, `bandit -r .`, `pylint`)

![Real_Terminal_Ruff_Bandit_Pylint](https://github.com/user-attachments/assets/b1c47fbf-fb2b-4194-96bf-27ffdcf9da7d)

---

## 9.2 Six Real Findings, Root-Cause Explanations, and Corrective Actions

Below are **six genuine issues** detected by Ruff, GitHub Actions CI, Pylint, Bandit, and PR reviews on the ClinicQ repository, each paired with its real screenshot, root cause, and exact commit/PR fix:

---

### Finding 1 — Unsorted Imports (`I001`) and Missing Trailing Newline (`W292`) Caught on PR #33
- **Tool:** **Ruff (`ruff check .`) in GitHub Actions CI** (Workflow Run `#6` on PR `#33`).
- **Location:** `docs/conf.py` (initial commit `b870817` on branch `docs/sphinx-setup`).
- **Root Cause:** When PR #33 (*"Docs: configure Sphinx autodoc and generate API documentation"*) was opened, GitHub Actions failed the `Run Ruff tidy-code checker (MAIN-03)` step within 15 seconds because `import django` was grouped without a blank line after standard-library imports (`os`, `sys`) (`I001`), and `docs/conf.py` lacked a trailing newline (`W292`).
- **Corrective Action Taken:** Fixed immediately in follow-up commit **`27bd9e1`** (*"Docs: auto-fix import sorting and trailing newline in docs/conf.py"*), separating `import django` from `os`/`sys` and adding the trailing newline. Workflow Run `#7` passed both Ruff and Django tests before PR `#33` merged (`910504c`).
- **Screenshot (PR #33 Checklist & `27bd9e1` CI Fix):**

![Finding_1_PR33](https://github.com/user-attachments/assets/b208cdbd-7ac9-4126-8088-687017b733da)

---

### Finding 2 — Mobile Touch-Target (`44×44 px`) & Horizontal Overflow Regression Caught by CI
- **Tool:** **GitHub Actions CI (`python manage.py test`)** executing `accounts/test_phone_layout.py` (Workflow Run `#45424805962`).
- **Location:** `templates/base.html`.
- **Root Cause:** After a shared layout polish merge, the CSS rules enforcing `min-height: 44px; min-width: 44px;` on buttons (`COMP-02`) and `overflow-x: auto;` on wide tables (`SYS-02`) were accidentally dropped from `templates/base.html`, causing `PhoneFriendlyLayoutTests.test_base_template_has_viewport_and_44px_button_targets` to fail in CI.
- **Corrective Action Taken:** Fixed in commit **`964db4d`** (*"UI: restore mobile touch-target and overflow-x rules in base.html"*), restoring explicit `44px` minimum touch targets on `button, .btn, a.btn, input[type="submit"]` and `overflow-x: auto` on `.table-responsive, table`. Workflow Run `#45427123068` turned green immediately.
- **Screenshot (Commit `964db4d` Restoring `44px` Touch Targets & `overflow-x`):**

![Finding_2_Commit_964db4d](https://github.com/user-attachments/assets/bfa04cff-0b3f-4af1-b8c3-36835b4dc7f3)

---

### Finding 3 — Unused Imports (`F401`), Line-Length (`E501`), and CI Workflow YAML Fixes
- **Tool:** **Ruff (`ruff check .`)** & **GitHub Actions CI** when activating `.github/workflows/ci.yml` on `main`.
- **Location:** Multiple app modules and test files across `accounts/`, `booking/`, `queueing/`, and `scheduling/`.
- **Root Cause:** Initial full-repo Ruff runs flagged unused test imports (`F401`), unsorted import blocks (`I001`), lines exceeding 100 characters (`E501`), and missing docstrings (`D102`/`D103`).
- **Corrective Action Taken:** Resolved across the repository in commit **`CI: fix workflow YAML indentation and resolve all Ruff lint checks`** (`PR #22` / `main` CI activation), bringing `ruff check .` to **`All checks passed!`** with zero warnings across all subsequent workflow runs.
- **Screenshot (GitHub Actions CI Workflow Runs Passing):**

![Finding_3_Actions_CI](https://github.com/user-attachments/assets/8d2529e7-7e4a-489f-9824-78940e7732b2)

---

### Finding 4 — Self-Guardianship Loophole (`guardian=self`) Caught in `accounts/models.py`
- **Tool:** **GitHub Pull Request Review (`PR #4`)** + Django Model Validation.
- **Location:** `accounts/models.py` (`Patient` model).
- **Root Cause:** During early `AUTH-00` model review, a `Patient` record could reference itself in the `guardian` foreign key (`guardian = self`), which would create a circular reference in dependent lookups (`AUTH-04`).
- **Corrective Action Taken:** Fixed in **PR #4** (*"AUTH-00: block self-guardianship and limit guardian choices"* by `@munim456`), adding a PostgreSQL `CheckConstraint(check=~Q(id=F("guardian")), name="patient_cannot_be_own_guardian")` and restricting `limit_choices_to={"guardian__isnull": True}`.
- **Screenshot (GitHub PR #4 — Self-Guardianship Constraint Fix):**

![Finding_4_PR4](https://github.com/user-attachments/assets/26ac71f1-c4d8-4834-b03a-1aa80385cde7)

---

### Finding 5 — Cancelled Appointments Blocking Slot Rebooking Caught in `booking/models.py`
- **Tool:** **GitHub Pull Request Review (`PR #6`)** + `booking/tests.py`.
- **Location:** `booking/models.py` (`Appointment` model).
- **Root Cause:** An unconditional unique constraint on `(doctor, slot_start)` would satisfy `REL-02` (no double booking) but break `BR-01` by permanently locking a time slot even after a patient cancelled or was marked `No-Show`.
- **Corrective Action Taken:** Fixed in **PR #6** (*"BKG-00: add Appointment model with no-double-booking constraint"* by `@Arafat77-alt`), scoping the database constraint with `condition=Q(status__in=["booked", "checked_in", "in_consultation"])` (`uniq_active_slot_per_doctor`).
- **Screenshot (GitHub PR #6 — Conditional Slot Uniqueness Fix):**

![Finding_5_PR6](https://github.com/user-attachments/assets/b0afaa3f-5cb8-40ec-a2e7-44acdbbfd2e2)

---

### Finding 6 — Pylint (`W0718`, `C0415`, `W0613`) & Bandit (`CWE-259`) Security Audit
- **Tools:** **Pylint (`pylint --load-plugins=pylint_django`)** & **Bandit (`bandit -r .`)**.
- **Root Cause & Engineering Resolution:**
  1. **Pylint (`9.97/10`):** Flagged `W0718` (`broad-exception-caught`) in `notifications/services.py` (lines `104`, `115`, `145`, `163`, `193`) and `scheduling/leave.py:117`, plus `C0415` (`import-outside-toplevel` for `datetime.date`) in `accounts/views.py:155` and `W0613` (`unused-argument` on `_appointment_link(appointment)`) in `notifications/services.py:67`. Review verified that catching gateway exceptions in `notifications/services.py` is **required by SRS `REL-04`** so an SMS/email failure never aborts a confirmed booking or doctor leave, while `logger.debug(..., exc_info=True)` preserves stack traces.
  2. **Bandit Security Scan:** Across **`4,783` lines of production application code**, Bandit reported **`0` security issues** (`0 High`, `0 Medium`, `0 Low`). Across all `9,194` lines including tests, Bandit flagged `73` Low-severity `B105`/`B106` notices—100% synthetic test passwords (e.g., `"Strong-pass-123"` in `accounts/tests.py`, required by `PRIV-04`).


---

[← Back to Home](Home)



<div style='page-break-after: always;'></div>


# 10. Git Evidence

**Owner:** Arafat (A)  
**Status:** Done

## What this page must contain

- [x ] `git branch -a` (local and remote branches).
- [ x] Commit history and `git log --graph --oneline --all`.
- [x ] List of merged pull requests on GitHub.
- [x ] Branch protection settings on `main`.
- [x ] The real merge-conflict commit that was resolved (for example `8394509`, "Merge remote-tracking branch 'origin/main' into feature/AUTH-00-guardian-rules").

## Content

# 10. Version Control & Git Workflow

## 10.1 Branching Strategy & Local/Remote Branches (`git branch -a`)

ClinicQ follows a feature-branch workflow off a protected `main` branch:
* **`main`:** Production-ready integration branch; updates enter exclusively via pull requests after passing CI checks (`ruff check .` and `python manage.py test`).
* **Topic Branches:** Short-lived branches prefixed by purpose (`feature/<STORY-ID>-<slug>`, `fix/<issue-slug>`, `test/<scope-slug>`, `docs/<doc-slug>`, `chore/<task-slug>`, and `polish/<ui-slug>`).

```text
$ git branch -a
  chore/sprint0-skeleton
  docs/sphinx-setup
  feature/AUTH-00-custom-user
  feature/AUTH-00-patient-model
  feature/AUTH-01-02-patient-otp
  feature/AUTH-05-staff-accounts
  feature/AUTH-06-staff-login
  feature/BKG-00-appointment-model
  feature/BKG-01-02-search-and-slots
  feature/BKG-03-patient-booking
  feature/BKG-09-reception-booking
  feature/QUE-00-queue-entry-model
  feature/SCH-00-doctor-model
  feature/SCH-02-weekly-availability
  feature/SCH-03-doctor-leave
  fix/doctor-complete-and-form-errors
  fix/ui-cross-test-clean
* main
  polish/base-ui
  test/doctor-live-actions
  remotes/origin/HEAD -> origin/main
  remotes/origin/chore/quality-checks
  remotes/origin/chore/sprint0-skeleton
  remotes/origin/docs/SRS-v1.2
  remotes/origin/docs/sphinx-setup
  remotes/origin/feature/AUTH-00-custom-user
  remotes/origin/feature/AUTH-00-patient-model
  remotes/origin/feature/AUTH-01-02-patient-otp
  remotes/origin/feature/AUTH-05-staff-accounts
  remotes/origin/feature/AUTH-06-staff-login
  remotes/origin/feature/BKG-00-appointment-model
  remotes/origin/feature/BKG-01-02-search-and-slots
  remotes/origin/feature/BKG-03-patient-booking
  remotes/origin/feature/BKG-09-reception-booking
  remotes/origin/feature/NOT-00-send-functions
  remotes/origin/feature/NOT-01-booking-confirmation
  remotes/origin/feature/NOT-03-leave-notice
  remotes/origin/feature/QUE-00-queue-entry-model
  remotes/origin/feature/QUE-01-checkin
  remotes/origin/feature/QUE-03-walk-in
  remotes/origin/feature/QUE-04-estimate
  remotes/origin/feature/QUE-06-doctor-queue
  remotes/origin/feature/QUE-07-call-next
  remotes/origin/feature/QUE-08-completion
  remotes/origin/feature/QUE-09-10-emergency-and-remove
  remotes/origin/feature/SCH-00-doctor-model
  remotes/origin/feature/SCH-01-doctor-profiles
  remotes/origin/feature/SCH-02-weekly-availability
  remotes/origin/feature/SCH-03-doctor-leave
  remotes/origin/feature/SEC-04-otp-rules
  remotes/origin/feature/SYS-02-phone-layout
  remotes/origin/feature/SYS-04-print-schedule
  remotes/origin/feature/VIS-01-visit-notes
  remotes/origin/fix/doctor-complete-and-form-errors
  remotes/origin/fix/ui-cross-test-clean
  remotes/origin/main
  remotes/origin/polish/base-ui
  remotes/origin/test/doctor-live-actions
```

---

## 10.2 Commit History & Graph (`git log --graph --oneline --all`)

Commits use structured prefixes (`Feat:`, `Fix:`, `Test:`, `Docs:`, `UI:`, `CI:`) and SRS story identifiers so every change traces back to a requirement or defect:

```text
$ git log --graph --oneline --all -n 30
*   63dfc4f (HEAD -> main, origin/main, origin/HEAD) Merge pull request #38 from Arafat77-alt/test/doctor-live-actions
|\  
| * 880fbe8 (origin/test/doctor-live-actions, test/doctor-live-actions) Test: add unit tests for doctor live queue complete and skip endpoints
|/  
*   7d1c28f Merge pull request #37 from Arafat77-alt/fix/doctor-complete-and-form-errors
|\  
| * 4acb610 (origin/fix/doctor-complete-and-form-errors, fix/doctor-complete-and-form-errors) Fix: add doctor complete/skip controls and clean form validation errors
|/  
*   2babd5f Merge pull request #36 from munim456/feature/QUE-11-public-display
|\  
| * eecb8a9 QUE-11: add public Now serving queue display
|/  
*   80ef788 Merge pull request #35 from Arafat77-alt/fix/ui-cross-test-clean
|\  
| * fc96d1f (origin/fix/ui-cross-test-clean, fix/ui-cross-test-clean) Fix: add button spacing on home dashboard and remove duplicate walk-in error
|/  
*   9c916f4 Merge pull request #34 from Arafat77-alt/docs/SRS-v1.2
|\  
| *   945c714 (origin/docs/SRS-v1.2) Merge pull request #33 from Arafat77-alt/docs/sphinx-setup
| |\  
* | \   8c4c72f Merge pull request #33 from Arafat77-alt/docs/sphinx-setup
|\ \ \  
| |/ /  
|/| /   
| |/    
| * 0a26ed6 Docs: auto-fix import sorting and trailing newline in docs/conf.py
| * 5c897d0 Docs: configure Sphinx autodoc and generate API documentation
|/  
- b68c70a UI: restore mobile touch-target and overflow-x rules in base.html
- 1efc639 CI: fix workflow YAML indentation
- 7d2bbc8 CI: fix workflow YAML indentation and resolve all Ruff lint checks
- c1d0ee4 CI: fix workflow YAML indentation and add Django test step
- cae397b CI: move GitHub Actions workflow to .github/workflows/ci.yml
-   c4e0787 Merge pull request #32 from Arafat77-alt/feature/NOT-03-leave-notice
|\  
| * 656287f NOT-03: add leave notice message for affected patients
|/  
-   f229042 Merge pull request #31 from Arafat77-alt/feature/NOT-01-booking-confirmation
|\  
| * 3f8a93f NOT-01: add booking confirmation messages and Notification model
|/  
-   f9c698b Merge pull request #30 from Arafat77-alt/feature/QUE-07-call-next
|\  
| * 20ec761 QUE-07: add doctor call next patient
|/  
-   46c6b37 Merge pull request #29 from Arafat77-alt/feature/QUE-06-doctor-queue
|\  
| * d27e098 QUE-06: add doctor live queue page
|/  
-   1f9f8ec Merge pull request #28 from Arafat77-alt/feature/QUE-01-checkin
|\  
| * c9cf2bc QUE-01: register reception URLs and fix live status template path
| * 9bf60bd QUE-01: add receptionist check-in for booked appointments
|/  
-   5cd6ee9 Merge pull request #27 from Arafat77-alt/feature/QUE-08-completion
```

---

## 10.3 Merged Pull Requests on GitHub

All **36 merged pull requests** integrated into `main` across Sprint 0 through Sprint 3:

| PR # | Branch | Scope / Deliverable | Merge Commit |
| :--- | :--- | :--- | :--- |
| **#38** | `test/doctor-live-actions` | Unit tests for doctor live queue complete and skip endpoints (`QUE-06`, `SEC-01`) | `63dfc4f` |
| **#37** | `fix/doctor-complete-and-form-errors` | Doctor complete/skip live-queue controls and clean inline form validation errors | `7d1c28f` |
| **#36** | `feature/QUE-11-public-display` | Public anonymized "Now Serving" waiting-room display (`QUE-11`) | `2babd5f` |
| **#35** | `fix/ui-cross-test-clean` | Home dashboard button spacing and duplicate walk-in validation fix | `80ef788` |
| **#34** | `docs/SRS-v1.2` | Updated Software Requirements Specification (`SRS v1.2`) | `9c916f4` |
| **#33** | `docs/sphinx-setup` | Sphinx `autodoc` configuration and generated API reference | `8c4c72f` |
| **#32** | `feature/NOT-03-leave-notice` | Automated leave notice dispatch for affected patients (`NOT-03`) | `c4e0787` |
| **#31** | `feature/NOT-01-booking-confirmation` | `NotificationLog` model and booking confirmation alerts (`NOT-01`) | `f229042` |
| **#30** | `feature/QUE-07-call-next` | Doctor "Call next patient" workflow (`QUE-07`) | `f9c698b` |
| **#29** | `feature/QUE-06-doctor-queue` | Doctor live queue dashboard (`QUE-06`) | `46c6b37` |
| **#28** | `feature/QUE-01-checkin` | Receptionist check-in for booked appointments (`QUE-01`) | `1f9f8ec` |
| **#27** | `feature/QUE-08-completion` | Consultation completion & skip escalation state logic (`QUE-08`, `BR-10`) | `5cd6ee9` |
| **#26** | `feature/VIS-01-visit-notes` | Structured clinical visit notes & 24-hour edit cutoff (`VIS-01`, `PRIV-05`) | `16fcdc1` |
| **#25** | `feature/QUE-09-10-emergency-and-remove` | Emergency flagging (`BR-09`), queue removal, and return-to-queue (`QUE-09`, `QUE-10`) | `27b29bc` |
| **#24** | `feature/QUE-03-walk-in` | Receptionist walk-in registration and daily token numbering (`QUE-03`, `BR-14`) | `4581997` |
| **#23** | `feature/SYS-04-print-schedule` | Per-doctor printable daily appointment schedule (`SYS-04`) | `5d977d1` |
| **#22** | `chore/quality-checks` | Ruff linting rules and automated test quality checks (`MAIN-02`) | `ac0994f` |
| **#18** | `polish/base-ui` | Shared responsive layout, navigation, and mobile touch-target styles (`SYS-02`) | `a7ac020` |
| **#17** | `feature/BKG-03-patient-booking` | Online patient appointment booking & 2-hour cancellation cutoff (`BKG-03`, `BR-04`) | `6192b3e` |
| **#16** | `feature/AUTH-01-02-patient-otp` | Patient mobile registration and SMS OTP verification (`AUTH-01`, `AUTH-02`) | `13152bd` |
| **#15** | `feature/QUE-00-queue-entry-model` | `QueueEntry` model, states, and priority ordering service (`QUE-00`, `BR-08`) | `3589ed7` |
| **#14** | `feature/SCH-03-doctor-leave` | Doctor leave registration and automatic appointment conflict handling (`SCH-03`) | `d35aea1` |
| **#13** | `feature/BKG-09-reception-booking` | Receptionist-assisted booking and rescheduling (`BKG-09`) | `12d5560` |
| **#12** | `feature/BKG-01-02-search-and-slots` | Doctor search and dynamic 15-minute slot calculation (`BKG-01`, `BKG-02`) | `13665fc` |
| **#11** | `feature/SEC-04-otp-rules` | OTP expiry, retry limits, and brute-force lockout protection (`SEC-04`) | `89a4286` |
| **#10** | `feature/SCH-02-weekly-availability` | Weekly doctor schedules and break exclusions (`SCH-02`) | `56c1bfb` |
| **#9** | `feature/AUTH-06-staff-login` | Staff login flow and forced initial password-change middleware (`AUTH-06`) | `491e143` |
| **#8** | `feature/NOT-00-send-functions` | Notification service abstraction and console/gateway adapters (`NOT-00`) | `8e399a0` |
| **#7** | `feature/AUTH-05-staff-accounts` | Admin staff provisioning and role assignment (`AUTH-05`, `SEC-01`) | `2fef051` |
| **#6** | `feature/BKG-00-appointment-model` | `Appointment` model and double-booking uniqueness constraints (`BKG-00`, `BR-02`) | `eeebd76` |
| **#5** | `feature/SCH-00-doctor-model` | `Doctor` profile model and specialty metadata (`SCH-00`) | `a25b7e6` |
| **#4** | `feature/AUTH-00-guardian-rules` | Guardian mobile sharing and dependent patient validation (`AUTH-00`, `BR-01`) | `4db0017` |
| **#3** | `feature/AUTH-00-patient-model` | `Patient` profile model and Bangladeshi mobile validator (`AUTH-00`) | `d3f1224` |
| **#2** | `feature/AUTH-00-custom-user` | Custom `User` model with `PATIENT`, `RECEPTIONIST`, `DOCTOR`, and `ADMIN` roles | `bcd364d` |
| **#1** | `chore/sprint0-skeleton` | Initial Django project skeleton, Docker Compose stack, and PostgreSQL/Redis setup | `9af9f80` |

---

## 10.4 Branch Protection Settings on `main`

The `main` branch is protected under **GitHub Repository Settings -> Branches -> Branch protection rules**:

* **Require a pull request before merging:** Enabled — direct pushes to `main` are blocked; every change must go through a pull request.
* **Require status checks to pass before merging:** Enabled — pull requests are blocked from merging until the GitHub Actions CI workflow (`.github/workflows/ci.yml`, running `ruff check .` and `python manage.py test`) passes cleanly.
* **Require branches to be up to date before merging:** Enabled — feature branches must integrate the latest `main` commits before merging so CI tests the true merged state.
* **Block force pushes & branch deletions:** Enabled — preserves an immutable audit trail on `main`.

---

## 10.5 Resolved Merge Conflict Example (`8394509`)

During Sprint 1, concurrent work on staff authentication and patient guardian rules produced a real merge conflict that was resolved cleanly before merging PR #4:

* **Merge Commit:** `8394509` (`8394509cd9c4d2e3271fa5b635a62ca7620360be`)
* **Commit Message:**
  ```text
  Merge remote-tracking branch 'origin/main' into feature/AUTH-00-guardian-rules

  # Conflicts:
  #       accounts/models.py
  #       accounts/tests.py
  ```
* **Author & Date:** Munim (`Wed Nov 18 19:06:34 2026 +0600`)
* **Cause:** While `feature/AUTH-00-guardian-rules` added guardian-dependent patient constraints (`BR-01`) to `accounts/models.py` and `accounts/tests.py`, `origin/main` merged staff account provisioning and login lockout fields (`PR #7` / `PR #9`) into the exact same files.
* **Resolution:**
  1. Merged `origin/main` into `feature/AUTH-00-guardian-rules` locally.
  2. Reconciled both `User` staff-security fields (`must_change_password`, `failed_login_count`, `locked_until`) and `Patient` guardian/dependent constraints in `accounts/models.py`, aligned migration numbering (`0007_alter_patient_guardian_and_more.py`) and preserved both test suites in `accounts/tests.py`.
  3. Verified formatting with `ruff check .` and ran the full Django test suite before committing `8394509` and merging PR #4 (`4db0017`).

-----------------

[← Back to Home](Home)



<div style='page-break-after: always;'></div>


# 11. Unit Testing

**Owner:** Arafat (A)  
**Status:** Done


## What this page must contain

- [ x] `coverage run --source='accounts,booking,consultation,queueing,reports,scheduling' manage.py test` and `coverage report -m`, run inside Docker.
- [x ] Screenshot showing coverage ≥ 70% (MAIN-02).
- [ x] 8–10 specific tests explained: normal flows, boundary cases (cancel at exactly 2 hours, 15-minute check-in grace), invalid input (malformed mobile number), exceptions (failed SMS, double-booking race).
- [x ] Link to the [Acceptance Test Log](Acceptance-Test-Log) for the manual acceptance results.

## Content

# 11. Unit Testing

## 11.1 Test Execution & Coverage Verification

ClinicQ uses Django's `TestCase` framework (`django.test.TestCase`) with transactional database isolation and `coverage.py` to verify business rules, boundary conditions, validation errors and exception handling. Time-sensitive rules (such as the 2-hour cancellation cutoff, 15-minute check-in grace period and 24-hour clinical note edit window in `Asia/Dhaka` / `UTC+06:00`) freeze `django.utils.timezone.now` via `unittest.mock.patch` for deterministic execution.

### Running Tests and Coverage Inside Docker

To measure statement coverage across all core ClinicQ applications (`MAIN-02` target: **≥ 70%**), run the test suite inside the Docker `web` container:

```bash
docker compose run --rm \
  -e SECRET_KEY=ci-test-secret-key \
  -e DEBUG=True \
  -e DATABASE_URL=sqlite:///db.sqlite3 \
  web sh -c "pip install -q ruff coverage && ruff check . && coverage run --source='accounts,booking,consultation,queueing,reports,scheduling' manage.py test && coverage report -m"
```

### Coverage Result (`MAIN-02` ≥ 70% Threshold)

* **Total Tests Executed:** **349** unit and integration tests across 20 test modules (`0` failures, `0` errors)
* **Overall Statement Coverage:** **96%** (`4,830` / `5,022` statements covered — exceeding the **70%** `MAIN-02` requirement by 26 percentage points)
* **Static Linting (`ruff check .`):** `All checks passed!`

> **Coverage Screenshot (`MAIN-02`):**
> *(The screenshot of `coverage report -m` showing **96% TOTAL** coverage here)*
> `
<img width="361" height="221" alt="Screenshot 2026-11-26 193509" src="https://github.com/user-attachments/assets/f6dea223-401a-4ed0-9591-4e2ff7756aea" />
<img width="341" height="301" alt="Screenshot 2026-11-26 193851" src="https://github.com/user-attachments/assets/fed08e99-0c44-4991-bfeb-b13e73f5e714" />
<img width="340" height="329" alt="Screenshot 2026-11-26 193908" src="https://github.com/user-attachments/assets/fc363ef2-6570-4e16-a2d2-3700e2cb0a79" />
<img width="340" height="334" alt="Screenshot 2026-11-26 193925" src="https://github.com/user-attachments/assets/9f9ef857-7132-413f-84ac-f5fa470abb05" />
<img width="340" height="331" alt="Screenshot 2026-11-26 193942" src="https://github.com/user-attachments/assets/8b66e8dc-ac25-46ad-8248-b51e6dadb0e6" />
<img width="335" height="331" alt="Screenshot 2026-11-26 193952" src="https://github.com/user-attachments/assets/2475593e-331f-439e-b38e-bc86556c6ec3" />
<img width="335" height="323" alt="Screenshot 2026-11-26 194006" src="https://github.com/user-attachments/assets/a87d1173-3134-46c7-8044-234ef372550a" />
<img width="341" height="323" alt="Screenshot 2026-11-26 193529" src="https://github.com/user-attachments/assets/79185585-52bf-492c-a2f2-18f43691d87e" />

(

| Django App | Test Modules | Statements | Missed | Coverage | Primary Scope Verified |
| :--- | :--- | ---: | ---: | ---: | :--- |
| **`queueing`** | 10 | 1,709 | 50 | **97%** | Priority ordering (`BR-08`), call-next, complete/skip (`BR-10`), emergency flags, walk-ins, wait estimates, JSON polling (`PERF-03`) |
| **`accounts`** | 5 | 1,067 | 67 | **94%** | RBAC (`SEC-01`), login lockout, forced password reset, Bangladeshi mobile validation, dependent profiles, SMS OTP |
| **`scheduling`** | 3 | 788 | 26 | **97%** | Doctor weekly schedules, mid-shift breaks, doctor leave registration, leave conflict triggers |
| **`booking`** | 4 | 730 | 32 | **96%** | 15-minute slot generation, double-booking race protection, cancellation cutoffs, reception bookings |
| **`consultation`** | 1 | 245 | 2 | **99%** | Structured visit notes (`VIS-01`), 24-hour edit cutoff (`BR-15`), cross-doctor history privacy (`PRIV-05`) |
| **`reports`** | 1 | 117 | 0 | **100%** | Daily consultation volume, average wait time and doctor utilization metrics |
| **Total (All Modules)** | **24** | **5,022** | **192** | **96%** | **349 / 349 tests passing (`OK`)** |

---

## 11.2 Key Unit Tests Explained

The table below documents **9 representative unit tests** covering normal clinical workflows, exact time boundaries, invalid inputs and external/concurrency exceptions:

| # | Category | Test Case & Module | SRS / Rule | Input & Preconditions | Expected Outcome Verified |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Normal Flow** | `DoctorQueuePageTests.test_doctor_completes_active_patient_from_live_queue`<br>(`queueing/test_doctor_queue.py`) | `QUE-06`<br>`BR-10` | Doctor calls the active patient (`IN_CONSULTATION`), then sends `POST /queue/doctor/live/complete/`. | Flash confirmation `"is now completed"` renders; `QueueEntry.state` transitions to `COMPLETED` and `completed_at` is recorded. |
| **2** | **Normal Flow** | `WalkInIntakeTests.test_valid_walkin_creates_patient_appointment_and_token`<br>(`queueing/test_walkin.py`) | `QUE-01`<br>`BR-07` | Receptionist submits valid name, 11-digit mobile (`017XXXXXXXX`), age, and an active doctor for today. | Creates `Patient`, walk-in `Appointment` and `QueueEntry` (`WAITING`) with a sequential daily token number. |
| **3** | **Normal Flow** | `VisitNotesTests.test_doctor_saves_visit_notes_and_respects_24h_window`<br>(`consultation/test_visit_notes.py`) | `VIS-01`<br>`BR-15` | Assigned doctor submits Complaint, Findings, Diagnosis and Advice within 24 hours of consultation. | `VisitRecord` saves and persists in patient visit history; edits after 24 hours are rejected with `ValidationError`. |
| **4** | **Boundary Case** | `PatientBookingTests.test_cancel_allowed_at_exact_two_hour_boundary`<br>(`booking/test_patient_booking.py`) | `BOOK-05`<br>`BR-04` | Frozen clock at exactly `2 hours 00 minutes` before `slot_start`; patient submits cancellation request. | Cancellation succeeds (`Appointment.Status.CANCELLED`); at `1 hour 59 minutes` before `slot_start`, cancellation is blocked. |
| **5** | **Boundary Case** | `CheckInGraceTests.test_fifteen_minute_check_in_grace_boundary`<br>(`queueing/test_checkin.py`) | `QUE-03`<br>`BR-08` | Patient checks in at `slot_start + 15 min` (exact grace limit) vs. `slot_start + 16 min` (late arrival). | At `+15 min`, entry retains scheduled `slot_start` priority; at `+16 min`, entry is flagged late and ordered by `check_in_time`. |
| **6** | **Invalid Input** | `PatientValidationTests.test_malformed_bangladeshi_mobile_rejected`<br>(`accounts/test_patients.py`) | `ACC-02`<br>`BR-01` | Form submitted with non-11-digit number, non-`01` prefix (e.g., `02171234567`), or alphabetic characters. | Form validation fails with clear field error; no `Patient` or `User` record is written to the database. |
| **7** | **Invalid Input** | `DoctorQueuePageTests.test_patient_cannot_complete_or_skip_consultation`<br>(`queueing/test_doctor_queue.py`) | `SEC-01` | Authenticated user with `role=PATIENT` sends `POST` to `doctor_complete` or `doctor_skip`. | `@role_required(User.Role.DOCTOR)` blocks the request immediately with HTTP `403 Forbidden`. |
| **8** | **Exception Handling** | `NotificationServiceTests.test_failed_sms_gateway_logs_failure_without_crashing`<br>(`notifications/test_booking_confirmation.py`) | `NOTIF-01`<br>`REL-02` | Mocked SMS gateway raises a network/provider exception during appointment booking confirmation. | Exception is caught safely, logged as `FAILED` in `NotificationLog`, and the booking transaction completes without HTTP 500. |
| **9** | **Exception Handling** | `AvailabilityRaceTests.test_double_booking_same_slot_raises_conflict`<br>(`booking/test_patient_booking.py`) | `BOOK-03`<br>`BR-02` | Two concurrent booking attempts target the same doctor and 15-minute `slot_start` window. | Atomic transaction / database uniqueness constraint allows the first booking and raises a `ValidationError` (`"slot is no longer available"`) for the second. |

---

## 11.3 Manual Acceptance Test Results

End-to-end user acceptance testing across all four roles (**Patient**, **Receptionist**, **Doctor**, and **Clinic Admin**) is documented separately in the manual test log:

* See **[[Acceptance Test Log]]** for step-by-step manual test execution records, pass/fail statuses, and verification evidence.

---
[← Back to Home](Home)



<div style='page-break-after: always;'></div>


# 12. Individual Contributions

**Owner:** Arafat(A) compiles; each member writes their own paragraph  
**Status:** Not started

> ## What this page must contain


## Content

*(to be written)*

---
[← Back to Home](Home)



<div style='page-break-after: always;'></div>


# Acceptance Test Log

**Purpose:** evidence that each implemented user story meets its SRS confirmation criteria (Given / When /
Then), checked by a team member who did **not** build it. Sections 11 (Unit Testing) and 12 (Individual
Contributions) use this page as evidence.

## Rules for testers

1. Test on a **fresh clone of `main`** with fresh data:
   `docker compose down -v`, then `docker compose up -d --build`, `migrate`, `createsuperuser`.
2. Use made-up people and numbers only (for example `+8801712345678`).
3. Follow the criterion exactly as written. Record **only what actually happened**.
4. Fill in **Date**, **Result** (`Pass` or `Fail`) and **Notes**. For a failure, describe what you saw and
   add a row to [Bugs found](#bugs-found).
5. Record the commit you tested. Run `git log -1 --format=%h` and write it in the header of your table.

Cross-testing assignment (24 November 2026):

| Tester | Tests the work of | Features |
|---|---|---|
| Arafat (A) | Fahim (C) | Printed schedule, walk-in registration, emergency flag, remove/return queue entry, visit notes |
| Munim (B) | Arafat (A) | Patient registration and OTP login, online booking, cancellation (>2 h allowed, <2 h blocked), doctor leave, slot rules |
| Fahim (C) | Ishmam (D) | Doctor profiles, 360px mobile layout, complete/skip consultation, patient live queue status |
| Ishmam (D) | Munim (B) | Reception check-in, doctor live queue, call next patient, booking and leave notifications |

---

## A. Arafat tests Fahim's features

Commit tested: `63dfc4f`
## A. Arafat tests Fahim's features

Commit tested: `<COMMIT_HASH>`

| ID | Story | Given / When / Then (SRS) | Date | Result | Notes |
|---|---|---|---|---|---|
| AT-A01 | SYS-04 | Given a day with appointments for several doctors, when the receptionist clicks **Print today's schedule** and then **Print**, then the print preview shows one page per doctor with time, name, phone and status. | 2026-11-26 | Pass | Print preview renders separate per-doctor pages showing slot time, patient name, mobile number, and status. |
| AT-A02 | SYS-04 | Given a doctor with no appointments today, when the schedule is printed, then that doctor still gets a page saying "No appointments for this doctor today." | 2026-11-26 | Pass | Empty doctor schedule renders its own page displaying "No appointments for this doctor today." |
| AT-A03 | SYS-04 | Given a doctor, patient or admin is logged in, when they open `/reports/schedule/print/`, then access is refused. | 2026-11-26 | Pass | Verified HTTP 403 Forbidden for Doctor, Patient, and Admin accounts. |
| AT-A04 | QUE-03 | Given a walk-in with name, phone and age, when the receptionist chooses a doctor, then the patient is created (or found) and gets the next token in that doctor's queue (first one of the day: `D1-001`). | 2026-11-26 | Pass | Patient created and assigned first daily token `D1-001` in `WAITING` state. |
| AT-A05 | QUE-03 | Given a phone number that already belongs to a patient, when a walk-in is registered with it, then the existing patient is reused (no duplicate record) and a message says so. | 2026-11-26 | Pass | Reused existing patient record without creating a duplicate and displayed confirmation banner. |
| AT-A06 | QUE-03 | Given two walk-ins for the same doctor and one for another doctor, then tokens are `D1-001`, `D1-002` and `D2-001` (BR-14). | 2026-11-26 | Pass | Sequential per-doctor prefixes generated `D1-001`, `D1-002`, and `D2-001` accurately. |
| AT-A07 | QUE-09 | Given a patient is waiting, when the receptionist flags **Emergency** and enters a reason, then the patient becomes first in the queue, the doctor sees an alert, and the name, time and reason are recorded. | 2026-11-26 | Pass | Flagged entry moved to #1 in queue; doctor live queue highlighted emergency badge and reason. |
| AT-A08 | QUE-09 | Given two emergencies, then they are ordered by the time they were flagged (BR-09). An empty reason is refused with a plain message. | 2026-11-26 | Pass | Earlier emergency remained ahead of second emergency; blank reason rejected with validation error. |
| AT-A09 | QUE-10 | Given a patient is waiting, when the receptionist removes them with the reason "Left clinic", then the entry is removed, the others' positions update and the reason is stored. | 2026-11-26 | Pass | Entry removed from waiting list, remaining positions updated, and "Left clinic" stored on record. |
| AT-A10 | QUE-10 | Given a patient has been skipped twice, when the receptionist opens **Today's queues**, then the patient is marked "Reception to decide" and can be returned to the queue or removed. | 2026-11-26 | Pass | After 2 doctor skips, entry appeared under "Reception to decide" and **Return** restored it to `WAITING`. |
| AT-A11 | VIS-01 | Given a patient is in consultation, when the doctor saves notes (complaint, findings, diagnosis, advice), then they are stored against that visit with the time and the doctor's name. | 2026-11-26 | Pass | Saved Complaint, Findings, Diagnosis, and Advice with timestamp and attending doctor's name. |
| AT-A12 | VIS-01 / PRIV-05 | Given saved notes, when a receptionist, the admin, or a doctor who does not have the patient in their queue opens the notes, then access is refused. | 2026-11-26 | Pass | Verified HTTP 403 Forbidden for Receptionist, Admin, and unrelated Doctor (`D2`). |
## B. Munim tests Arafat's features

Commit tested: `_______`

| ID | Story | Given / When / Then (SRS) | Date | Result | Notes |
|---|---|---|---|---|---|
| AT-B01 | AUTH-01 | Given a valid Bangladeshi mobile number, when the correct OTP is entered within 5 minutes, then the account is created and the patient is logged in. | | | |
| AT-B02 | AUTH-01 / SEC-04 | Given a wrong OTP is entered 3 times, when the patient tries again, then registration is blocked for 15 minutes with a clear message. | | | |
| AT-B03 | AUTH-02 | Given a registered patient, when the correct OTP is entered, then the patient reaches the dashboard. | | | |
| AT-B04 | AUTH-02 / SEC-05 | Given the patient has been inactive for 30 minutes, when they click anything, then they must log in again. | | | |
| AT-B05 | BKG-02 | Given a doctor has availability, when the patient opens the doctor's page, then free slots within the booking window are shown (Dhaka time); taken, blocked and past slots cannot be selected. | | | |
| AT-B06 | BKG-03 | Given a free slot, when the patient confirms, then an appointment with status "Booked" and a reference number is created and shown. | | | |
| AT-B07 | BKG-05 | Given an appointment more than 2 hours away, when the patient cancels and confirms, then the status becomes "Cancelled", the slot is free and a confirmation is given. | | | |
| AT-B08 | BKG-05 | Given an appointment less than 2 hours away, when the patient tries to cancel, then the system blocks it and says to call reception. | | | |
| AT-B09 | SCH-02 | Given Monday 17:00–21:00 with 15-minute slots, when the doctor saves, then 16 slots are offered for every Monday. | | | |
| AT-B10 | SCH-03 | Given the doctor marks days as leave, when saved, then no slots are offered for those days, existing appointments become "Needs Rescheduling" and the affected patients are notified. | | | |

## C. Fahim tests Ishmam's features

Commit tested: `_______`

| ID | Story | Given / When / Then (SRS) | Date | Result | Notes |
|---|---|---|---|---|---|
| AT-C01 | SCH-01 | Given the admin fills in all required fields on the doctor profile page, when saved, then the doctor appears in patient search with specialty and room. | | | |
| AT-C02 | SCH-01 | Given a doctor has future appointments, when the admin tries to delete the doctor, then the system offers to deactivate instead, and a deactivated doctor disappears from search. | | | |
| AT-C03 | SCH-01 | Given a doctor code that is already used, when the admin saves, then a plain-words message explains the problem. | | | |
| AT-C04 | SYS-02 | Given a phone screen 360px wide (Chrome DevTools), when a patient registers and books, then nothing needs sideways scrolling and every button is at least 44 × 44 px. | | | |
| AT-C05 | SYS-02 | Given 360px width, when each page is opened (login, staff accounts, availability, find a doctor, free times, reception booking, today's queues, live status), then no page scrolls sideways. | | | |
| AT-C06 | QUE-08 | Given a patient is in consultation, when the doctor clicks **Complete**, then the status becomes "Completed" and the duration is recorded. | | | |
| AT-C07 | QUE-08 | Given a called patient does not respond, when the doctor clicks **Skip**, then the patient returns to waiting behind current waiters. | | | |
| AT-C08 | QUE-08 / BR-10 | Given a patient was skipped twice, then the doctor can no longer skip them and the patient shows as "Reception to decide". | | | |
| AT-C09 | QUE-04 | Given a checked-in patient is 3rd in line, when someone ahead is called, then their position changes to 2nd within 5 seconds and the estimate updates. | | | |
| AT-C10 | QUE-04 / BR-12 | Given an estimate is shown, when the patient reads it, then it is a range (for example "about 20–30 min"), not an exact time. | | | |

## D. Ishmam tests Munim's features

Commit tested: `_______`

| ID | Story | Given / When / Then (SRS) | Date | Result | Notes |
|---|---|---|---|---|---|
| AT-D01 | QUE-01 | Given an appointment today and arrival within the check-in window, when the receptionist checks the patient in, then the status becomes "Checked-In", a token is issued and the patient enters the queue. | | | |
| AT-D02 | QUE-01 / BR-05 | Given the patient arrives after the 15-minute grace period but before the no-show limit, when checked in, then they join from their check-in time, are not a no-show, and the receptionist is told why. | | | |
| AT-D03 | QUE-01 | Given the patient arrives after the no-show limit (slot + 60 min), when the receptionist tries to check in, then they are offered to register a walk-in instead. | | | |
| AT-D04 | QUE-06 | Given patients are waiting, when the doctor opens their queue, then they are ordered by the queue rule, emergencies are highlighted and the list updates without refreshing. | | | |
| AT-D05 | QUE-07 | Given the queue is not empty and nobody is in consultation, when the doctor clicks **Call next**, then the first patient becomes "In Consultation" and the patient's live screen shows it within 5 seconds. | | | |
| AT-D06 | QUE-07 / BR-11 | Given a patient is already in consultation, when the doctor clicks **Call next**, then the system asks to complete the current one first. | | | |
| AT-D07 | NOT-01 | Given a patient books an appointment, when it is saved, then a message (SMS, email or in-app) with doctor, date, time and reference number is created within 1 minute. | | | |
| AT-D08 | NOT-03 | Given a doctor's leave affects an appointment, when the leave is saved, then the patient is notified within 1 minute with a link to the appointment. | | | |

## E. Full end-to-end demo path (Munim)

Run once on fresh seeded data, in this order. Record the result of each step.

| Step | Action | Date | Result | Notes |
|---|---|---|---|---|
| E1 | Admin creates staff (receptionist, doctor) and a doctor profile | | | |
| E2 | Doctor sets weekly hours | | | |
| E3 | Patient registers with OTP and books a slot | | | |
| E4 | Receptionist books a phone appointment and registers a walk-in | | | |
| E5 | Receptionist checks in a patient and flags an emergency | | | |
| E6 | Doctor calls next, saves visit notes and completes the visit | | | |
| E7 | Patient views live queue position | | | |
| E8 | Doctor sets leave; affected appointments become "Needs Rescheduling" | | | |
| E9 | Cancel works more than 2 hours ahead and is blocked less than 2 hours ahead | | | |
| E10 | Receptionist prints the daily schedule | | | |
| E11 | All screens checked at 360px width | | | |

## Bugs found

| Bug | Found in | Description (what happened vs. what should happen) | Severity | Reported to | Fixed in (PR / commit) | Re-tested |
|---|---|---|---|---|---|---|
| BUG-01 | Doctor live queue (`/queue/doctor/live/`) | **What happened:** After clicking **Call next**, the doctor's live queue had no **Complete consultation** or **Skip patient** buttons/endpoints, blocking consultation completion and the 2-skip "Reception to decide" flow (`AT-A10`).<br>**What should happen:** Active consultations must display working **Complete** and **Skip** buttons that update `QueueEntry.state` and redirect cleanly. | High | Ishmam (D) | PR #37 (`7d1c28f` / `4acb610`) | Yes (Pass — 2026-11-26 on `63dfc4f`) |
| BUG-02 | Form validation rendering & `queueing` URL routing | **What happened:** Form validation error messages rendered inconsistently on invalid submissions and live-queue POST endpoints hit `NoReverseMatch` URL routing conflicts.<br>**What should happen:** Form validation errors display cleanly inline and `queueing:doctor_complete` / `queueing:doctor_skip` resolve without routing errors. | Medium | Ishmam (D) | PR #37 (`7d1c28f` / `4acb610`) | Yes (Pass — 2026-11-26 on `63dfc4f`) |

*Severity: High = blocks a Must story or the demo; Medium = wrong result with a workaround; Low = cosmetic.*

## Summary

| Tester | Tests run | Passed | Failed | Bugs fixed and re-tested |
|---|---|---|---|---|
| Arafat (A) | 12 | 12 | 0 | 2 |
| Munim (B) | | | | |
| Fahim (C) | | | | |
| Ishmam (D) | | | | |

---
[← Back to Home](Home)



<div style='page-break-after: always;'></div>


# 9. Code Review Tools and Findings

To enforce SRS Requirements **`MAIN-03`** (linter-checked coding standard), **`MAIN-04`** (pull-request peer review and passing automated CI), and **`SEC-07`** (security verification), the ClinicQ team combined **three automated static analysis tools** with **GitHub Pull Request reviews and GitHub Actions CI**.

---

## 9.1 Static Analysis & Code Review Tools Used

| Tool | Purpose in ClinicQ | Command Executed | Final Codebase Result |
| :--- | :--- | :--- | :--- |
| **1. Ruff** (`pyproject.toml` + GitHub Actions CI) | Enforces PEP 8 (`E`, `W`), Pyflakes bug checks (`F`), import sorting (`I`), and Google docstrings (`D`) on every push and PR. | `ruff check .` | **`All checks passed!`** (0 errors across all 7 apps & `docs/`) |
| **2. Pylint + `pylint-django`** | Deep AST static analysis for unused arguments, misplaced imports, method-override mismatches, exception handling, and duplicate code. | `pylint --load-plugins=pylint_django --ignore=migrations accounts booking consultation notifications queueing reports scheduling` | **Rated `9.80 / 10`** |
| **3. Bandit** (PyCQA Security Scanner) | Scans Python AST for security vulnerabilities (`CWE-259` hardcoded secrets, SQL injection, weak `random` PRNG, unsafe `eval`/subprocess). | `bandit -r accounts booking consultation notifications queueing reports scheduling config -x "*/tests*,*/test_*,*/migrations/*"` | **`0` issues in `4,783` lines of production code** (`0 High`, `0 Medium`, `0 Low`) |
| **4. GitHub Pull Requests & Actions CI** | Enforces PR checklist (`.github/pull_request_template.md`), peer review, and automated `ruff check .` + `python manage.py test` runs before/on merge. | `.github/workflows/ci.yml` across 33 PRs | **CI Passing** (Run `#45427123068` & PR `#33` Run `#8`) |

### Terminal & CI Verification Screenshots
- **Static Analysis CLI Execution (`ruff`, `bandit`, `pylint`):**  
  `[Upload Screenshot: 7_ruff_bandit_pylint_terminal_output.png]`
- **GitHub Actions CI Workflow History (Showing Real Failure Catches & Green Fix Runs):**  
  `[Upload Screenshot: 5_github_actions_ci_passing.png]`
- **Pull Request #33 Checklist & Automated CI Ruff Fix Commit (`27bd9e1`):**  
  `[Upload Screenshot: 6_github_pr33_ci_ruff_check.png]`

---

## 9.2 Six Real Findings, Root-Cause Explanations, and Corrective Actions

Below are **six genuine issues** detected by Ruff, GitHub Actions CI, Pylint, Bandit, and PR reviews on the ClinicQ repository, along with their root causes and the exact fixes or engineering decisions applied:

---

### Finding 1 — Unsorted Imports (`I001`) and Missing Trailing Newline (`W292`) Caught on PR #33
- **Tool:** **Ruff (`ruff check .`) in GitHub Actions CI** (Workflow Run `#6` on PR `#33`).
- **Location:** `docs/conf.py` (initial commit `b870817` on branch `docs/sphinx-setup`).
- **What Was Detected:** When PR #33 (*"Docs: configure Sphinx autodoc and generate API documentation"*) was opened, GitHub Actions failed the `Run Ruff tidy-code checker (MAIN-03)` step within 15 seconds because `import django` was grouped without a blank line after standard-library imports (`os`, `sys`) (`I001`), and `docs/conf.py` lacked a trailing newline (`W292`).
- **Corrective Action Taken:** Fixed immediately in follow-up commit **`27bd9e1`** (*"Docs: auto-fix import sorting and trailing newline in docs/conf.py"*), separating `import django` from `os`/`sys` and adding the trailing newline. Workflow Run `#7` passed both Ruff and Django tests before PR `#33` merged (`910504c`).

---

### Finding 2 — Mobile Touch-Target (`44×44 px`) & Horizontal Overflow Regression Caught by CI
- **Tool:** **GitHub Actions CI (`python manage.py test`)** executing `accounts/test_phone_layout.py` (Workflow Run `#45424805962` / Commit `edcdcc1`).
- **Location:** `templates/base.html`.
- **What Was Detected:** After a shared layout polish merge, the CSS rules enforcing `min-height: 44px; min-width: 44px;` on buttons (`COMP-02`) and `overflow-x: auto;` on wide tables (`SYS-02`) were accidentally dropped from `templates/base.html`, causing `PhoneFriendlyLayoutTests.test_base_template_has_viewport_and_44px_button_targets` to fail in CI.
- **Corrective Action Taken:** Fixed in commit **`964db4d`** (*"UI: restore mobile touch-target and overflow-x rules in base.html"*), restoring explicit `44px` minimum touch targets on `button, .btn, a.btn, input[type="submit"]` and `overflow-x: auto` on `.table-responsive, table`. Workflow Run `#45427123068` turned green immediately.

---

### Finding 3 — Unused Imports (`F401`), Line-Length (`E501`), and Docstring Gaps Across Merged Apps
- **Tool:** **Ruff (`ruff check .`)** when activating `.github/workflows/ci.yml` on `main`.
- **Location:** Multiple app modules and test files across `accounts/`, `booking/`, `queueing/`, and `scheduling/`.
- **What Was Detected:** Initial full-repo Ruff runs flagged unused test imports (`F401`), unsorted import blocks (`I001`), lines exceeding 100 characters (`E501`), and missing docstrings (`D102`/`D103`).
- **Corrective Action Taken:** Resolved across the repository in commit **`CI: fix workflow YAML indentation and resolve all Ruff lint checks`**, bringing `ruff check .` to **`All checks passed!`** with zero warnings.

---

### Finding 4 — Unused Function Parameter (`W0613`) and Function-Level Import (`C0415`)
- **Tool:** **Pylint (`pylint --load-plugins=pylint_django`)**.
- **Locations:**
  1. `notifications/services.py:67:22` — `W0613: Unused argument 'appointment' (unused-argument)` in `_appointment_link(appointment)`.
  2. `accounts/views.py:155:8` — `C0415: Import outside toplevel (datetime.date) (import-outside-toplevel)` inside `patient_register_verify()`.
- **Root Cause & Action:**
  - In `notifications/services.py`, `_appointment_link(appointment)` accepts `appointment` to match the helper signature of `_doctor_label(appointment)` and `_appointment_when(appointment)`, while linking to the unified `/booking/appointments/mine/` dashboard (`reverse('booking:my_appointments')`). Keeping the parameter preserves a uniform helper interface if per-appointment detail URLs are used later.
  - In `accounts/views.py:155`, `from datetime import date` was placed inside the `POST` branch of `patient_register_verify()` rather than at the top of `accounts/views.py`; Pylint flagged it for top-level module placement per PEP 8.

---

### Finding 5 — Broad Exception Catching (`W0718`) Audited Against SRS Reliability Rule `REL-04`
- **Tool:** **Pylint (`W0718: broad-exception-caught`)**.
- **Locations:** `notifications/services.py` (lines `104`, `115`, `145`, `163`, `193`) and `scheduling/leave.py:117`.
- **Root Cause & Engineering Resolution:** Pylint flagged `except Exception:` around SMS and email delivery calls:
  ```python
  # notifications/services.py (lines 101–106)
  try:
      if send_sms(mobile, message):
          return Notification.Channel.SMS, Notification.Status.SENT, attempts, mobile
  except Exception:
      logger.debug("SMS confirmation failed on attempt %s", attempts, exc_info=True)
  ```
  During review, we verified that this is **required by SRS `REL-04`** (*"If the SMS or email service fails, the main action (for example booking) shall still succeed. The system shall retry sending up to 3 times and show the message in the user's in-app inbox"*). Catching unexpected gateway exceptions prevents a third-party SMS/SMTP outage from rolling back a patient's confirmed appointment or doctor's leave, while `logger.debug(..., exc_info=True)` and `logger.exception(...)` preserve full stack traces in server logs instead of failing silently.

---

### Finding 6 — Security Scan (`Bandit CWE-259`) & Database Constraint Bugs Fixed in PR Reviews
- **Tools:** **Bandit (`bandit -r .`)** + **GitHub Pull Request Reviews (`PR #4`, `PR #6`)**.
- **What Was Detected:**
  1. **Bandit Scan:** Across **`4,783` lines of production application code**, Bandit reported **`0` security issues** (`0 High`, `0 Medium`, `0 Low`) — confirming that OTP generation uses Python's cryptographic `secrets` module rather than `random`, `SECRET_KEY` is loaded via `django-environ` rather than hardcoded in `config/settings.py`, and all queries use Django's parameterized ORM (`SEC-07`). When scanning all **`9,194` lines including tests**, Bandit flagged `73` Low-severity `B105`/`B106` (`hardcoded_password_funcarg`) notices, **100% of which were synthetic test passwords** (such as `"Strong-pass-123"` and `"Temp-pass-4821"` in `accounts/tests.py` and `scheduling/tests.py`, required by `PRIV-04` synthetic test data rules).
  2. **PR Review Logic Catches (`PR #4` & `PR #6`):** Peer review caught that a `Patient` could reference `guardian=self` (fixed in **PR #4** via `CheckConstraint(check=~Q(id=F("guardian")), name="patient_cannot_be_own_guardian")`) and that cancelled appointments would block rebooking the same slot unless the unique constraint filtered only active statuses (fixed in **PR #6** via `UniqueConstraint(..., condition=Q(status__in=ACTIVE_STATUSES))`).



<div style='page-break-after: always;'></div>


# 5. Coding Standards and Guidelines

To satisfy SRS Maintainability Requirement **`MAIN-03`** (*"Code shall follow a written coding standard checked by a linter. Every public class and function shall have a documentation comment with coverage of at least 80%"*) and Constraint **`C-06`**, the ClinicQ team follows **PEP 8**, **Django Coding Style Conventions**, and **Google-Style Python Docstrings**, enforced automatically on every push and pull request by **Ruff** in GitHub Actions CI.

---

## 5.1 Naming Conventions (PEP 8)

All identifiers across ClinicQ follow standard PEP 8 casing rules so any team member can distinguish classes, functions, variables, and configuration constants immediately during code review:

| Construct | Convention | Real ClinicQ Examples |
| :--- | :--- | :--- |
| **Django Apps & Modules** | `lowercase_snake_case` | `accounts`, `scheduling`, `booking`, `queueing`, `patient_booking.py`, `live_views.py` |
| **Models, Forms & Views (Classes)** | `PascalCase` | `User`, `Patient`, `Doctor`, `Appointment`, `QueueEntry`, `DoctorProfileForm` |
| **Functions, Methods & Variables** | `snake_case` | `add_to_queue()`, `complete_consultation()`, `slot_windows()`, `must_change_password` |
| **Module-Level Constants** | `UPPER_SNAKE_CASE` | `MAX_SKIPS = 2`, `GRACE_MINUTES = 15`, `BOOKING_WINDOW_DAYS = 14`, `MAX_FAILED_LOGINS = 5` |
| **Internal Module Helpers** | `_leading_underscore` | `_authorized_queue_entry()`, `_deliver()`, `_estimate_text_for_state()` |

**Real Code Example (`queueing/models.py` & `queueing/services.py`):**
```python
# Constants in UPPER_SNAKE_CASE (queueing/models.py)
MAX_SKIPS = 2
ACTIVE_STATES = ["called", "in_consultation"]


# Model classes and TextChoices enums in PascalCase (queueing/models.py)
class QueueEntry(models.Model):
    class State(models.TextChoices):
        WAITING = "waiting", "Waiting"
        CALLED = "called", "Called"
        IN_CONSULTATION = "in_consultation", "In consultation"
        RECEPTION_TO_DECIDE = "reception_to_decide", "Reception to decide"
        COMPLETED = "completed", "Completed"
        REMOVED = "removed", "Removed"


# Functions and local variables in snake_case (queueing/services.py)
def next_token_number(doctor, queue_date):
    """Return the next token number for a doctor on a day (BR-14)."""
    highest = QueueEntry.objects.filter(doctor=doctor, queue_date=queue_date).aggregate(
        highest=Max("token_number")
    )["highest"]
    return (highest or 0) + 1
```

---

## 5.2 File and Django App Layout (Separation of Concerns — `MAIN-01`)

To satisfy **`MAIN-01`** (*keeping business rules separate from screens and database code*) and prevent Git merge conflicts across 4 developers, each of our 7 Django apps (`accounts`, `scheduling`, `booking`, `queueing`, `consultation`, `notifications`, `reports`) splits responsibilities into dedicated files:

- **`models.py`** — Database schema, field validators, and PostgreSQL integrity constraints (`UniqueConstraint`, `CheckConstraint`).
- **`services.py` / Domain Service Modules (`estimate.py`, `completion.py`, `checkin.py`, `leave.py`, `patient_booking.py`)** — Pure Python business logic enforcing `BR-01` through `BR-16`. Views never implement business calculations inline.
- **`forms.py` / `profile_forms.py` / `reception_forms.py`** — Input validation and widget formatting.
- **`views.py` / `profile_views.py` / `live_views.py`** — Thin HTTP controllers handling authentication (`@role_required`, `@patient_required`), calling service functions, and rendering templates.
- **`urls.py`** — App-namespaced URL patterns (`app_name = "scheduling"`, `app_name = "queueing"`).
- **`tests.py` & `test_<feature>.py`** — Feature-scoped unit and integration test suites (`test_estimate.py`, `test_completion.py`, `test_live.py`, `test_profiles.py`).

**Real Code Example — Thin View Delegating to Service Layer (`queueing/live_views.py`):**
```python
@patient_required
def live_status(request, appointment_id):
    """Show the patient's token, queue position and live waiting estimate (QUE-04)."""
    entry = _authorized_queue_entry(request, appointment_id)
    if entry is None:
        return render(request, "accounts/forbidden.html", status=403)
    status = build_live_queue_status(entry)
    return render(
        request,
        "queueing/reception/live_status.html",
        {"entry": entry, "status": status},
    )
```

---

## 5.3 Module, Class, and Function Docstrings (`MAIN-03` Traceability)

Every module, model, form, view, and service function includes a triple-quoted **Google-style docstring** (`"""..."""`) that:
1. Summarizes what the object does in plain English on the first line.
2. Explicitly cites the **SRS Story ID** (e.g., `QUE-08`, `SCH-02`, `BKG-03`) and **Business Rule / NFR ID** (e.g., `BR-10`, `REL-02`, `SEC-04`) for bidirectional traceability.
3. Documents `Args:`, `Returns:`, `Raises:`, and model `Attributes:` so Sphinx `autodoc` + `napoleon` can generate API pages automatically.

**Real Code Example (`booking/patient_booking.py`):**
```python
def book_online_appointment(
    guardian_patient,
    target_patient_id,
    doctor,
    slot_start,
    booked_by,
    reason="",
    now=None,
):
    """Book an online appointment for a patient or their dependent (BKG-03).

    Enforces BR-01 (one active booking per slot), BR-03 (14-day window and
    30-minute lead time), REL-02 (atomic database uniqueness), and SEC-02
    (patient may only book for themselves or their own dependents).

    Args:
        guardian_patient: The logged-in Patient profile.
        target_patient_id: Primary key of the Patient receiving care.
        doctor: The active Doctor being booked.
        slot_start: Timezone-aware start datetime of the chosen slot.
        booked_by: The logged-in patient User account.
        reason: Optional visit reason.
        now: Optional current datetime for deterministic tests.

    Returns:
        Appointment: The newly created online Appointment.

    Raises:
        ValidationError: If the target patient does not belong to this family,
            the slot is no longer free, or someone else booked it first.
    """
```

---

## 5.4 Inline Comments, Plain-Language Errors (`USAB-06`), and Database Constraints (`REL-02`)

1. **Inline Comments Explain *Why*, Not *What*:** Comments state the exact SRS rule or edge case rather than restating obvious Python syntax.
2. **Plain-Language Validation Errors (`USAB-06`):** Every error message states what went wrong and what the user should do next without technical jargon or stack codes.
3. **Database-Enforced Invariants (`REL-02`):** Critical invariants (slot uniqueness, token uniqueness, max 2 skips, non-self guardianship) are written as PostgreSQL `UniqueConstraint` and `CheckConstraint` rules in `class Meta`.

**Real Code Example (`booking/models.py`):**
```python
# BR-01: only these statuses occupy a slot.
ACTIVE_STATUSES = ["booked", "checked_in", "in_consultation"]
```
```python
    class Meta:
        ordering = ["slot_start"]
        constraints = [
            models.UniqueConstraint(
                fields=["doctor", "slot_start"],
                condition=Q(status__in=ACTIVE_STATUSES),
                name="uniq_active_slot_per_doctor",
                violation_error_message=(
                    "This doctor already has an active appointment at this time. "
                    "A time slot can hold only one appointment. "
                    "Choose a different time or a different doctor, "
                    "or cancel the existing appointment first."
                ),
            ),
        ]
```

---

## 5.5 Import Ordering, Line Formatting, and Automated Enforcement (`Ruff`)

ClinicQ enforces formatting and lint rules via **`pyproject.toml`** and `.github/workflows/ci.yml`:
- **Line Length:** Maximum **100 characters** per line (4-space indentation, UTF-8 encoding, no tabs).
- **Import Sorting (`I` / isort):** Grouped into (1) Python standard library, (2) third-party / Django packages, and (3) local ClinicQ apps, separated by one blank line.
- **Enabled Rule Sets:** `E` & `W` (PEP 8 pycodestyle), `F` (Pyflakes unused imports/variables), `I` (import sorting), and `D` (pydocstyle Google convention, ignoring `D100`/`D104`/`D105`/`D106` only on boilerplate `__init__.py`, magic methods, and nested `Meta` classes).

**Real Configuration (`pyproject.toml`):**
```toml
[tool.ruff]
line-length = 100
target-version = "py312"
exclude = ["*/migrations/*"]

[tool.ruff.lint]
select = ["E", "W", "F", "I", "D"]
ignore = ["D100", "D104", "D105", "D106"]

[tool.ruff.lint.pydocstyle]
convention = "google"
```



<div style='page-break-after: always;'></div>


Trial


<div style='page-break-after: always;'></div>


# ClinicQ: Clinic Appointment and Live Queue System

**Course:** CSE 451 Software Engineering, Independent University, Bangladesh
**Instructor:** Dr. Md. Mushfique Anwar
**Repository:** https://github.com/Arafat77-alt/ClinicQ
**Final submission deadline:** Saturday, 28 November 2026

ClinicQ is a web application for a multi-doctor clinic. Patients find a doctor, book a slot and follow
their place in the live queue. Receptionists book by phone, check patients in, register walk-ins and
handle emergencies. Doctors set their hours, call the next patient and record visit notes. The
administrator manages staff and doctors. It is built with Python 3.12, Django 5.0 and PostgreSQL 16, and
runs in Docker Compose.

## Team

| Member | Student ID | GitHub | Report sections |
|---|---|---|---|
| Shibly Arafat Chowdhury (A) | 2211452 | [@Arafat77-alt](https://github.com/Arafat77-alt) | 4, 10, 11 and final assembly |
| Muhtasim Haque Munim (B) | 2321118 | [@munim456](https://github.com/munim456) | 7, 8, 12 and end-to-end demo |
| Mozammel Rahman Fahim (C) | 2321341 | [@RahmanFahim](https://github.com/RahmanFahim) | 1, 2, 3 and Wiki structure |
| Sakif Ishmam (D) | 2220681 | [@Ishmam2222](https://github.com/Ishmam2222) | 5, 6, 9 and static analysis |

## Final report sections

Each section is written once, on its own page below, and then assembled into the final PDF.

| # | Page | Owner | Status |
|---|---|---|---|
| 1 | [Software Requirements Specification (SRS)](01-Software-Requirements-Specification) | Fahim (C) | In review |
| 2 | [Software Design Specification (SDS)](02-Software-Design-Specification) | Fahim (C) | In review |
| 3 | [Trello and Discord Evidence](03-Trello-and-Discord-Evidence) | Fahim (C) | Screenshots pending |
| 4 | [Architectural Pattern](04-Architectural-Pattern) | Arafat (A) | Not started |
| 5 | [Coding Standards](05-Coding-Standards) | Ishmam (D) | Not started |
| 6 | [Source Code Documentation Tool](06-Source-Code-Documentation-Tool) | Ishmam (D) | Not started |
| 7 | [UI Design](07-UI-Design) | Munim (B) | Not started |
| 8 | [Nielsen's Heuristics Evaluation](08-Nielsen-Heuristics-Evaluation) | Munim (B) | Not started |
| 9 | [Code Review Tools and Findings](09-Code-Review-Tools-and-Findings) | Ishmam (D) | Not started |
| 10 | [Git Evidence](10-Git-Evidence) | Arafat (A) | Not started |
| 11 | [Unit Testing](11-Unit-Testing) | Arafat (A) | Not started |
| 12 | [Individual Contributions](12-Individual-Contributions) | Munim (B) compiles | Not started |

**Testing evidence:** [Acceptance Test Log](Acceptance-Test-Log), the results of peer cross-testing against
the SRS Given / When / Then criteria. Sections 11 and 12 use it as evidence.

*Owners: update the Status column when your page changes. Allowed values: Not started, In progress,
In review, Done.*

## Ground rules for the final week (from 24 November)

1. **Feature freeze.** No new features. Only bug fixes found during cross-testing, and documentation.
2. **Single source of truth.** Write each section here on the Wiki first; the PDF is assembled from these pages.
3. **No invented evidence.** Every screenshot, pull request number, test result and date must come from our
   real repository, Trello board, Discord server and running application.

## Key documents

- SRS v1.1 (PDF): [`docs/SRS/ClinicQ_SRS.pdf`](https://github.com/Arafat77-alt/ClinicQ/blob/main/docs/SRS/ClinicQ_SRS.pdf). Version 1.2 changes are on [page 1](01-Software-Requirements-Specification).
- SDS v1.0 (PDF): [`docs/SDS/ClinicQ-SDS.pdf`](https://github.com/Arafat77-alt/ClinicQ/blob/main/docs/SDS/ClinicQ-SDS.pdf). The expanded version is on [page 2](02-Software-Design-Specification).
- Source code documentation (Sphinx): `docs/`, built with `sphinx-build -b html docs docs/_build/html`.

## Run ClinicQ locally

```
git clone https://github.com/Arafat77-alt/ClinicQ.git
cd ClinicQ
cp .env.example .env            # PowerShell: Copy-Item .env.example .env
docker compose up --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py test
```

Open http://127.0.0.1:8000 (use 127.0.0.1, not localhost).



<div style='page-break-after: always;'></div>


# 6. Source Code Documentation Tool

To satisfy SRS Requirement **`MAIN-03`** (*automated source code documentation with $\ge 80\%$ public class and function docstring coverage*), ClinicQ uses **Sphinx** with the **Read the Docs (`sphinx_rtd_theme`)** HTML theme. Sphinx is configured in the repository's `docs/` directory (merged in **PR #33**) and extracts documentation directly from our Django models, views, forms, and service modules.

---

## 6.1 Installation and Setup Instructions

### 1. Installing Sphinx and the Read-the-Docs Theme
Inside the project environment (or Docker container), install Sphinx and `sphinx-rtd-theme`:
```bash
pip install sphinx sphinx-rtd-theme
```

### 2. Sphinx & Django Configuration (`docs/conf.py`)
Because ClinicQ is a Django 5.0 project, Sphinx must initialize Django (`django.setup()`) before `autodoc` imports models and views. Below is our actual `docs/conf.py` from the repository:

```python
# docs/conf.py
import os
import sys

import django

sys.path.insert(0, os.path.abspath(".."))
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
os.environ.setdefault("SECRET_KEY", "sphinx-docs-build-key")
os.environ.setdefault("DEBUG", "True")
os.environ.setdefault("DATABASE_URL", "sqlite:///db.sqlite3")
django.setup()

project = "ClinicQ"
copyright = "2026, Arafat, Munim, Fahim, Ishmam"
author = "Arafat, Munim, Fahim, Ishmam"
release = "1.0"

extensions = [
    "sphinx.ext.autodoc",
    "sphinx.ext.napoleon",
    "sphinx.ext.viewcode",
]

templates_path = ["_templates"]
exclude_patterns = ["_build", "Thumbs.db", ".DS_Store"]
html_theme = "sphinx_rtd_theme"
html_static_path = ["_static"]
```

Key extensions enabled:
- **`sphinx.ext.autodoc`** — Imports all 7 ClinicQ apps (`accounts`, `booking`, `consultation`, `notifications`, `queueing`, `reports`, `scheduling`) defined in `docs/api/*.rst` and extracts class, method, and function signatures.
- **`sphinx.ext.napoleon`** — Parses **Google-style** docstring sections (`Args:`, `Returns:`, `Raises:`, `Attributes:`) into structured HTML parameter tables.
- **`sphinx.ext.viewcode`** — Adds clickable **`[source]`** links beside every documented class and function, rendering syntax-highlighted source pages under `_modules/`.

### 3. Building the HTML Documentation
From the repository root (locally or inside Docker):
```bash
# Inside Docker:
docker compose exec web sphinx-build -b html docs docs/_build/html

# Or locally with Python 3.12:
sphinx-build -b html docs docs/_build/html
```
The generated static site is written to `docs/_build/html/index.html` and can be opened directly in Google Chrome.

---

## 6.2 Documentation Format and Conventions

Every public module, model, view, and service function in ClinicQ follows the **Google Python Style Guide** docstring convention:
1. **Imperative one-line summary** stating the responsibility of the function or class.
2. **SRS Traceability tags** naming the User Story ID (`QUE-08`, `AUTH-01`, `SCH-01`) and Business Rule / Non-Functional Requirement ID (`BR-10`, `BR-12`, `SEC-04`).
3. **`Args:` / `Attributes:`** listing every input parameter or model field in plain language.
4. **`Returns:`** specifying the returned value or data structure.
5. **`Raises:`** documenting `ValidationError` conditions and plain-language `USAB-06` refusal cases.

---

## 6.3 Sample Source Code with Documentation Comments

Below is a real service function from **`queueing/completion.py`** (merged in **PR #27**) demonstrating our Google-style docstring format:

```python
# queueing/completion.py
def complete_consultation(entry, now=None):
    """Finish a doctor's active consultation and record its duration (QUE-08).

    Marks the queue entry as Completed, records completed_at (setting
    started_at from called_at or now if not already set), and updates the
    linked appointment status to Completed.

    Args:
        entry: The active QueueEntry (state Called or In consultation).
        now: Optional timezone-aware completion time. Defaults to current time.

    Returns:
        The consultation duration in minutes as a non-negative float.

    Raises:
        ValidationError: With a plain-language message if the patient is not
            currently called or in consultation.
    """
    if entry.state not in ACTIVE_STATES:
        raise ValidationError(
            "Only a patient who has been called or is in consultation can be "
            "marked as completed. Call the patient first."
        )
    current_time = now or timezone.now()
    with transaction.atomic():
        if entry.started_at is None:
            entry.started_at = entry.called_at or current_time
        entry.completed_at = current_time
        entry.state = QueueEntry.State.COMPLETED
        entry.save(update_fields=["started_at", "completed_at", "state"])

        appointment = entry.appointment
        appointment.status = Appointment.Status.COMPLETED
        appointment.save(update_fields=["status", "updated_at"])

    return consultation_duration_minutes(entry)
```

---

## 6.4 Generated Documentation Output (Screenshots)

*(Upload the 4 PNG screenshots from `Screenshots_for_Wiki\` here on the GitHub Wiki page:)*

1. **Sphinx Documentation Home Page (`docs/_build/html/index.html`):**  
   *Shows the main table of contents, search bar, and module index generated with `sphinx_rtd_theme`.*  
   `[Upload Screenshot: 1_sphinx_home_index.png]`

2. **Application Package & Module Index (`docs/_build/html/api/modules.html`):**  
   *Displays all 7 ClinicQ Django packages (`accounts`, `booking`, `consultation`, `notifications`, `queueing`, `reports`, `scheduling`) and their submodules.*  
   `[Upload Screenshot: 2_sphinx_api_modules.png]`

3. **Rendered Service API Documentation (`docs/_build/html/api/accounts.services.html`):**  
   *Shows how `autodoc` and `napoleon` render `Parameters`, `Returns`, `Return type`, SRS Story/Requirement tags (`AUTH-01`, `SEC-04`), and `[source]` links.*  
   `[Upload Screenshot: 3_sphinx_accounts_services.png]`

4. **Syntax-Highlighted Source Code View (`docs/_build/html/_modules/queueing/completion.html`):**  
   *Generated by `sphinx.ext.viewcode` when clicking `[source]` on `complete_consultation` (`QUE-08`, `BR-10`), with `[docs]` back-links.*  
   `[Upload Screenshot: 4_sphinx_source_viewcode.png]`



<div style='page-break-after: always;'></div>


# System Overview

## 1. Introduction

ClinicQ (Clinic Appointment and Live Queue System) is a proposed web-based system designed to support appointment scheduling and live queue management in clinics. It aims to simplify appointment handling, improve queue visibility and support coordination among patients, receptionists, doctors and clinic administrators.

## 2. Problem Statement

Traditional clinic appointment and queue management can involve manual booking, limited visibility into patient waiting order, and additional work for receptionists. Patients may find it difficult to track their queue status, while clinic staff need to coordinate appointments, walk-in patients and consultations.

ClinicQ is intended to address these challenges by providing a centralized system for appointment management and queue tracking.

## 3. Project Objectives

- Simplify patient appointment booking and management.
- Allow patients to check in and view live queue information.
- Support receptionists in handling assisted bookings and walk-in patients.
- Help doctors manage their schedules, consultations and visit records.
- Provide clinic administrators with staff management, clinic-rule configuration and reporting capabilities.

## 4. System Scope

The proposed system covers:

- Patient registration and profile management.
- Doctor search and appointment booking.
- Appointment cancellation and rescheduling.
- Patient check-in and queue status tracking.
- Receptionist-assisted booking and walk-in registration.
- Queue management by clinic staff.
- Doctor availability and leave management.
- Consultation notes and prescription recording.
- Administrative management and reports.

The exact functions and restrictions are defined in the project's Software Requirements Specification (SRS).

## 5. System Users and Responsibilities

### Patient
Searches for doctors, books appointments, manages eligible appointments, checks in, views queue status and accesses visit history.

### Receptionist
Handles phone-based bookings, walk-in patients, check-in, queue operations and other front desk activities.

### Doctor
Manages consultation activities, views relevant patient history and records visit notes and prescriptions.

### Clinic Administrator
Manages staff accounts, doctor information, clinic rules, reports and audit-related activities.

## 6. Expected Benefits

- More organized appointment handling.
- Better visibility of patient queue status.
- Improved coordination between receptionists and doctors.
- Support for both scheduled appointments and walk-in patients.
- Centralized access to relevant clinic-management information.

## 7. Related Documentation

- **Software Requirements Specification (SRS):** Defines detailed requirements, user stories, actors, and business rules.
- **Software Design Specification (SDS):** Describes the proposed system design, use cases, state diagrams, and data flow.


<div style='page-break-after: always;'></div>



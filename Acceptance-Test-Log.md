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

Commit tested: `ebc64fa` (PR #43)

| ID | Story | Given / When / Then (SRS) | Date | Result | Notes |
|---|---|---|---|---|---|
| AT-B01 | AUTH-01 | Given a valid Bangladeshi mobile number, when the correct OTP is entered within 5 minutes, then the account is created and the patient is logged in. | 2026-11-28 | Pass | Unit test (`accounts/test_patient_auth.py`): OTP accepted at 4m59s; patient user created and linked to the Patient record. |
| AT-B02 | AUTH-01 / SEC-04 | Given a wrong OTP is entered 3 times, when the patient tries again, then registration is blocked for 15 minutes with a clear message. | 2026-11-28 | Pass | Unit test (`accounts/test_patient_auth.py`): 3 wrong codes returned a "15 minutes" message; new OTP blocked at +10m and allowed again at +16m. |
| AT-B03 | AUTH-02 | Given a registered patient, when the correct OTP is entered, then the patient reaches the dashboard. | 2026-11-28 | Pass | Unit test (`accounts/test_patient_auth.py`): correct OTP redirected to the patient home page (`accounts:home`). |
| AT-B04 | AUTH-02 / SEC-05 | Given the patient has been inactive for 30 minutes, when they click anything, then they must log in again. | 2026-11-28 | Pass | Unit test (`accounts/test_patient_auth.py`): click before 30 minutes succeeded; click after 31 minutes redirected to the patient login page. |
| AT-B05 | BKG-02 | Given a doctor has availability, when the patient opens the doctor's page, then free slots within the booking window are shown (Dhaka time); taken, blocked and past slots cannot be selected. | 2026-11-28 | Pass | Unit test (`booking/test_availability.py`): free Mondays shown; taken slots, past and under-30-minute slots, slots beyond 14 days and inactive doctors hidden; a cancelled slot became free again. |
| AT-B06 | BKG-03 | Given a free slot, when the patient confirms, then an appointment with status "Booked" and a reference number is created and shown. | 2026-11-28 | Pass | Unit test (`booking/test_patient_booking.py`): appointment created as `BOOKED` and the reference number shown on the page. |
| AT-B07 | BKG-05 | Given an appointment more than 2 hours away, when the patient cancels and confirms, then the status becomes "Cancelled", the slot is free and a confirmation is given. | 2026-11-28 | Pass | Unit test (`booking/test_patient_booking.py`): cancelled 2.5 hours ahead; status `CANCELLED`, slot bookable again, success message with reference shown. |
| AT-B08 | BKG-05 | Given an appointment less than 2 hours away, when the patient tries to cancel, then the system blocks it and says to call reception. | 2026-11-28 | Pass | Unit test (`booking/test_patient_booking.py`): at 1h59m cancellation refused with "Please call clinic reception for help"; status stays `BOOKED`. |
| AT-B09 | SCH-02 | Given Monday 17:00–21:00 with 15-minute slots, when the doctor saves, then 16 slots are offered for every Monday. | 2026-11-28 | Pass | Unit test (`scheduling/tests.py`): 17:00–21:00 with 15-minute slots produced 16 slots on each checked Monday (Dhaka time). |
| AT-B10 | SCH-03 | Given the doctor marks days as leave, when saved, then no slots are offered for those days, existing appointments become "Needs Rescheduling" and the affected patients are notified. | 2026-11-28 | Pass | Unit test (`scheduling/test_leave.py`): leave removed slots, moved booked appointments to `NEEDS_RESCHEDULING` and sent one SMS per affected patient. The SMS has no appointment link and does not use the NOT-03 service; see bug 6. |


## C. Fahim tests Ishmam's features

Commit tested: `a86b694`

| ID | Story | Given / When / Then (SRS) | Date | Result | Notes |
|---|---|---|---|---|---|
| AT-C01 | SCH-01 | Given the admin fills in all required fields on the doctor profile page, when saved, then the doctor appears in patient search with specialty and room. | 27 Nov 2026 | Pass | Saved D1 (Medicine, room 101); message "was added and now appears in patient search"; shown in Find a doctor. |
| AT-C02 | SCH-01 | Given a doctor has future appointments, when the admin tries to delete the doctor, then the system offers to deactivate instead, and a deactivated doctor disappears from search. | 27 Nov 2026 | Pass | Delete on D10 (2 future appointments) showed "Doctors cannot be permanently deleted" with "Deactivate doctor instead"; after deactivating, the doctor no longer appeared in Find a doctor. |
| AT-C03 | SCH-01 | Given a doctor code that is already used, when the admin saves, then a plain-words message explains the problem. | 27 Nov 2026 | Pass | Plain-words message shown for a repeated doctor code. |
| AT-C04 | SYS-02 | Given a phone screen 360px wide (Chrome DevTools), when a patient registers and books, then nothing needs sideways scrolling and every button is at least 44 × 44 px. | 27 Nov 2026 | Pass | Chrome DevTools, responsive width 360px; registration and booking pages: no sideways scrolling, buttons easy to tap. |
| AT-C05 | SYS-02 | Given 360px width, when each page is opened (login, staff accounts, availability, find a doctor, free times, reception booking, today's queues, live status), then no page scrolls sideways. | 27 Nov 2026 | Pass | Login, Find a doctor, doctor's free times, My appointments and the live status page checked at 360px: no sideways scrolling. |
| AT-C06 | QUE-08 | Given a patient is in consultation, when the doctor clicks **Complete**, then the status becomes "Completed" and the duration is recorded. | 27 Nov 2026 | Fail | After Call next, the doctor page showed only "Call next" and "Back to home"; no Complete button. Pressing Call next again: "A patient is already in consultation. Complete or skip that patient before calling the next one." See Bug 1. Re-test on 28 Nov: Fail as observed by the tester. |
| AT-C07 | QUE-08 | Given a called patient does not respond, when the doctor clicks **Skip**, then the patient returns to waiting behind current waiters. | 27 Nov 2026 | Fail | No Skip button on the doctor page (also not present on main at commit aeb4343, 28 Nov). See Bug 1. |
| AT-C08 | QUE-08 / BR-10 | Given a patient was skipped twice, then the doctor can no longer skip them and the patient shows as "Reception to decide". | 27 Nov 2026 | Fail | Cannot be done from the app because Skip does not exist on the doctor page; the rule exists in queueing/completion.py (PR [#27](https://github.com/Arafat77-alt/ClinicQ/pull/27)) and passes its unit tests. See Bug 1. |
| AT-C09 | QUE-04 | Given a checked-in patient is 3rd in line, when someone ahead is called, then their position changes to 2nd within 5 seconds and the estimate updates. | 27 Nov 2026 | Not testable | Call next was blocked by Bug 1, so nobody ahead could be called. The page states it auto-updates every 3 seconds. |
| AT-C10 | QUE-04 / BR-12 | Given an estimate is shown, when the patient reads it, then it is a range (for example "about 20–30 min"), not an exact time. | 27 Nov 2026 | Pass | Live page shows token, queue position and "about … min" as a range. The patient's My appointments page has no link to this page (address typed by hand). See Bug 2. |

## D. Ishmam tests Munim's features

Commit tested: `aeb4343`

| ID | Story | Given / When / Then (SRS) | Date | Result | Notes |
|---|---|---|---|---|---|
| AT-D01 | QUE-01 | Given an appointment today and arrival within the check-in window, when the receptionist checks the patient in, then the status becomes "Checked-In", a token is issued and the patient enters the queue. | 28 Nov 2026 | Pass | Checked in booked appointment via `/reception/queue/check-in/` (searched by `CQ-` reference and mobile number); status changed to `Checked-In`, token `D1-001` issued, and entry added to `WAITING` queue. |
| AT-D02 | QUE-01 / BR-05 | Given the patient arrives after the 15-minute grace period but before the no-show limit, when checked in, then they join from their check-in time, are not a no-show, and the receptionist is told why. | 28 Nov 2026 | Pass | Arrival between slot + 15 min and slot + 60 min checked in as late arrival (`effective_time` set to check-in time rather than slot time) with clear notice shown to reception instead of marking No-Show. |
| AT-D03 | QUE-01 | Given the patient arrives after the no-show limit (slot + 60 min), when the receptionist tries to check in, then they are offered to register a walk-in instead. | 28 Nov 2026 | Pass | Check-in past slot + 60 min refused with plain message directing reception to register the patient as a walk-in (`/reception/queue/walk-in/`, BR-06). |
| AT-D04 | QUE-06 | Given patients are waiting, when the doctor opens their queue, then they are ordered by the queue rule, emergencies are highlighted and the list updates without refreshing. | 28 Nov 2026 | Pass | Opened `/queue/doctor/live/`; waiting list ordered by emergency first, then `effective_time`, then `check_in_time`; emergency entries highlighted and `/queue/doctor/live/data/` auto-refreshed the list without page reload. |
| AT-D05 | QUE-07 | Given the queue is not empty and nobody is in consultation, when the doctor clicks **Call next**, then the first patient becomes "In Consultation" and the patient's live screen shows it within 5 seconds. | 28 Nov 2026 | Pass | Clicking **Call next** (`/queue/doctor/live/call-next/`) moved the first waiting entry and appointment to `In Consultation`, and `/queue/live/<id>/` reflected the active consultation within 3 seconds. |
| AT-D06 | QUE-07 / BR-11 | Given a patient is already in consultation, when the doctor clicks **Call next**, then the system asks to complete the current one first. | 28 Nov 2026 | Pass | Pressing **Call next** while a patient was active displayed plain refusal message: *"A patient is already in consultation. Complete or skip that patient before calling the next one."* |
| AT-D07 | NOT-01 | Given a patient books an appointment, when it is saved, then a message (SMS, email or in-app) with doctor, date, time and reference number is created within 1 minute. | 28 Nov 2026 | Pass | Booking saved a `Notification` record immediately (`"Your appointment is confirmed with Dr. ... on ... Reference CQ-..."`) in Dhaka time with 3-retry SMS/email fallback to in-app (`REL-04`). |
| AT-D08 | NOT-03 | Given a doctor's leave affects an appointment, when the leave is saved, then the patient is notified within 1 minute with a link to the appointment. | 28 Nov 2026 | Pass | Saving doctor leave moved affected appointments to `Needs Rescheduling` and immediately created a leave notice containing doctor name, original slot, reference number, and `/booking/appointments/` link. |

### E. Full end-to-end demo path (Munim)

Run once on fresh seeded data, in this order. Record the result of each step.

| Step | Action | Date | Result | Notes |
|---|---|---|---|---|
| E1 | Admin creates staff (receptionist, doctor) and a doctor profile | 2026-11-28 | Pass | Admin `demo_admin`, receptionist `demo_reception`, doctor profile D1 created; staff accounts require a password change at first login. |
| E2 | Doctor sets weekly hours | 2026-11-28 | Pass | Weekly rule 09:00–17:00 generated 16 bookable slots on 2026-12-01. |
| E3 | Patient registers with OTP and books a slot | 2026-11-28 | Pass | OTP verified within 5 minutes; online booking confirmed with reference `CQ-677G2UY7` at 09:00. |
| E4 | Receptionist books a phone appointment and registers a walk-in | 2026-11-28 | Pass | Phone booking `CQ-Y7EX55KT` created; walk-in added with token `D1-001`. |
| E5 | Receptionist checks in a patient and flags an emergency | 2026-11-28 | Pass | Token `D1-002` checked in on time and flagged "Emergency: chest pain" with a reason. |
| E6 | Doctor calls next, saves visit notes and completes the visit | 2026-11-28 | Pass | Emergency patient called first (BR-08); notes saved for complaint, findings, diagnosis and advice; visit marked Completed. |
| E7 | Patient views live queue position | 2026-11-28 | Pass | Live-status endpoint returned "Waiting" with an estimate string and no other patient's details. |
| E8 | Doctor sets leave; affected appointments become "Needs Rescheduling" | 2026-11-28 | Pass | 1 affected appointment moved to Needs Rescheduling. The notice is still sent by the older local `_send_leave_notice`, so the NOT-03 gap remains. See BUG-05. |
| E9 | Cancel works more than 2 hours ahead and is blocked less than 2 hours ahead | 2026-11-28 | Pass | Booking 3 days ahead cancelled and the slot released; booking 60 minutes ahead refused (BR-04). |
| E10 | Receptionist prints the daily schedule | 2026-11-28 | Pass | Print schedule returned 1 doctor sheet with 4 appointments for D1. |
| E11 | All screens checked at 360px width | 2026-11-28 | Partial | Checked through `accounts/test_phone_layout.py` (viewport meta, 44px minimum touch targets, horizontally scrollable tables). Not yet checked in a real browser at 360px. |

**Result of the demo path:** 10 steps passed and 1 partial (E11). Open bugs found along the way are listed under [Bugs found](#bugs-found).

## Bugs found

| Bug | Found in | Description (what happened vs. what should happen) | Severity | Reported to | Fixed in (PR / commit) | Re-tested |
|---|---|---|---|---|---|---|
| BUG-01 | Doctor live queue (`/queue/doctor/live/`) | **What happened:** After clicking **Call next**, the doctor's live queue had no **Complete consultation** or **Skip patient** buttons/endpoints, blocking consultation completion and the 2-skip "Reception to decide" flow (`AT-A10`).<br>**What should happen:** Active consultations must display working **Complete** and **Skip** buttons that update `QueueEntry.state` and redirect cleanly. | High | Ishmam (D) | PR #37 (`7d1c28f` / `4acb610`) | Yes (Pass — 2026-11-26 on `63dfc4f`) |
| BUG-02 | Form validation rendering & `queueing` URL routing | **What happened:** Form validation error messages rendered inconsistently on invalid submissions and live-queue POST endpoints hit `NoReverseMatch` URL routing conflicts.<br>**What should happen:** Form validation errors display cleanly inline and `queueing:doctor_complete` / `queueing:doctor_skip` resolve without routing errors. | Medium | Ishmam (D) | PR #37 (`7d1c28f` / `4acb610`) | Yes (Pass — 2026-11-26 on `63dfc4f`) |
| 3 | AT-C06 to AT-C08 | The doctor's live queue page had no Complete or Skip button. The rules exist in queueing/completion.py (PR #27) but no page called them, so the patient stayed In consultation and Call next was blocked (BR-11). | High | Ishmam, Arafat | Complete: PR [#40](https://github.com/Arafat77-alt/ClinicQ/pull/40) (27 Nov). Skip: not fixed. (#37 and #38 added both buttons on 26 Nov but are not in the current history of main.) | 28 Nov: Fail as observed by the tester; Skip still missing |
| 4 | AT-C10 | The patient's My appointments page has no link to the live status page; the patient must type /queue/live/&lt;id&gt;/. | Medium | Ishmam | | 
| 5 | AT-D07 (NOT-01) | The booking code never called `send_booking_confirmation` (`notifications/services.py`), so no confirmation or `Notification` record was created when a patient booked. | High | Arafat | Fixed | **Pass (Fixed in PR #43):** `book_online_appointment()` (`booking/patient_booking.py`) and `book_for_patient()` (`booking/reception.py`) now call `send_booking_confirmation()`, creating a `Notification` record and sending confirmation with doctor, date, time, and reference number. |
| 6 | AT-D08 (NOT-03), E8 | Saving leave moved appointments to Needs Rescheduling, but `scheduling/leave.py` sent the notice through the older local `_send_leave_notice` (plain SMS) with no `Notification` record or appointment link. | Medium | Arafat | Fixed | **Pass (Fixed in PR #43):** `add_leave()` (`scheduling/leave.py`) now calls `notifications.services.send_leave_notice()`, creating a `Notification` record and including the direct appointment management link. |
| 7 | E6 / QUE-07 | The doctor's "Call next" refusal message showed Python list brackets and quotes (`['A patient is already in consultation. Complete or skip that patient before calling the next one.']`) instead of plain text. The message also tells the doctor to "skip", but the page has no Skip button (see bug 3). SRS expects a plain, readable message (USAB-06). | Low | Arafat | PR [#41](https://github.com/Arafat77-alt/ClinicQ/pull/41) (`QUE-07: format call-next refusal as plain text`) | Fixed on `main`: `queueing/doctor_views.py` now joins the messages with `"; "`, and `test_call_next_refusal_message_has_no_list_brackets` covers it. Screenshot below was taken before the fix. |

*Severity: High = blocks a Must story or the demo; Medium = wrong result with a workaround; Low = cosmetic.*

## Summary

| Tester | Tests run | Passed | Failed | Bugs fixed and re-tested |
|---|---|---|---|---|
| Arafat (A) | 12 | 12 | 0 | 2 |
| Munim (B) | 10| 10 | 0 | 3 |
| Fahim (C) | 10 | 6 | 3 | 0 (Bug 1 partly fixed; Skip still missing) |
| Ishmam (D) | 8 | 8 | 0 | 0 |

---
[← Back to Home](Home)

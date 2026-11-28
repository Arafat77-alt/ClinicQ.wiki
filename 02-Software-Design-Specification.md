# 2. Software Design Specification (SDS)

**Owner:** Fahim (C)  
**Status:** Done  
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
| Waiting-Room Display | External system | Shows "now serving" tokens without names (QUE-11, #36) | Public page `/queue/display/` |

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
| UC-17 | Complete or Skip Consultation | Doctor | QUE-08 | Complete implemented; Skip not on the page yet | #27, #40 |
| UC-18 | Record Visit Notes and Prescription | Doctor | VIS-01, VIS-03 | Notes implemented; prescription not built | #26 |
| UC-19 | View Patient History | Doctor | VIS-02 | Partial | #26 |
| UC-20 | Manage Staff Accounts | Clinic Administrator | AUTH-05, AUTH-06 | Implemented | #7, #9 |
| UC-21 | Manage Doctors and Clinic Rules | Clinic Administrator | SCH-01, SCH-04, SCH-05 | Doctors implemented; clinic rules not built | #20 |
| UC-22 | View Reports and Audit Log | Clinic Administrator | ADM-01–03, AUTH-07 | Designed, not built | — |
| UC-23 | Process Data Requests | Clinic Administrator | SYS-05 | Designed, not built | — |
| UC-24 | Send Notification | Notification Service | NOT-01, NOT-03 | Implemented (console and in-app) | #8, #31, #32 |
| UC-25 | Show Queue on Waiting-Room Display | Waiting-Room Display | QUE-11 | Implemented | #36 |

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
- **Status:** Business rules and tests implemented in `queueing/completion.py` (#27). **Found in acceptance testing (27 Nov 2026, AT-C06 to AT-C08):** the doctor's page had no Complete or Skip button. **Complete** was added by PR #40 (`queueing/doctor_views.py`, `complete_current`; button on the live queue page). **Skip** is still not offered on the doctor's page, so the skip rules can only be exercised by the unit tests.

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
- **Status:** Doctors implemented (#20, templates in `25998df`). Clinic rules (SCH-04) and closed days (SCH-05) not built.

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
- **Actors:** Waiting-Room Display (a public screen in the clinic).
- **Stories / rules:** QUE-11, PRIV-03, COMP-03.
- **Preconditions:** None; the page is public and needs no login.
- **Trigger:** The display opens `/queue/display/`.
- **Main success scenario:** 1. For each doctor, the page shows the token now being served and the waiting tokens.
  2. It asks the server for fresh data at a regular interval (`/queue/display/data/`). 3. Only tokens and doctors are
  shown, **never patient names** (PRIV-03).
- **Status:** Implemented (#36, `queueing/display.py`, tests in `queueing/test_public_display.py`). Announcing the token
  aloud (QUE-15) is not built.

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
| ClinicQ → Waiting-Room Display | Tokens only, no names | UC-25 |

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

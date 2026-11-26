# 11. Unit Testing

**Owner:** Arafat (A)  
**Status:** Done

> This page is a placeholder created with the Wiki structure. The owner replaces this box with the section content.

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

(images/unit-test-coverage.png)`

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

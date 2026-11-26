# 4. Architectural Pattern

**Owner:** Arafat (A)  
**Status:** Done

> This page is a placeholder created with the Wiki structure. The owner replaces this box with the section content.

## What this page must contain

- [ ] Explain ClinicQ's Django MVT (MVC) + Service Layer pattern.
- [ ] Directory tree of the apps: accounts, scheduling, booking, queueing, consultation, notifications, reports.
- [ ] Trace one complete real request: URL → View → Service function → Model → Template.
- [ ] Link to the short architecture overview in [SDS §2.6](02-Software-Design-Specification#26-architecture) so the two do not repeat each other.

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

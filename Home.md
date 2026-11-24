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

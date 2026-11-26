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
  2. Reconciled both `User` staff-security fields (`must_change_password`, `failed_login_count`, `locked_until`) and `Patient` guardian/dependent constraints in `accounts/models.py`, aligned migration numbering (`0007_alter_patient_guardian_and_more.py`), and preserved both test suites in `accounts/tests.py`.
  3. Verified formatting with `ruff check .` and ran the full Django test suite before committing `8394509` and merging PR #4 (`4db0017`).

-----------------

[← Back to Home](Home)

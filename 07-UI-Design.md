# 7. UI Design

**Owner:** Munim (B)  
**Status:** Done


## What this page must contain

- [x] Taken after the UI freeze.
- [x] Screenshots of each role's key screens: Admin, Receptionist, Doctor, Patient, Public queue display.
- [x] 360px mobile viewport screenshots of the patient and queue views.
- [x] A short explanation under each screenshot: layout decisions and usability features.

## Content

### 7.1 Public screens

<img width="1916" height="906" alt="07-public-home" src="https://github.com/user-attachments/assets/4c584423-88ec-4926-925d-59582961ce11" />

<img width="1916" height="912" alt="07-find-doctor" src="https://github.com/user-attachments/assets/0350a60a-6c8d-45b9-b1b1-3388ad3c1c1d" />

**Description:** The public screens need no login. The header shows the ClinicQ name, a "Find a doctor" link, and the "Patient login" and "Register" buttons, so a visitor can reach every public action from the top of the page. The Find a doctor page lets a visitor search for a doctor by name or specialty (BKG-01).

### 7.2 Patient screens

<img width="1912" height="897" alt="07-patient-login" src="https://github.com/user-attachments/assets/448646cd-9f7a-42b0-89a5-109b52cfe826" />

<img width="1917" height="906" alt="07-patient-dashboard" src="https://github.com/user-attachments/assets/63794c8e-8301-4e68-938e-aabccb28304f" />

<img width="1917" height="907" alt="07-patient-booking" src="https://github.com/user-attachments/assets/d46612d1-735a-41e7-a2ed-cdae90e5f35f" />

<img width="1896" height="901" alt="07-patient-queue-status" src="https://github.com/user-attachments/assets/1056437f-58a0-40a5-8817-44bc0138f087" />

<img width="1897" height="902" alt="08-cancel-allowed" src="https://github.com/user-attachments/assets/9b79ed6a-d276-477b-abbf-a4ecf672c1d7" />


**Description:** Patients log in with their mobile number and a one-time code instead of a password (AUTH-02), so there is nothing to remember. After login, the patient sees a dashboard with their appointments. The booking screen lets the patient choose a free slot and confirm it (BKG-03). The queue status page shows the patient's token and position in the queue (QUE-04). The cancel screen shows an appointment being cancelled more than 2 hours before the slot (BKG-05, BR-04).

### 7.3 Receptionist screens


<img width="1896" height="912" alt="07-daily-schedule" src="https://github.com/user-attachments/assets/a657ac2a-0663-4c3f-ba8f-32962f0f6fc8" />

<img width="1892" height="905" alt="07-receptionist-checkin" src="https://github.com/user-attachments/assets/5d530dcd-5123-4eb8-9c98-35b3ab93c53d" />

<img width="1901" height="910" alt="07-receptionist-phone-walkin" src="https://github.com/user-attachments/assets/c65c0ae3-74ed-4097-9053-7a15fecea6b2" />


**Description:** The check-in page has one search box that accepts a reference number, a mobile number or part of a name, and one "Find appointment" button (QUE-01). The result appears in a single row with patient, doctor, time and reference, and one "Check in" button. When the appointment is past the no-show time, a red message says why and tells the receptionist to register the patient as a walk-in (BR-05, BR-06, USAB-06). The phone booking and walk-in screen lets the receptionist book for a caller or add a walk-in with only the details needed (BKG-09, QUE-03). The daily schedule page gives a printable list of today's appointments for each doctor, so the clinic can keep working if the system is down (SYS-04).


### 7.4 Doctor screens

<img width="1897" height="921" alt="07-doctor-weekly-hours" src="https://github.com/user-attachments/assets/125a198a-5418-4361-b588-34011ac73c76" />

<img width="1917" height="902" alt="07-doctor-live-queue" src="https://github.com/user-attachments/assets/d53793cc-74d7-49d5-9e28-84a4e5de6450" />

<img width="1900" height="916" alt="07-doctor-leave" src="https://github.com/user-attachments/assets/e2d29682-c1b8-4e27-b82d-697a8a4fa27e" />

<img width="1890" height="907" alt="7-doctor-live-queue" src="https://github.com/user-attachments/assets/94cd04ea-7aeb-456c-b6bf-71f4b4d862a1" />


**Description:** The weekly hours screen lets the doctor set the days, hours and breaks when patients can book (SCH-02). "My live queue" shows a table with order, token, patient, age, reason and waiting time, with a note that the list updates every 3 seconds and a "Last updated" time (QUE-06). The leave screen lets the doctor mark days off, so no new slots are offered and affected appointments are flagged for rescheduling (SCH-03, BR-13).

### 7.5 Admin screens

<img width="1917" height="907" alt="07-admin-home" src="https://github.com/user-attachments/assets/b7b0b941-d3f7-4820-b01e-6a9886b9bc0a" />


<img width="1915" height="902" alt="07-admin-staff" src="https://github.com/user-attachments/assets/5ac7d1c2-fb76-4304-9f72-506bbbd11d10" />


**Description:** The admin home page shows a welcome message with the admin's name and role ("You are logged in as: Clinic administrator") and one main button, "Manage staff accounts" (AUTH-05), so the admin's main task is reachable in one click. The header shows the user's name and role with a "Log out" button, so it is always clear who is logged in. Only the admin's own task is shown, which keeps the page simple and follows role-based access (SEC-01). The staff accounts page lists staff accounts and lets the admin create or deactivate them.

### 7.6 Mobile at 360px

<img width="447" height="792" alt="07-mobile-queue" src="https://github.com/user-attachments/assets/1dfaaa83-1d5f-4df1-95c1-545d84059a40" />


<img width="442" height="792" alt="07-mobile-patient" src="https://github.com/user-attachments/assets/411f888c-0b13-4703-8a20-a97b6b029b6a" />

**Description:** These screenshots were taken at a width of 360 px using the Chrome device toolbar, one of the patient view and one of the queue view. The layout is a single column and nothing scrolls sideways. Buttons are easy to tap and the text is readable. This relates to SYS-02 and COMP-02.


### 7.7 Queue display (tokens only, PRIV-03)

<img width="1917" height="902" alt="07-queue-display" src="https://github.com/user-attachments/assets/d4737331-f81f-4b78-a847-e2d42f0f8167" />

**Description:** The waiting-room display is a public screen that shows "Now serving" tokens. It shows only token numbers, never names, phone numbers or reasons for visit (PRIV-03).








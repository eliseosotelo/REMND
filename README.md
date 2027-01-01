# REMND — Medication Reminder

REMND is a mobile-friendly medication reminder demo. It displays a synthetic patient's medication orders and lets the patient choose reminder times and record Taken or Not taken status.

## Features

- **Today** — medication cards, daily progress and large status buttons.
- **Schedule** — manage today’s and tomorrow’s reminders, choose daily or selected-day repeats, and optionally open the monthly calendar.
- **History** — review saved medication responses one day at a time or open a read only physician medication report.
- **Health Summary** — view patient information and expandable medication, allergy, immunization and procedure sections.
- **Possible allergy warning** — a red triangle appears for a limited exact coded match.
- **Demo Preview** — open a fictional allergy warning example without changing patient records.
- **Undo** — correct an accidental status selection.
- **Demo persistence** — save daily schedules and patient-reported responses in this browser.

## Files

| File | Purpose |
| --- | --- |
| [launch.html](launch.html) | Starts the SMART patient standalone launch in the sandbox. |
| [index.html](index.html) | Displays the app, retrieves patient records, manages reminders and history, and builds the physician report. |
| [README.md](README.md) | Explains how to launch and use REMND, the rubric requirements, and demo limitations. |

## How to launch

1. Open [REMND](https://eliseosotelo.github.io/REMND/). The welcome screen should say **Welcome to REMND**.
2. Select **Continue to sign in**. REMND opens the SMART Health IT R4 simulator's **Patient Login** page.
3. In the **Patient** menu, select a synthetic patient. The patient options can change. Choose one with medication records for the full demo.
4. The simulator shows a demonstration password. No personal account or password is needed. Select **Login**.
5. The simulator returns to REMND and completes the SMART authorization. The **Today** screen should appear with the selected patient's medication cards when medication records are available.
6. If the screen reports that medication records are empty or unavailable, return to the launch page and repeat the steps with another synthetic patient.

### SMART launch settings

The app is configured in `launch.html`. Reviewers do not need to enter configuration values manually.

- **Sandbox:** SMART Health IT R4 simulator.
- **Launch mode:** Patient standalone. The app requests `launch/patient`, and the simulator displays its Patient Login page.
- **Public client ID:** `my_web_app`.
- **FHIR base URL:** The SMART R4 simulator URL is assembled in `launch.html` from encoded simulator launch options.
- **Redirect URI:** `https://eliseosotelo.github.io/REMND/index.html`. The code uses the relative value `index.html`, which the SMART client resolves to this address.
- **Requested scopes:** `launch/patient`, `openid`, `fhirUser`, and read access for `Patient`, `MedicationRequest`, `AllergyIntolerance`, `Immunization`, and `Procedure`.
- **Client library:** `fhirclient@3.0.1`, loaded from jsDelivr.

The client ID and launch settings are public app configuration. The app does not contain a client secret.

## How to use

### Review today's medications

1. Select **Today** from the bottom navigation.
2. Read each card for the medication name and reminder time.
3. Check the card color and written status. Orange means **Unconfirmed**, green means **Taken**, and red means **Not taken**. Unconfirmed means no response has been recorded.
4. Select **✓ Taken** or **✕ Not taken** on the medication card to record your response.
5. If you select the wrong response, choose **Undo** on that card and record the correct response.
6. Daily progress appears above the medication cards.

### Set or change a reminder

1. Select **Schedule** from the bottom navigation.
2. Select **Today** or **Tomorrow** to choose the day.
3. Find the medication. Select **Set time** if it has no reminder time, or **Edit time** to change or remove a listed reminder.
4. Select **＋ Add another time** under a medication to add an additional reminder for it.
5. Set the time and choose **Every day** or **Selected day only**.
6. Select **Save reminder**. Select **Cancel** to close the form without saving. To remove a reminder, select **Edit time**, then **Delete reminder**. Review the confirmation and select **Delete reminder** again. Select **Keep reminder** to cancel the deletion. Past History entries remain.
7. Select **View calendar** to see reminders by date. Use the month arrows to change months and select a date to see its entries. Select **Hide calendar** to close it.

### Review history and health information

1. Select **History** to review saved medication entries one day at a time.
2. Use **‹** and **›** to move between days. The next-day arrow is disabled when viewing today. Select **Return to today** after browsing earlier dates.
3. Select **Health Summary** to view the selected patient's name and available information.
4. Expand **Medications**, **Allergies**, **Immunizations**, or **Procedures & surgical history** to view records.

### Open the physician medication report

1. Select **History** from the bottom navigation.
2. Select **View physician report**.
3. Review the report from the earliest saved date through today. Each date shows medication names, scheduled times and responses. Dates without entries are marked accordingly. **Unconfirmed** means no response was recorded.
4. Select **Print report** if you want to use the browser’s print options, or **Close** to return to History.

The report is read only and reflects the history saved in the current browser when opened. It does not send data to a physician or update the FHIR server. Reopen it to see later responses.

### View the allergy example

1. Select **Today**, then select **Demo Preview**.
2. Review the fictional medication card and red triangle.
3. Select **Exit Preview** to return to the app. This example does not change the patient's records.

## Requirement 1 — Working app and clear purpose

REMND is a mobile-friendly medication reminder demo for patients. It displays medication orders for the patient selected in the SMART simulator. Patients can set reminder times, record whether they took a medication, and review their saved responses.

The starter app launched an existing SMART workflow. REMND adds the patient-facing Today, Schedule, History, and Health Summary screens, reminder scheduling and deletion, dose-response tracking, a possible medication-allergy warning, and a read only physician medication report.

## Requirement 2 — FHIR data retrieval and use

After SMART authorization, the app gets the selected patient ID from the launch context. It reads that patient's `Patient` record and requests these FHIR resources, filtering each search by the same patient ID:

- `MedicationRequest?patient=<patient-id>&_count=20` supplies medication names for Today, Schedule, and Health Summary.
- `AllergyIntolerance?patient=<patient-id>&_count=100` supplies allergy information for Health Summary and the possible allergy warning.
- `Immunization?patient=<patient-id>&_count=100` supplies immunization entries for Health Summary.
- `Procedure?patient=<patient-id>&_count=100` supplies procedure entries for Health Summary.

The returned medication display uses the name in the medication codeable concept or the display text in a medication reference when available. The warning compares medication codes with allergy codes when both records provide codes. Browser-saved reminder times and patient responses are demo data, not FHIR records.

**Code guide**

- `renderCards()` displays the medication cards and response controls.
- `renderSchedule()` displays reminder times and the Today and Tomorrow choices.
- `renderSummary()` displays the available patient information and resource sections.
- `loadDemoData()` loads the selected patient's saved schedules and responses from this browser.
- `renderHistory()` displays one day of saved responses.
- `openPhysicianReport()` builds the read only report in date order through today.

These functions are in [index.html](index.html). Reminder responses are stored locally and are not written back to the FHIR server.

The app reads only the first result page for each search. Medication orders can include historical records and are not confirmed as a current medication list. Procedure records can describe nonsurgical care. An empty result or unavailable resource does not establish a complete history.

## Requirement 3 — SMART workflow and settings

The SMART workflow begins in `launch.html`. It calls `FHIR.oauth2.authorize()` with the public client ID, the R4 simulator FHIR base URL, patient standalone scopes, and the app's redirect page. After the sandbox returns to `index.html`, `FHIR.oauth2.ready()` completes the authorization and provides the patient context used for the FHIR requests.

The app loads `fhirclient@3.0.1` from jsDelivr. The simulator and public configuration values are listed under [SMART launch settings](#smart-launch-settings). The repository contains no client secret.

## Requirement 4 — Accurate and understandable information

The app gives each medication response both a color and a written label. Unconfirmed means there is no recorded response; it does not mean Not taken. Patients can undo a response if they select the wrong button.

Unavailable or empty data is shown as such. The Health Summary displays available patient information and resource entries, and its contents may be incomplete. The medication-allergy warning is labelled as a possible match. It checks a limited exact code match and does not resolve medication references, compare free text, or detect cross-reactivity. An unmarked medication card does not establish that a medication is safe.

## Workflow diagram

```mermaid
flowchart TD
    A[Patient opens REMND] --> B[launch.html starts SMART sign-in]
    B --> C[Sandbox returns to index.html]
    C --> D[App reads selected patient FHIR records]
    D --> E[Today and Health Summary]
    E --> F[Patient records a medication response]
    F --> G[Browser saves the response]
    G --> H[History and physician report]
```

## Requirement 5 — Responsible development

This is an educational demo. Use synthetic SMART sandbox patients only. Do not put real patient information, passwords, access tokens, or secrets in the repository or screenshots.

Reminder schedules and patient responses are saved in browser storage for the selected demo patient. Deleting a reminder removes it from the future schedule and keeps its past History entries. The data stays in that browser and may be lost if browser data is cleared. REMND is not a verified medication list, does not verify medication intake, and does not provide dosing advice.

## Requirement 6 — “Kill the Clipboard”

Not applicable. REMND does not include a feature that transfers patient information through a clipboard.


## Demo limitations

- The medication search requests up to 20 records. Allergy, immunization and procedure searches request up to 100 each. REMND does not follow additional result pages.
- Medication orders can include historical records and do not establish current medication use. Patient responses are self reported and are not verified.
- The allergy warning checks exact matching codes for confirmed, active medication allergies. It does not resolve medication references, compare free text or detect cross-reactivity. An unmarked card does not establish safety.
- Schedules and responses are stored in the current browser for the selected demo patient. Clearing browser data can remove them. The physician report can be printed, but it does not automatically share history with another device or electronic health record.
- Reminders appear while the page is open. REMND does not send background notifications or provide dosing advice.

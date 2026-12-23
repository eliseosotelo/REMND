# REMND — Medication Reminder

REMND is a mobile-friendly medication reminder demo. It displays a synthetic patient's medication orders and lets the patient choose reminder times and record Taken or Not taken status.

## Features

- **Today** — medication cards, daily progress, the next reminder and large status buttons.
- **Schedule** — manage today’s and tomorrow’s reminders, choose daily or selected-day repeats, and optionally open the monthly calendar.
- **History** — review saved medication responses one day at a time.
- **Health Summary** — view patient information and expandable medication, allergy, immunization and procedure sections.
- **Possible allergy warning** — a red triangle appears for a limited exact coded match.
- **Demo Preview** — open a fictional allergy warning example without changing patient records.
- **Undo** — correct an accidental status selection.
- **Demo persistence** — save daily schedules and patient-reported responses in this browser.

## How to launch

1. Open [REMND](https://eliseosotelo.github.io/REMND/). The welcome screen appears first.
2. Select **Continue to sign in** and use the starter's standalone launch with the [SMART Health IT sandbox](https://launch.smarthealthit.org/). Choose a synthetic patient with medication records.
3. When the demo data loads, the dashboard opens with the patient's medication cards.

If medication records are empty or unavailable, the page displays a message.

## How to use

1. In **Schedule**, select **Set time** for a medication, choose a daily time and select **Save reminder**.
2. In **Today**, select **✓ Taken** or **✕ Not taken** to record a status. Use **Undo** to correct a selection.
3. Open **Schedule** to manage reminder times. Select **View calendar** to choose a date and **Hide calendar** to close it. Past dates show saved entries where available, and future dates preview the repeating daily schedule. Choose **Today** or **Tomorrow**, then edit a time or select **＋ Add another time** under a medication. Choose **Every day** or **Selected day only** when adding a reminder. The form opens with that medication already selected. Saved settings appear again for the same demo patient on this browser.
4. Open **History** to review recorded responses by day. Use the previous and next arrows to move between days, or select **Return to today**.
5. Open **Health Summary** to see the patient profile. Expand each section to view its records.
6. In **Today**, select **Demo Preview** to view the fictional red-triangle example. Select **Exit Preview** to close it. The example is separate from the patient's records.

## Data and implementation

The app uses the starter's patient context to retrieve `MedicationRequest`, `AllergyIntolerance`, `Immunization` and `Procedure` records. It also reads the patient record for the summary name and date of birth. Medication names populate the cards and editor. Health Summary displays available reactions, dates and record statuses where provided. The view retrieval time is shown on the profile.

The page requests up to 20 medication orders and 100 records per other resource in the first result pages. It does not follow additional pages. Medication orders may include historical records and are not a verified current medication list. Procedure records can include nonsurgical care. Empty results and unavailable records do not establish a complete medical history.

The starter's `launch.html` handles the standalone launch. The return page uses the SMART client before requesting patient data.

## Limitations

For the synthetic demo, schedules and dated responses are saved in browser storage for each demo patient. A response records the scheduled time, the patient's selection and the time they responded. Scheduled times that pass without a response are recorded as Unconfirmed when REMND is open or next opened. Unconfirmed never means Not taken.

Calendar dates display saved entries or a preview of the current daily schedule. Future entries can change when the schedule changes. The calendar does not create one-off schedules.

Saved data is local to this browser and can be lost if browser data is cleared. If storage is unavailable, REMND displays a message and changes last only for the open session. History is read-only. Physician sharing is not available yet.

Reminders appear while the page is open. REMND does not send background notifications, verify medication intake or provide dosing advice.

The red triangle appears for a possible exact code match with a confirmed, active medication allergy. The check does not resolve medication references, compare free text or detect cross-reactivity. Missing records or codes can prevent a match. An unmarked card does not establish that a medication is safe.

This is an educational demo using synthetic data only. Do not add real patient information, passwords, access tokens or secrets to repository files or screenshots.

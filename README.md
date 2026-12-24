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
2. Select **Continue to sign in**. REMND opens the SMART Health IT launch page in the browser.
3. In the launch page, select a synthetic patient who has medication records. The available patient choices can change, so choose one that shows medication information in the demo.
4. Complete the launch or authorization steps shown by SMART Health IT. These steps connect REMND to the selected demo patient.
5. After the patient data loads, REMND opens the **Today** screen. The medication cards show the medication names and scheduled times when available.

If the patient has no medication records, REMND displays an empty-state message. Return to the launch page and choose a different synthetic patient with medication data.

## How to use

### Review today's medications

1. Select **Today** from the bottom navigation.
2. Read each card for the medication name and reminder time.
3. Check the card color and written status. Orange means **Unconfirmed**, green means **Taken**, and red means **Not taken**. Unconfirmed means no response has been recorded.
4. To record a response, select **✓ Taken** or **✕ Not taken** on that medication's card.
5. If you select the wrong response, choose **Undo** on that card and record the correct response.
6. The daily progress and next reminder are shown above the medication cards when that information is available.

### Set or change a reminder

1. Select **Schedule** from the bottom navigation.
2. Select **Today** or **Tomorrow** to choose the day you want to plan.
3. Find the medication. Select **Set time** if it has no reminder time, or **Edit time** to change a listed reminder.
4. To add another reminder time for the same medication, select **＋ Add another time** under its name.
5. Choose a medication, set the reminder time, and choose **Every day** or **Selected day only**.
6. Select **Save reminder**. Select **Cancel** to close the form without saving.
7. Select **View calendar** to see the month and the reminders on a selected date. Choose a date to view its entries, use the month arrows to move between months, and select **Hide calendar** when finished.

### Review medication history and health information

1. Select **History** to review saved medication entries one day at a time.
2. Use the **‹** and **›** buttons to move to the previous or next day. The next-day arrow is disabled when viewing today. Select **Return to today** after browsing older dates.
3. Select **Health Summary** to view the selected patient's name and available information.
4. Expand **Medications**, **Allergies**, **Immunizations**, or **Procedures & surgical history** to view records. Select a section heading again to collapse it.

### View the allergy example

1. Select **Today**, then select **Demo Preview**.
2. Review the fictional medication card and red-triangle warning.
3. Select **Exit Preview** to return to the app. The example does not change the selected patient's records.

## Saving your demo changes

Reminder schedules and patient responses are saved in browser storage for the selected demo patient. They appear again when you return to that patient in the same browser. Clearing browser data can remove them. The app displays a message if browser storage is unavailable.

## Data and implementation

The app uses the starter's patient context to retrieve `MedicationRequest`, `AllergyIntolerance`, `Immunization` and `Procedure` records. It also reads the patient record for the summary name and date of birth. Medication names populate the cards and editor. Health Summary displays available reactions, dates and record statuses where provided. The view retrieval time is shown on the profile.

The page requests up to 20 medication orders and 100 records per other resource in the first result pages. It does not follow additional pages. Medication orders may include historical records and are not a verified current medication list. Procedure records can include nonsurgical care. Empty results and unavailable records do not establish a complete medical history.

The starter's `launch.html` handles the standalone launch. The return page uses the SMART client before requesting patient data.

## Limitations

For the synthetic demo, schedules and dated responses are saved in browser storage for each demo patient. A response records the scheduled time, the patient's selection and the time they responded. Scheduled times that pass without a response are recorded as Unconfirmed when REMND is open or next opened. Unconfirmed never means Not taken.

The calendar displays saved entries and previews scheduled reminders for future dates. You create or change reminders in Schedule by selecting Today or Tomorrow.

Saved data is local to this browser and can be lost if browser data is cleared. If storage is unavailable, REMND displays a message and changes last only for the open session. History is read-only. Physician sharing is not available yet.

Reminders appear while the page is open. REMND does not send background notifications, verify medication intake or provide dosing advice.

The red triangle appears for a possible exact code match with a confirmed, active medication allergy. The check does not resolve medication references, compare free text or detect cross-reactivity. Missing records or codes can prevent a match. An unmarked card does not establish that a medication is safe.

This is an educational demo using synthetic data only. Do not add real patient information, passwords, access tokens or secrets to repository files or screenshots.

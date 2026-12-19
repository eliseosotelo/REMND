# REMND — Medication Reminder

REMND is a beginner-friendly patient demo. It shows medications from a synthetic patient record and lets the user set a daily reminder time and mark a medication as taken.

## Launch instructions

The project is intended for GitHub Pages. The expected starting URL is [launch.html](https://eliseosotelo.github.io/REMND/launch.html). The published site and launch have not yet been verified end to end.

1. Open [REMND](https://eliseosotelo.github.io/REMND/) in a browser. The Daily reminder controls are visible on the home page.
2. Use the starter app's standalone patient launch with the [SMART Health IT sandbox](https://launch.smarthealthit.org/). Choose a synthetic patient when prompted.
3. After returning to REMND, choose a medication from the Daily reminder menu. The general demo reminder is also available without signing in.
4. Choose a daily time and select **Set reminder**. Keep the page open.
5. Select **Mark as taken** to change the status to Taken.

A successful launch shows the demo patient's information and medication cards. If no medication records are returned, the page shows a message in their place.

## Requirement 1: Working app and purpose

REMND helps a patient keep track of a daily medication reminder in a simple browser page. The starter showed a patient summary. The new Daily reminder panel adds a medication menu, a time picker, a reminder status, and a Taken button. The other summary sections remain available.

## Requirement 2: FHIR data retrieval and use

The starter requests a Patient and searches MedicationRequest, Condition, AllergyIntolerance, Immunization, and Observation records for the selected patient. In `index.html`, `loadSummary` gathers the results and `showSummary` displays them. `addReminderMedications` adds returned medication names to the reminder menu. The reminder panel also offers a general demo option before sign-in.

## Requirement 3: SMART workflow and settings

The existing `launch.html` and the SMART client in `index.html` provide the starter's standalone launch. The app uses the SMART Health IT sandbox and the starter's patient context. The return page calls `FHIR.oauth2.ready()` before loading the record. The launch and its configuration still need to be demonstrated and verified in the final recording.

## Requirement 4: Understandable information

The reminder panel shows the selected medication, reminder time and status. A missing medication list displays an unavailable-or-empty message. The starter's other sections may show “None recorded” when a search returns no items or fails, so that message does not establish that the patient has no such records.

## Requirement 5: Responsible development

Use synthetic sandbox data only. Do not include real patient information, passwords, access tokens or secrets in screenshots, recordings or repository files. Reminder settings and Taken status exist only in the open page and reset on reload. The reminder changes the on-page status at the selected minute. It does not send background notifications or verify that medication was taken. This is a course demonstration and does not provide dosing advice.

## Requirement 6: Kill the Clipboard

The starter includes a patient summary sharing feature that creates a SMART Health Link and QR code using a public demo service. It remains separate from the reminder feature. Only synthetic data should be used for this demonstration. Its operation has not yet been verified in this version.

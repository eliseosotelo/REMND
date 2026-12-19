# REMND — Medication Reminder

REMND is a simple browser app for viewing demo medications, setting daily reminder times and marking reminders as taken.

## Launch instructions

1. Open [REMND](https://eliseosotelo.github.io/REMND/). The welcome screen appears first.
2. Select **Continue to sign in** and use the starter's standalone launch with the [SMART Health IT sandbox](https://launch.smarthealthit.org/). Choose a synthetic patient when prompted.
3. When the demo medication data loads, the reminder dashboard appears. Medication cards appear automatically. Select **Set time** on a card, choose a daily time, then select **Save reminder**.
4. Use **Edit time** to change a time or **Mark as taken** to update the card. **Add a reminder** creates an additional time slot.

The published launch has not yet been verified end to end. A successful patient launch should make the patient's returned medication names available in the reminder editor. If none are available, the page displays a message.

## Requirement 1: Working app and purpose

REMND helps a patient track a daily medication reminder. The starter displayed a broad patient summary. The new `signin.html` provides a matching welcome screen. REMND focuses on medications, with colored reminder cards, a time editor and a Taken control.

## Requirement 2: FHIR data retrieval and use

The page uses the starter's patient context to request MedicationRequest records for the selected patient. In `index.html`, the returned medication names populate the reminder editor. The welcome screen appears before the dashboard. The separate `signin.html` welcome page remains available from the repository.

## Requirement 3: SMART workflow and settings

The existing `launch.html` provides the starter's standalone launch. The return page uses the SMART client and calls `FHIR.oauth2.ready()` before requesting medications. The launch and its configuration still need to be demonstrated and verified in the final recording.

## Requirement 4: Understandable information

Each card shows a time, medication name and Taken control. The editor lets the user choose a medication and time. An empty or unavailable medication list is identified as such.

## Requirement 5: Responsible development

Use synthetic sandbox data only. Keep real patient information, passwords, access tokens and secrets out of recordings and repository files. Reminders and Taken status reset on reload. A due reminder appears on the card while the page is open. The app does not send background notifications or verify medication intake. It does not provide dosing advice.

## Requirement 6: Kill the Clipboard

Requirement 6: Not applicable. This version focuses on reminders and does not include a record-sharing feature.

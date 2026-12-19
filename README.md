# REMND — Medication Reminder

REMND is a beginner-friendly browser demo for viewing a synthetic patient's medication orders, setting reminder times and recording Taken or Not taken status.

## Launch instructions

1. Open [REMND](https://eliseosotelo.github.io/REMND/). The welcome screen appears first.
2. Select **Continue to sign in** and use the starter's standalone launch with the [SMART Health IT sandbox](https://launch.smarthealthit.org/). Choose a synthetic patient with medication records.
3. The **Today** tab shows medication cards. Select **Set time** on a card, choose a daily time and select **Save reminder**.
4. Use the green **✓ Taken** or red **✕ Not taken** button to record a status. Use **Undo** to correct a selection.
5. Open **Schedule** to edit times or add another reminder slot. Open **Summary** to view the demo patient's medication and allergy records.

The page displays a message if medication records are empty or unavailable. A successful launch should show the selected demo patient's medication cards. The complete launch should be tested again before submission.

## Requirement 1: Working app and purpose

REMND helps a patient organize daily medication reminders. The starter displayed a broad patient summary. REMND adds a focused Today view, a Schedule tab, a Summary tab, large status buttons, progress and the next scheduled reminder.

## Requirement 2: FHIR data retrieval and use

In `index.html`, the starter's patient context is used to request `MedicationRequest` and `AllergyIntolerance` records for the selected patient. The page also reads the patient record for the summary name. Returned medication names populate the cards and editor. Allergy records support the limited warning and the Summary view.

The page requests up to 20 medication orders and 100 allergy records in the first result pages. It does not follow additional pages. Medication orders may include historical records and are not a verified current medication list.

## Requirement 3: SMART workflow and settings

The existing `launch.html` provides the starter's standalone launch. The return page uses the SMART client and calls `FHIR.oauth2.ready()` before requesting patient data. The launch and its configuration need to be demonstrated and verified in the final recording. Refer to the instructor's starter materials for the actual launch settings.

## Requirement 4: Understandable information

Today shows cards in reminder-time order, with a progress bar and the next upcoming reminder. Unscheduled cards appear after scheduled cards. Progress counts scheduled or manually marked slots. The Schedule tab lets the user set or edit a time. Summary shows allergy record statuses, including entries that may be historical or refuted.

A red triangle appears only for a possible exact code match between a medication and a confirmed, active medication allergy. The check does not resolve medication references, compare free text, detect related substances or check cross-reactivity. Missing codes or records can prevent a match. An unmarked card does not establish that a medication is safe. If allergy retrieval fails, the page reports that warnings are unavailable.

## Requirement 5: Responsible development

Use synthetic sandbox data only. Keep real patient information, passwords, access tokens and secrets out of recordings and repository files. Reminder times and status changes exist only in the open page and reset on reload. A due reminder appears on its card while the page is open. The app does not send background notifications, verify medication intake or provide dosing advice. It is an educational prototype.

## Requirement 6: Kill the Clipboard

Requirement 6: Not applicable. This version includes a summary screen but does not create a SMART Health Link or share a record.

## Demo checklist

- Open the welcome screen and complete the instructor's demo launch.
- Show medication cards, set a time and switch between all three tabs.
- Mark a reminder Taken or Not taken, then demonstrate Undo and progress.
- Show the Summary and explain the limits of the allergy warning. A warning only appears when the demo data contains a matching coded record.
- Explain that settings reset when the page reloads.

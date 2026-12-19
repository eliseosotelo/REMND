# REMND — Medication Reminder

REMND is a simple, mobile-friendly medication reminder demo. It displays a synthetic patient's medication orders and lets the patient choose reminder times and record Taken or Not taken status.

## Features

- **Today** — medication cards, daily progress, the next reminder and large status buttons.
- **Schedule** — set or edit times and add another reminder slot.
- **Summary** — view medication and allergy records from the demo patient.
- **Possible allergy warning** — a red triangle appears for a limited exact coded match.
- **Undo** — correct an accidental status selection.

## How to launch

1. Open [REMND](https://eliseosotelo.github.io/REMND/). The welcome screen appears first.
2. Select **Continue to sign in** and use the starter's standalone launch with the [SMART Health IT sandbox](https://launch.smarthealthit.org/). Choose a synthetic patient with medication records.
3. When the demo data loads, the dashboard opens with the patient's medication cards.

If medication records are empty or unavailable, the page displays a message. The complete launch should be tested again before submission.

## How to use

1. In **Today**, select **Set time** on a card, choose a daily time and select **Save reminder**.
2. Select **✓ Taken** or **✕ Not taken** to record a status. Use **Undo** to correct a selection.
3. Open **Schedule** to edit times or add another reminder slot.
4. Open **Summary** to view the demo patient's medication and allergy records.

Reminder settings and statuses reset when the page reloads. Reminders appear while the page is open. REMND does not send background notifications, verify medication intake or provide dosing advice.

## Project details

### Requirement 1: Working app and purpose

The starter displayed a broad patient summary. REMND focuses on daily medication reminders with Today, Schedule and Summary tabs, status buttons, progress and the next scheduled reminder.

### Requirement 2: FHIR data retrieval and use

In `index.html`, the starter's patient context is used to request `MedicationRequest` and `AllergyIntolerance` records for the selected patient. The page also reads the patient record for the summary name. Medication names populate the cards and editor. Allergy records support the warning and Summary view.

The page requests up to 20 medication orders and 100 allergy records in the first result pages. It does not follow additional pages. Medication orders may include historical records and are not a verified current medication list.

### Requirement 3: SMART workflow and settings

The existing `launch.html` provides the starter's standalone launch. The return page uses the SMART client and calls `FHIR.oauth2.ready()` before requesting patient data. The launch and its configuration need to be demonstrated and verified in the final recording. Refer to the instructor's starter materials for the actual launch settings.

### Requirement 4: Understandable information

Today sorts cards by reminder time, with unscheduled cards last. Progress counts scheduled or manually marked slots. Summary shows allergy record statuses, including entries that may be historical or refuted.

A red triangle appears only for a possible exact code match between a medication and a confirmed, active medication allergy. The check does not resolve medication references, compare free text, detect related substances or check cross-reactivity. Missing codes or records can prevent a match. An unmarked card does not establish that a medication is safe. If allergy retrieval fails, the page reports that warnings are unavailable.

### Requirement 5: Responsible development

Use synthetic sandbox data only. Keep real patient information, passwords, access tokens and secrets out of recordings and repository files. REMND is an educational prototype with temporary, in-page reminder state.

### Requirement 6: Kill the Clipboard

Requirement 6: Not applicable. This version includes a summary screen but does not create a SMART Health Link or share a record.

## Demo checklist

- Open the welcome screen and complete the instructor's demo launch.
- Show medication cards, set a time and switch between the three tabs.
- Mark a reminder Taken or Not taken, then demonstrate Undo and progress.
- Show Summary and explain the limits of the allergy warning. A warning only appears when the demo data contains a matching coded record.
- Explain that settings reset when the page reloads.

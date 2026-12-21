# REMND — Medication Reminder

REMND is a mobile-friendly medication reminder demo. It displays a synthetic patient's medication orders and lets the patient choose reminder times and record Taken or Not taken status.

## Features

- **Today** — medication cards, daily progress, the next reminder and large status buttons.
- **Schedule** — set or edit times and add another reminder slot.
- **Summary** — view medication and allergy records from the demo patient.
- **Possible allergy warning** — a red triangle appears for a limited exact coded match.
- **Demo Preview** — open a fictional allergy warning example without changing patient records.
- **Undo** — correct an accidental status selection.

## How to launch

1. Open [REMND](https://eliseosotelo.github.io/REMND/). The welcome screen appears first.
2. Select **Continue to sign in** and use the starter's standalone launch with the [SMART Health IT sandbox](https://launch.smarthealthit.org/). Choose a synthetic patient with medication records.
3. When the demo data loads, the dashboard opens with the patient's medication cards.

If medication records are empty or unavailable, the page displays a message.

## How to use

1. In **Today**, select **Set time** on a card, choose a daily time and select **Save reminder**.
2. Select **✓ Taken** or **✕ Not taken** to record a status. Use **Undo** to correct a selection.
3. Open **Schedule** to edit times or add another reminder slot.
4. Open **Summary** to view the demo patient's medication and allergy records.
5. In **Today**, select **Demo Preview** to view the fictional red-triangle example. Select **Exit Preview** to close it. The example is separate from the patient's records.

## Data and implementation

The app uses the starter's patient context to retrieve `MedicationRequest` and `AllergyIntolerance` records. It also reads the patient record for the summary name. The returned medication names populate the cards and editor.

The page requests up to 20 medication orders and 100 allergy records in the first result pages. Medication orders may include historical records and are not a verified current medication list.

The starter's `launch.html` handles the standalone launch. The return page uses the SMART client before requesting patient data.

## Limitations

Reminder times and statuses reset when the page reloads. Reminders appear while the page is open. REMND does not send background notifications, verify medication intake or provide dosing advice.

The red triangle appears for a possible exact code match with a confirmed, active medication allergy. The check does not resolve medication references, compare free text or detect cross-reactivity. Missing records or codes can prevent a match. An unmarked card does not establish that a medication is safe.

This is an educational demo using synthetic data only. Do not add real patient information, passwords, access tokens or secrets to repository files or screenshots.

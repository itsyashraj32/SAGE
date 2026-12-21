# SAGE — Smart Assistance & Guidance Engine

An Activepieces prototype for private faculty/employee wellbeing support, combining Google Sheets records with Gemini-generated guidance and Gmail delivery.

## Included

- `project-sage.sanitized.json`: the supplied Activepieces shared-template export, with private configuration removed and the email action skipped.
- `SAGE_FINAL.pdf` and `SAGE_IMPROVED.pdf`: historical presentation concepts. These describe a student-support direction; some slides use PULSE branding. They are design context, not proof that those features exist in this workflow.
- `IMPLEMENTATION_REVIEW.md`: configuration requirements, known gaps, and sanitization notes.

## Exported workflow

Weekly schedule → four Google Sheets Find Rows steps → loop over master records → JavaScript history filtering → Gemini content generation → Gmail email action (disabled in this copy).

The export references schedule 0.1.18, Google Sheets 0.16.2, Gemini 0.1.12, and Gmail 0.12.6, with schema version 28. Import compatibility must be checked in your Activepieces version.

## Setup

1. Import the sanitized JSON through Activepieces' flow/template import interface. Keep the flow unpublished while configuring it.
2. Reconnect Google Sheets, Gemini, and Gmail in Activepieces. No credentials are included in this repository.
3. Replace every spreadsheet and sheet placeholder by selecting your own test spreadsheet and tabs. Configure Find Rows filters to return the intended records.
4. Check the master-sheet mapping: column A is the employee ID and column B is the faculty name in this export. Confirm your actual sheet output structure before using the code step.
5. Map the history columns in the code step before testing. The template reads ID from A, Employee_ID or Employee ID. For lettered columns add mappings such as `b:'date', c:'hours'` to the corresponding `columns` object after checking the schema. Allow only the metrics needed for the demo. Confirm the Gemini prompt resolves the code step’s `context` output.
6. Inspect Gemini's returned structure and parse its JSON text if needed before mapping fields into the email body.
7. Set the recipient to your own test inbox and remove or replace the placeholder calendar invite address. The distributed Gmail action is skipped. Enable it only for a controlled synthetic-data test after verifying all mappings.
8. Check the timezone and weekly schedule. Publish only after an end-to-end test with synthetic records and a verified recipient.

## Current limitations

This is an unverified workflow snapshot, not a production-ready or clinically validated system. The export contains no deterministic weighted risk calculation, no risk router, no follow-up tracking, and no dashboard. Gemini is asked to assign Low/Moderate/High/Severe risk categories. The code filters history but does not compute a risk score. See the implementation review before running it.

## Privacy

Do not commit real faculty/employee/student records, wellbeing responses, run histories, API keys, connection credentials, or live spreadsheet IDs. A private repository is the recommended starting point. Imported records are sent to Gemini and email content is processed by Gmail; configure data access and retention deliberately. Prompt instructions alone do not guarantee confidentiality.

SAGE is a support prototype, not a diagnostic or emergency-response service. No license has been selected; this repository does not grant an open-source license.

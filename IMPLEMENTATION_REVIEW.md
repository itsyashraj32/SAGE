# Implementation review

## Scope and validation

Reviewed the supplied JSON statically and visually inspected all 24 pages of the two image-based PDFs. No Activepieces flow was executed, no live spreadsheet was opened, and no emails were sent. Import and end-to-end behavior remain untested.

## Sanitization

Removed six Activepieces connection references (references rather than exposed raw keys), four live spreadsheet references, four sheet IDs, a template external identifier, and two fixed email-address occurrences. No raw API key or password was detected by the static pattern checks. The Gmail action is marked skipped in the distribution copy to prevent accidental delivery. Original supplied files are unchanged. No record datasets or run payloads were present in the JSON.

PDFs are historical image-based slides, visually reviewed for obvious secrets and personal records. They contain concept diagrams and an illustrative student scenario; visual inspection cannot guarantee detection of every small embedded detail.

## Known gaps in the supplied export

- Schedule is weekly, Sunday at 01:00 UTC, rather than the daily schedule described in the separate report.
- The code now handles nested and flat rows and matches trimmed IDs. Only mapped metrics reach the prompt. Lettered metric columns need configuration for your sheet. Synthetic tests covered mixed ID types, other users’ rows, unknown fields, missing IDs and missing data. Missing mappings can stop the run.
- The Gemini prompt now references the code output. Confirm that Activepieces resolves this binding in your version.
- The export requests model-assigned categories, not deterministic weighted scoring. Weighted-score claims in presentation/report material do not describe this snapshot.
- Gmail recipient was fixed in the source rather than dynamically mapped to the faculty email. It is now an invalid example address; do not enable sending without validating recipients.
- Gemini JSON is referenced as direct output properties in the email. This mapping is unverified and may require a JSON parsing step.
- The calendar link originally included a fixed guest address; now it uses an invalid placeholder. Remove the `add` parameter or replace it deliberately.
- There is no low-risk branch, cooldown, recipient validation, dashboard, follow-up workflow, or measured outcome evidence in the export.
- Email HTML directly interpolates values; validate and escape model/data content before real deployment.

## Missing material

No spreadsheet schema export, synthetic sample dataset, run/test evidence, frontend source, deterministic scoring implementation, or original license decision was supplied. These are not fabricated in this repository. The supplied workflow is sufficient to preserve the prototype, but needs the configuration and fixes above to run reliably.

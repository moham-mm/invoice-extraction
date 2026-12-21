# Invoice Extraction to Google Sheets

An n8n workflow that takes a PDF or a photo of an invoice, extracts the fields into a spreadsheet, and sends anything it is not sure about to a review queue instead of writing a wrong number.

## The problem

Typing invoices into a spreadsheet is slow and easy to get wrong, and a wrong total is worse than no total.

## How it works

- **Form Trigger**: the user uploads a PDF or an image.
- **Code node** builds the model request with a fixed JSON schema: vendor, document type, number, dates, currency, totals, line items, confidence, `needs_review`.
- **HTTP request** to OpenRouter with `temperature: 0` and a JSON response, so the output is data, not prose.
- **Google Sheets**: clean invoices go to the `Invoices` tab. Anything flagged goes to `Needs review` with a `review_reason` column that says what was wrong.

## Tested on

- A clean, digital PDF: every field extracted correctly and written to `Invoices`.
- A photographed receipt: sent to `Needs review` with "no total amount found" rather than a made-up total.

## How to run it

1. n8n with an OpenRouter API key and a Google Sheets credential.
2. A Google Sheet with two tabs, `Invoices` and `Needs review`.
3. Import the workflow JSON, set the key and the sheet, activate, open the production form URL.

## What is still missing

- It runs on the laptop only. There is no hosted instance for a client to use.
- The form has no authentication. That is fine for a demo and needed before a real client uploads invoices.
- **Included:** `workflows/invoice-extraction.json`, an n8n export you import into your own n8n. It is not a runnable app, and the credentials were removed before publishing: the Authorization and Content-Type header values are placeholders, so set Content-Type to `application/json` and paste your own OpenRouter key into Authorization after importing.
- **To add:** one sample invoice to test with.

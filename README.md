# AI-Powered Invoice & Business Report Automation

An n8n workflow that receives invoice details through a webhook, calculates invoice totals, creates a PDF invoice, emails it to the customer, generates an AI-assisted business report, and stores records in Google Sheets.

## Workflow overview

1. **Invoice & Report Request Webhook** — receives customer and product details.
2. **Normalize Invoice Data** — maps incoming fields into a consistent structure.
3. **Calculate Invoice Amount** — calculates subtotal, tax, total, invoice number, and date using JavaScript.
4. **Save Invoice Data** — appends invoice details to Google Sheets.
5. **Generate Invoice HTML** — creates invoice markup.
6. **Convert Invoice HTML to PDF** — sends the HTML to PDFShift and receives a PDF binary file.
7. **Send Invoice PDF to Customer** — emails the PDF as an attachment.
8. **Generate AI Business Report** — uses GPT-4o-mini to summarize the transaction and provide business insights.
9. **Save Business Report** — appends the AI-generated report to Google Sheets.

## Technologies

- n8n Cloud
- JavaScript (n8n Code node)
- OpenAI GPT-4o-mini
- Google Sheets
- Gmail
- PDFShift API
- Webhook / HTTP Request

## Expected webhook input

Send a `POST` request to the workflow's webhook with JSON similar to:

```json
{
  "customer_name": "Sample Customer",
  "customer_email": "customer@example.com",
  "product_name": "Laptop",
  "quantity": 2,
  "unit_price": 45000,
  "tax_rate": 18
}
```

Example calculation:
- Subtotal: 90,000
- Tax (18%): 16,200
- Total: 106,200

Use test data and an email address you control when testing.

## Setup notes

This is a **sanitized portfolio template**, not a ready-to-run workflow. Before importing/running it:

1. Import the JSON into your n8n workspace.
2. Reconnect your own Google Sheets, Gmail, and OpenAI credentials in n8n.
3. Replace the Google Sheets document IDs and tab names with your own.
4. Add your own PDFShift API key securely in the HTTP Request node (prefer n8n credentials or another secret-management method; do not hardcode it in a public workflow export).
5. Confirm the Gmail recipient expression points to the customer email field.
6. Check the Google Sheets column headers match the workflow mappings.
7. Run an end-to-end test with sample data before enabling the workflow.

## Security

- Never commit API keys, OAuth tokens, passwords, customer data, or private spreadsheet IDs.
- The included workflow JSON uses placeholders for secrets and spreadsheet identifiers.
- Keep the workflow inactive until credentials and test data are configured.

## Current project status

The workflow was manually executed with test data in the creator's n8n environment. The PDF output and email delivery were reported as successful. This repository contains a sanitized configuration template; users must reconnect their own services and verify the full workflow in their own environment.

## Repository structure

```text
AI-Invoice-Business-Report-Automation/
├── README.md
├── workflow-sanitized.json
└── screenshots/
    └── Workflow.png
```

Add a screenshot of your own n8n workflow to `screenshots/Workflow.png` before publishing if you want the README to display it.

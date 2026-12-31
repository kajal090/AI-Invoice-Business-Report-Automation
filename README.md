# 🧾 AI-Powered Invoice & Business Report Automation

An automated invoice generation and business reporting workflow built using **n8n Cloud, OpenAI GPT-4o-mini, Google Sheets, Gmail, and PDFShift API**.

This project automates invoice calculations, generates PDF invoices, emails them to customers, and creates AI-powered business reports.

## 📌 Project Overview

Managing invoices and preparing business reports manually can take time and effort.

This project automates the complete process. When invoice details are submitted through a webhook, the workflow automatically:

- Receives customer and product information.
- Calculates subtotal, tax, and total invoice amount.
- Saves invoice details in Google Sheets.
- Generates an invoice in HTML format.
- Converts the HTML invoice into a PDF.
- Sends the PDF invoice to the customer's email.
- Uses AI to generate a business report.
- Saves the generated report in Google Sheets.

## 📸 Workflow Screenshot

![AI Invoice and Business Report Automation Workflow](Invoice_and_business_report.png)

## ✨ Key Features

- **Automated Invoice Calculation:** Calculates subtotal, tax, and final invoice amount.
- **PDF Invoice Generation:** Creates professional PDF invoices using PDFShift API.
- **Email Automation:** Automatically sends invoice PDFs to customers through Gmail.
- **Google Sheets Integration:** Stores invoice and business report data.
- **AI-Powered Business Reports:** Uses OpenAI GPT-4o-mini to analyze transaction information.
- **Automated Workflow:** Connects all steps using n8n Cloud.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n Cloud | Workflow automation |
| OpenAI GPT-4o-mini | AI business report generation |
| Google Sheets | Invoice and report storage |
| Gmail | Sending invoice PDFs |
| PDFShift API | HTML to PDF conversion |
| JavaScript | Invoice calculations and HTML generation |
| Webhook | Receiving invoice details |

## 🔄 Workflow Architecture

The workflow contains the following nodes:

1. **Invoice & Report Request Webhook** – Receives invoice information.
2. **Normalize Invoice Data** – Organizes customer and product details.
3. **Calculate Invoice Amount** – Calculates subtotal, tax, and total amount.
4. **Save Invoice Data** – Stores invoice information in Google Sheets.
5. **Generate Invoice HTML** – Creates the invoice layout.
6. **Convert Invoice HTML to PDF** – Converts the invoice into a PDF file.
7. **Send Invoice PDF to Customer** – Emails the PDF invoice to the customer.
8. **Generate AI Business Report** – Generates business insights using OpenAI.
9. **Save Business Report** – Stores the AI-generated report in Google Sheets.

## 📥 Sample Input

The workflow accepts invoice details in JSON format:

```json
{
  "customer_name": "Rahul Sharma",
  "customer_email": "rahul@example.com",
  "product_name": "Laptop",
  "quantity": 2,
  "unit_price": 45000,
  "tax_rate": 18
}
```

## 🧮 Invoice Calculation Example

For the sample input:

- Product: Laptop
- Quantity: 2
- Unit Price: ₹45,000
- Tax Rate: 18%

| Description | Amount |
|---|---:|
| Subtotal | ₹90,000 |
| Tax (18%) | ₹16,200 |
| **Total Amount** | **₹1,06,200** |

The workflow calculates these values automatically.

## 🤖 AI Business Report

OpenAI GPT-4o-mini analyzes the invoice and generates a structured business report containing:

1. **Transaction Summary** – Overview of the transaction.
2. **Revenue Analysis** – Analysis of total revenue.
3. **Tax Summary** – Tax calculation details.
4. **Business Insights** – Useful observations from transaction data.
5. **Recommendations** – AI-generated suggestions for business improvement.

The generated report is saved in Google Sheets for future reference.

## ⚙️ Setup Instructions

1. Import `workflow-sanitized.json` into your n8n Cloud account.
2. Configure your Google Sheets credentials.
3. Connect your Gmail account.
4. Add your own OpenAI credentials.
5. Configure your PDFShift API key.
6. Replace the placeholder Google Sheets IDs and sheet tab names.
7. Test the workflow using sample invoice data.
8. Configure the webhook and verify the generated invoice and business report.

**Note:** The shared workflow JSON is a sanitized template. Credentials and API keys must be configured separately before running it.

## 🔐 Security

- API keys and credentials are not included in this repository.
- Private Google Sheets IDs and personal information have been replaced with placeholders.
- Users must configure their own credentials.
- Never upload API keys, passwords, or OAuth tokens to GitHub.

## 🎯 Learning Outcomes

Through this project, I learned how to:

- Build multi-step automation workflows using n8n.
- Integrate AI models into business automation.
- Perform calculations using JavaScript.
- Generate dynamic HTML invoices.
- Convert HTML documents into PDF files.
- Automate email delivery with Gmail.
- Store and manage business data using Google Sheets.
- Generate AI-powered business insights.

## ✅ Project Status

**Completed and tested with sample data in n8n Cloud.**

The invoice PDF generation and customer email delivery were successfully tested. The AI business report workflow was also executed.

This repository contains a sanitized portfolio template. It is not presented as a production deployment.

---

## 👩‍💻 Author

Created as a portfolio project to demonstrate practical skills in **Agentic AI, workflow automation, API integration, and AI-powered business solutions**.

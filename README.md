# Automate-Lead-Outreach
📌 Automated Lead Outreach — n8n Workflow Documentation

This workflow automates the full pipeline of collecting new leads, enriching data, generating personalized outreach emails, and updating Google Sheets.
It is divided into three major sections, each handling a specific part of the process.

🚀 Workflow Overview

The workflow consists of:

1️⃣ Find New Lead Section (Yellow)
2️⃣ Generate Outreach Email Section (Purple)
3️⃣ Email + Social Enrichment Section (Green)

Below is a breakdown of each section and how they work together.

🟡 1. Find New Lead (Lead Discovery & Filtering)

This section identifies new leads from form submissions and decides whether to contact them.

🔹 Nodes:

On Form Submission (Trigger)
Starts when a new lead submits a form.

Scrape Maps (HTTP Request)
Scrapes location/business information from Google Maps API / external source.

Get Saved (Google Sheet Read)
Loads existing saved leads to avoid duplicates.

Code in JavaScript
Processes & cleans scraped data.

Filter Node
Filters only relevant or valid leads.

Save New Lead (Google Sheet Append)
Saves newly qualified leads into the spreadsheet.

Get New Lead (Read Sheet)
Reads the newly added row to prepare for next steps.

Filter1
Additional filtering for outbound campaigns.

Loop Over Items
Sends filtered leads one-by-one to next module.

🟡 Output

➡️ Cleaned, verified, de-duplicated leads ready for outreach.

🟣 2. Generate Outreach Email (AI-Powered Email Creation)

This section generates personalized outreach emails for each new lead.

🔹 Nodes:

Loop Over Items1
Iterates through each lead.

Google Gemini Chat Model
AI generates a personalized email based on lead data.

Email Generator (Function)
Formats email content into a clean structure.

Send Email (Gmail Node)
Sends personalized outreach email to the lead.

Update Row in Sheet
Saves the email status back to Google Sheets.

🟣 Output

➡️ Automated, AI-generated outreach email sent to each lead
➡️ Tracking stored in Google Sheet.

🟢 3. Email + Social Enrichment (Data Enrichment)

This section enriches lead information and optionally schedules follow-ups.

🔹 Nodes:

Scrape Website Content
Extracts additional contact or business info from the lead’s website.

Extract Info (Function)
Parses data such as email, phone, social links, categories, etc.

Random Delay
Adds human-like behavior to avoid rate limits.

Wait Node
Adds timing for follow-ups or drip campaigns.

Update Row in Sheet
Stores enriched information back in Google Sheet.

🟢 Output

➡️ Lead enriched with website, email, socials, and metadata.

🔗 End-to-End Flow Summary

Lead submits a form.

Lead is scraped, cleaned, filtered, and saved.

Workflow enriches lead information from their website.

Gemini AI generates a personalized email.

Email is sent through Gmail.

Sheets get updated with the latest status.

🧩 Why This Workflow Is Powerful

✔ Fully automated lead discovery
✔ No duplicate outreach
✔ AI-generated personalized emails
✔ Website scraping & enrichment
✔ Google Sheet tracking
✔ Human-like delays to avoid spam filters


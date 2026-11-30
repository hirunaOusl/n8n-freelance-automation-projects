
# Lead Management Automation

## Overview
An automated lead management system built using n8n. It collects customer information through a registration form, stores the details in Google Sheets, and sends an email notification to the business owner using Gmail.

## Workflow
Customer Registration Form → Google Sheets → Gmail Notification

## Technologies Used
- n8n
- Google Forms (n8n Form Trigger)
- Google Sheets
- Gmail
- OAuth 2.0

## Features
- Collects customer name, email, and phone number.
- Automatically stores customer details in Google Sheets.
- Sends email notifications when a new customer registers.
- Reduces manual data entry.
- Improves lead management efficiency.

## Workflow Setup
1. Customer submits the registration form.
2. n8n receives the submitted customer details.
3. Google Sheets automatically stores the information.
4. Gmail sends a notification to the business owner.

## Project Structure
- `workflow.json` – Exported n8n workflow.
- `README.md` – Project documentation.
- `screenshots/` – Workflow screenshots.

## Security
Credentials and OAuth tokens are not included in this repository. Test data should be used when demonstrating the workflow.

## Status
Completed

## Workflow Screenshot

![Workflow Overview](screenshots/workflow-overview.png)
# Email Automation

## Project Description
This project automates sending personalized emails to customers using n8n, Google Sheets, and Gmail.

## Workflow
1. Manual Trigger starts the workflow.
2. Google Sheets retrieves customer records.
3. IF node checks whether the Status is Pending.
4. Gmail sends a personalized email to Pending customers.
5. Google Sheets updates the Status to Sent.

## Key Features
- Automated email sending
- Personalized email messages
- Google Sheets integration
- Prevents duplicate emails using status filtering

## Technologies Used
- n8n
- Google Sheets
- Gmail
- OAuth 2.0

## Workflow Screenshot
![Workflow Overview](screenshots/workflow-overview.png)
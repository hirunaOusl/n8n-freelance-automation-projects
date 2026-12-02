# Advanced Invoice Processing Automation

## Overview
An AI-powered invoice processing workflow built with n8n. It automates supplier invoice extraction, data validation, duplicate detection, database storage, and email notifications.

## Technologies Used
- n8n
- Google Gemini AI
- Google Sheets
- Gmail
- PDF Extraction
- JavaScript

## Workflow Features
- Supplier invoice PDF upload
- Automatic text extraction from PDF
- AI-powered invoice data extraction
- JSON parsing and validation
- Duplicate invoice detection
- Automatic invoice storage in Google Sheets
- Duplicate invoice email notifications
- New invoice approval notifications
- Separate error-handling workflow with email alerts

## Workflow Architecture

### Main Workflow
1. On Form Submission
2. Extract From File
3. AI Invoice Data Extractor
4. Parse Invoice JSON
5. Validate Invoice
6. Check Duplicate Invoice
7. Is Duplicate Invoice?
8. Send Duplicate Notification OR Save New Invoice
9. Send Approval Notification

### Error Handler
- Error Trigger
- Gmail Error Notification

## Testing Results
- Duplicate invoice detection: Successful
- New invoice processing: Successful
- Google Sheets record creation: Successful
- Duplicate notification email: Successful
- Approval notification email: Successful

## Project Structure

07-advanced-invoice-processing-automation/
- invoice-processing-workflow.json
- error-handler-workflow.json
- README.md
- screenshots/
  - workflow-overview.png
  - error-handler.png

## Workflow Screenshots

### 1. Main Workflow – Duplicate Invoice Detection
![Duplicate Invoice Workflow](screenshots/workflow-overview-with-Duplicate.png)

### 2. Main Workflow – New Invoice Processing
![New Invoice Workflow](screenshots/workflow-overview-withoutDuplicate.png)

### 3. Error Handler Workflow
![Error Handler Workflow](screenshots/error-handler.png)
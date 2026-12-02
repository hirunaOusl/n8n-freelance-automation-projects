# Project 06 – AI Data Processing Automation

## Overview
An AI-powered data processing and analysis workflow built using n8n and Google Gemini.

Users can upload CSV files through an online form. The workflow extracts and aggregates the records, analyzes the dataset using AI, and stores a detailed data quality report in Google Sheets.

## Technologies Used
- n8n
- Google Gemini AI
- Google Sheets
- CSV

## Workflow
1. User uploads a CSV file through an n8n form.
2. Extract From File reads the CSV data.
3. Aggregate combines all records into a single dataset.
4. AI Agent analyzes the complete dataset.
5. AI generates a data analysis report.
6. Google Sheets stores the analysis results.

## Key Features
- CSV file upload
- Automatic CSV data extraction
- Multiple record aggregation
- Missing value detection
- Duplicate record detection
- Invalid data identification
- AI-generated data quality recommendations
- Automatic Google Sheets reporting

## Google Sheets Output
- Report ID
- Total Records
- Dataset Summary
- Missing Values
- Duplicate Records
- Invalid Data
- Recommendations
- Full Analysis Report

## Project Purpose
This project demonstrates how AI and workflow automation can simplify data analysis and data quality checking for businesses.

## Workflow Screenshot

![AI Data Processing Automation](screenshots/workflow-overview.png)
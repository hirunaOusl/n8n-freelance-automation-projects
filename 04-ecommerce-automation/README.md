
# Project 04 – E-commerce Order Processing Automation

## Overview
An automated e-commerce order processing workflow built using n8n.

This workflow collects customer orders, generates unique Order IDs, stores order information in Google Sheets, and sends automatic order confirmation emails using Gmail.

## Technologies Used
- n8n
- Google Forms (n8n Form Trigger)
- Google Sheets
- Gmail
- Workflow Automation

## Workflow Steps
1. Customer submits an order through an online form.
2. Customer details and product information are collected.
3. A unique Order ID is generated.
4. Order details are saved in Google Sheets.
5. Order status is set to Pending.
6. An order confirmation email is automatically sent to the customer.

## Order Information
- Order ID
- Customer Name
- Customer Email
- Product Name
- Quantity
- Delivery Address
- Order Status
- Order Date

## Key Features
- Automated order collection
- Unique Order ID generation
- Automatic order tracking record
- Google Sheets integration
- Automatic customer email notifications

## Workflow Screenshot

![E-commerce Order Processing Workflow](screenshots/workflow-overview.png)

## Workflow File
`workflow.json`

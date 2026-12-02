# AI Customer Support Automation

## Overview

This project is an AI-powered customer support automation system built using n8n and Google Gemini.

It helps customers get instant answers to frequently asked questions and forwards unanswered inquiries to a human support team through Gmail with customer permission.

## Technologies Used

- n8n
- Google Gemini AI
- Gmail API
- AI Agent
- Simple Memory

## Features

- AI-powered customer support
- Automated FAQ responses
- Delivery and payment information
- Return and refund information
- Handles unknown product questions
- Requests customer permission before forwarding inquiries
- Sends customer inquiries to support through Gmail
- Maintains conversation context using Simple Memory

## Workflow

1. Customer sends a message through the chat interface.
2. AI Agent receives the message.
3. Google Gemini processes the question.
4. AI answers using the available FAQ information.
5. If the answer is unavailable, AI offers human support.
6. After customer permission, Gmail sends the original inquiry to the support team.
7. AI confirms successful forwarding.

## Demo Store

TechStore – Online Shopping Store

## Project Status

Completed and tested.

## Workflow Screenshot

![AI Customer Support Workflow](screenshots/workflow-overview.png)
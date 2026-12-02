# Project 05 – AI Social Media Content Automation

## Overview
An AI-powered social media content generation workflow built using n8n and Google Gemini.

Users can submit business details and post requirements through an n8n form. AI generates a professional social media caption and relevant hashtags automatically.

## Technologies Used
- n8n
- Google Gemini AI
- Google Sheets

## Workflow
1. User submits a social media content request.
2. n8n Form Trigger collects the information.
3. AI Agent processes the request using Google Gemini.
4. AI generates a caption and relevant hashtags.
5. Google Sheets stores the generated content and business details.

## Form Fields
- Business Name
- Social Media Platform
- Business Type
- Post Topic
- Tone of Voice
- Call to Action

## Google Sheets Output
- Business Name
- Platform
- Business Type
- Post Topic
- Tone
- Caption
- Hashtags

## Key Features
- Automated AI content generation
- Platform-specific content
- Customizable writing tone
- Relevant hashtag generation
- Automatic Google Sheets storage

## Project Purpose
This project demonstrates how AI and workflow automation can simplify social media content creation for businesses.

## Workflow Screenshot

![ai-social-media-content-automation](screenshots/workflow-overview.png)

## Workflow File
`workflow.json`

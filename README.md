# Automated Student Enrollment Status Responder (Make + OpenAI)

An AI-powered workflow built in **Make.com** that automatically captures student enrollment form submissions, generates personalized status emails using **OpenAI**, and delivers them via **Gmail**.

## Workflow Overview
1. **Trigger (`Google Sheets - Watch New Rows`):** Detects new student enrollment entries submitted through Google Forms (`Timestamp`, `Name`, `Age`, `Email`).
2. **AI Processing (`OpenAI - Simple text prompt`):** Generates a personalized student enrollment confirmation/status message.
3. **Action (`Gmail - Send an email`):** Automatically sends the email to the student's inbox.
![Uploading image.png…]()

## Files Included
- `blueprint.json` — Exported Make scenario blueprint (ready to import).
- Workflow execution screenshot showing successful runs.

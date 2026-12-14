# Interview and Project Email Alerts (n8n)

An n8n workflow that checks Gmail twice a day (10 AM and 5 PM IST), uses Gemini to pick out real interview calls and project offers, adds dated ones to Google Calendar and emails an alert to a second address.

## Flow

1. Schedule trigger (10 AM and 5 PM)
2. Fetch matching emails from Gmail
3. Skip emails already processed
4. Classify each email with Gemini
5. Add a calendar event if date and time are present
6. Send an email alert

## Setup

1. Run n8n (self-hosted) and import `workflow.json`.
2. Add credentials: Gmail OAuth2, Google Calendar OAuth2, and a Header Auth credential (`x-goog-api-key`) with a Gemini API key.
3. Replace `your-email@example.com` (calendar) and `your-second-email@example.com` (alerts).
4. Set the workflow timezone and publish.

## Notes

- Email text is sent to Google's Gemini API.
- AI can make mistakes, so confirm interview times in the original email.

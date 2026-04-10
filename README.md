# NERVE Real Estate v2 — VS Code Edit Guide

Use **Cmd+F** in VS Code to find each comment label below.

## Quick Edit Reference

| What to change | Search for |
|---|---|
| Company logo name | `EDIT: logo name` |
| Hero headline | `EDIT: headline` |
| Hero background photo | `EDIT: hero main image` |
| Phone number (nav + href) | `EDIT: change phone number` |
| Telegram bot username | `EDIT: change Telegram bot username` |
| YouTube video | `EDIT: replace VIDEO_ID` |
| Location names & prices | `EDIT: location names, prices` |
| Location card photos (4) | `EDIT: replace each Unsplash URL` |
| Budget ranges in form | `EDIT: budget ranges` |
| Map coordinates | `EDIT: coordinates` |
| Email address | `EDIT: email` |
| Webhook URL | `WEBHOOK URL` |
| Footer year | `EDIT: year` |
| All colors | `DESIGN TOKENS` |

## How to swap YouTube video
1. Go to your YouTube video
2. Copy the part after `?v=` in the URL — that's your VIDEO_ID
3. Search `VIDEO_ID` in index.html and replace it

## Deploy to Netlify
1. netlify.com → Add new site → Deploy manually
2. Drag the entire `nerve-v2/` folder onto the deploy box
3. Live in under 60 seconds

## Webhook payload (what the form sends to n8n)
```json
{
  "source": "website_form",
  "firstName": "...",
  "lastName": "...",
  "fullName": "...",
  "phone": "...",
  "email": "...",
  "budget": "LEKKI",
  "location": "LEKKI",
  "timeline": "immediately",
  "notes": "...",
  "submittedAt": "22/03/2025, 10:30:00 AM"
}
```

Built by The Brand Nerve — thebrandnerve@gmail.com

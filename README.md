# 📞 Inbound Calling AI Agent

> AI voice agent powered by Vapi + n8n — answers calls, collects customer info, saves to Google Sheets, and creates calendar appointments automatically.

## 🔥 What It Does

Customer calls → Vapi AI voice agent handles the conversation → extracts name, phone, address, issue, appointment date/time → saves to Google Sheets → creates Google Calendar event → responds with success. Zero human needed.

## 🧠 How It Works

| Step | What Happens |
|------|-------------|
| 1 | Vapi AI handles inbound call, collects data via voice |
| 2 | Vapi sends tool call to n8n webhook with extracted data |
| 3 | n8n validates: name + phone + appointment date required |
| 4 | Checks if customer already exists in Google Sheets |
| 5 | Existing customer → row updated / New customer → row appended |
| 6 | Appointment date + time converted to ISO format |
| 7 | Google Calendar event created with full details |
| 8 | Success response sent back to Vapi |

## 🛠️ Built With

- **Vapi AI** — voice agent (inbound call handling)
- **n8n** — backend automation workflow
- **Google Sheets API** — CRM / data storage
- **Google Calendar API** — appointment booking
- **JavaScript (Code node)** — data parsing + time conversion

## 📋 Setup

1. Import `AI_CALLING_AGENT.json` into your n8n instance
2. Add credentials: Google Sheets OAuth2, Google Calendar OAuth2
3. In Vapi dashboard → create assistant → set tool webhook URL to your n8n webhook
4. Configure Vapi tool with these fields: `name`, `phone`, `address`, `issue`, `summary`, `appointment_date`, `appointment_time`, `status`
5. Activate workflow

## 💡 Key Features

- Handles both new and returning customers (upsert logic)
- Parses 12-hour time format (AM/PM) → converts to ISO for calendar
- Missing data fallback — incomplete calls handled separately
- Returns clean JSON response to Vapi confirming booking

## 📁 Files

| File | Description |
|------|-------------|
| `AI_CALLING_AGENT.json` | Complete n8n workflow — ready to import |

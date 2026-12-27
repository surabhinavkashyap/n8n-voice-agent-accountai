# AccountAI Voice Agent Backend (Ed Donner Week 2)

Backend automation workflow built with **n8n** to power the **AccountAI** conversational voice agent using **ElevenLabs Conversational AI** and **Twilio**.

## Architecture

The voice agent handles inbound/outbound phone calls via Twilio and ElevenLabs, invoking n8n webhook tools during the conversation to log deals in Google Sheets, book demo meetings in Google Calendar, and send HTML confirmation emails via Gmail.

```
Twilio Phone Number <──> ElevenLabs Voice Agent
                                │
                                ▼ (HTTP POST)
                   [1. ElevenLabs Tool Webhook]
                     Path: /accountai-voice-tool
                                │
                                ▼
                   [2. Route Voice Tool Action]
                   Switch on: {{ $json.body.tool_name }}
                     ├── "record_deal_tool"
                     │     ▼
                     │   [3. Record Deal in CRM] (Google Sheets: Append Row)
                     │     ▼
                     │   [4. Confirm Deal Recorded] (Respond to Webhook)
                     │
                     └── "schedule_demo_tool"
                           ▼
                         [5. Schedule Demo Meeting] (Google Calendar: Create Event)
                           ▼
                         [6. Send Demo Confirmation] (Gmail: Send HTML Email)
                           ▼
                         [7. Confirm Demo Scheduled] (Respond to Webhook)
```

### Workflow Nodes

1. **ElevenLabs Tool Webhook** (`n8n-nodes-base.webhook`): Listens for `POST` requests at `/webhook/accountai-voice-tool` with `Authentication: None` and `Respond: Using 'Respond to Webhook' Node`.
2. **Route Voice Tool Action** (`n8n-nodes-base.switch`): Routes requests based on `{{ $json.body.tool_name }}`.
3. **Record Deal in CRM** (`n8n-nodes-base.googleSheets`): Appends a new row to the configured CRM Google Sheet (`YOUR_GOOGLE_SHEET_ID`).
4. **Confirm Deal Recorded** (`n8n-nodes-base.respondToWebhook`): Returns a JSON response instructing the agent to ask for a 2pm EET business-day demo slot.
5. **Schedule Demo Meeting** (`n8n-nodes-base.googleCalendar`): Creates a 1-hour calendar event on `YOUR_GOOGLE_CALENDAR_ID`.
6. **Send Demo Confirmation** (`n8n-nodes-base.gmail`): Sends an HTML confirmation email (`AccountAI Demo Confirmation`) to the customer's email address.
7. **Confirm Demo Scheduled** (`n8n-nodes-base.respondToWebhook`): Returns a JSON confirmation message to the ElevenLabs agent.

---

## Webhook Tool Schemas

**Endpoint:** `POST https://<your-n8n-instance>/webhook/accountai-voice-tool`

### 1. `record_deal_tool`

Logs a qualified lead/deal into the Google Sheets CRM.

**Request Body:**
```json
{
  "tool_name": "record_deal_tool",
  "customer_name": "Jane Doe",
  "company": "Acme Corp",
  "email": "jane@acme.com",
  "deal_value": "5000",
  "notes": "Interested in AccountAI enterprise plan"
}
```

**Response Body:**
```json
{
  "result": "Deal recorded for Jane Doe. Ask which 2pm EET business-day slot they prefer for the demo."
}
```

### 2. `schedule_demo_tool`

Creates a Google Calendar event and sends a Gmail confirmation to the customer.

**Request Body:**
```json
{
  "tool_name": "schedule_demo_tool",
  "customer_name": "Jane Doe",
  "email": "jane@acme.com",
  "preferred_slot": "Thursday at 2pm EET"
}
```

**Response Body:**
```json
{
  "result": "Demo scheduled for Jane Doe at Thursday at 2pm EET. Thank them for their interest and let them know AccountAI will be in touch."
}
```

---

## ElevenLabs & Twilio Setup

### 1. Twilio Setup
1. Purchase or select a voice-enabled phone number in the [Twilio Console](https://console.twilio.com/).
2. In ElevenLabs, navigate to **Conversational AI -> Phone Numbers** and import your Twilio number using your **Twilio Account SID** and **Auth Token**.
3. Assign the imported Twilio number to your AccountAI ElevenLabs agent.

### 2. ElevenLabs Conversational AI Setup
1. Create a new agent in **ElevenLabs Conversational AI** and configure its system prompt to collect customer details, record the deal, and offer 2pm EET business-day demo slots.
2. Add two **Webhook (Server) Tools** pointing to your active n8n production webhook URL (`https://<your-n8n-instance>/webhook/accountai-voice-tool`) using method `POST`:
   - `record_deal_tool`: Include `tool_name` (constant `"record_deal_tool"`), `customer_name`, and any CRM fields.
   - `schedule_demo_tool`: Include `tool_name` (constant `"schedule_demo_tool"`), `customer_name`, `email`, and `preferred_slot`.

### 3. n8n Workflow Setup
1. Download or copy `workflow.json` from this repository and import it into your n8n workspace (**Workflows -> Import from File**).
2. Configure OAuth2 credentials in n8n for:
   - **Google Sheets** (`Record Deal in CRM`)
   - **Google Calendar** (`Schedule Demo Meeting`)
   - **Gmail** (`Send Demo Confirmation`)
3. Replace the placeholder values in the imported workflow:
   - `YOUR_GOOGLE_SHEET_ID` and `YOUR_SHEET_NAME` in **Record Deal in CRM**
   - `YOUR_GOOGLE_CALENDAR_ID` in **Schedule Demo Meeting**
4. Save and **Activate** the workflow so the production webhook URL is live.

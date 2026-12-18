# Automated Restaurant Feedback & AI Triage System

An event-driven **n8n** workflow paired with a bilingual (English/Arabic) customer feedback web form that validates survey responses, scores 10 service criteria, logs records to Google Sheets, sends tiered HTML email notifications, triages negative reviews with a **Groq LLM**, and sends **Telegram** error alerts in the `Africa/Cairo` timezone.

---

## Key Features

- **Bilingual Feedback Form (`Automated_Restaurant_Feedback_Page.html`):** Collects customer name, email, and `Yes`/`No` answers across 10 restaurant experience criteria with a live completion progress bar and `POST` submission to the n8n webhook.
- **Validation & Scoring (`Validate Data` & `Calculate Score`):** Enforces required name, valid email format, and strict `yes`/`no` inputs; formats timestamps in `Africa/Cairo` (`YYYY-MM-DD HH:mm:ss`); computes `Total Score` (`0`–`10`); classifies `Positive Feedback` (`> 5`) vs. `Negative Feedback` (`<= 5`); and extracts `Areas to Improve`.
- **Customer & Management Email Routing (SMTP):**
  - **`Feedback Thanks`:** Sends an English/Arabic thank-you confirmation email to the customer.
  - **`Score = 10` (`Positive Admin Email (10/10)`):** Sends a full-score report to management when all 10 criteria are met.
  - **`Positive Admin Email` (`6–9/10`):** Sends a positive feedback report to management along with `Areas to Improve`.
  - **`Negative Admin Email` (`<= 5/10`):** Runs `AI Analysis` (`chainLlm` + `Groq Chat Model` using `openai/gpt-oss-120b`) to produce a structured management report, converts Markdown bolding to HTML `<strong>`, and emails management.
- **Google Sheets Logging & Telegram Error Alerting:** Appends structured rows in `Google Sheets – Save Feedback` (with `retryOnFail`) and triggers `Error Message` via Telegram on workflow errors using `Africa/Cairo` timestamps.

---

## Workflow Architecture

```text
Automated_Restaurant_Feedback_Page.html (POST JSON)
  │
  ▼
Webhook (/webhook/restaurant-survey)
  │
  ▼
Validate Data (Code)
  │
  ▼
Calculate Score (Code: 0-10 score, Feedback Type, Areas to Improve, Cairo timestamp)
  │
  ▼
Feedback Thanks (SMTP Email)
  │
  ▼
Google Sheets – Save Feedback (Append Row, Retry on Fail)
  │
  ▼
IF – Score (Total Score > 5)
  ├── TRUE  ──▶ Score = 10?
  │               ├── TRUE  ──▶ Positive Admin Email (10/10) (SMTP Email)
  │               └── FALSE ──▶ Positive Admin Email (SMTP Email)
  │
  └── FALSE ──▶ AI Analysis (LangChain LLM + Groq Chat Model)
                  │
                  ▼
                Negative Admin Email (SMTP Email)

Error Trigger ──▶ Error Message (Telegram Alert in Africa/Cairo time)
```

---

## Survey Criteria (`Q1`–`Q10`)

| Question | Criterion | Scoring |
| :--- | :--- | :--- |
| `Q1` | Food Quality | `Yes` = 1, `No` = 0 |
| `Q2` | Food Freshness | `Yes` = 1, `No` = 0 |
| `Q3` | Menu Variety | `Yes` = 1, `No` = 0 |
| `Q4` | Staff Friendliness & Professionalism | `Yes` = 1, `No` = 0 |
| `Q5` | Service Speed | `Yes` = 1, `No` = 0 |
| `Q6` | Cleanliness | `Yes` = 1, `No` = 0 |
| `Q7` | Atmosphere | `Yes` = 1, `No` = 0 |
| `Q8` | Pricing Value | `Yes` = 1, `No` = 0 |
| `Q9` | Special Requests | `Yes` = 1, `No` = 0 |
| `Q10` | Recommendation | `Yes` = 1, `No` = 0 |

---

## Expected Webhook Payload

```json
{
  "customerName": "Jane Doe",
  "customerEmail": "jane.doe@example.com",
  "q1": "Yes",
  "q2": "Yes",
  "q3": "Yes",
  "q4": "No",
  "q5": "Yes",
  "q6": "Yes",
  "q7": "No",
  "q8": "Yes",
  "q9": "Yes",
  "q10": "No"
}
```

---

## Setup & Configuration

1. **Import the Workflow:** Open n8n, go to **Workflows → Import from File**, and import `Automated_Restaurant_Feedback.json`.
2. **Connect Credentials & IDs:**
   - **SMTP:** Attach your SMTP credential and set sender/recipient email addresses on `Feedback Thanks`, `Positive Admin Email (10/10)`, `Positive Admin Email`, and `Negative Admin Email`.
   - **Google Sheets:** Connect your Google Sheets credential and select your target spreadsheet and sheet tab in `Google Sheets – Save Feedback`.
   - **Groq:** Attach your Groq API credential on `Groq Chat Model`.
   - **Telegram:** Attach your Telegram Bot credential and set `chatId` on `Error Message`.
3. **Configure the Web Form:** Open `Automated_Restaurant_Feedback_Page.html` and set `N8N_WEBHOOK_URL` to your webhook endpoint.
4. **Activate & Test:** Run a test submission, verify the Google Sheet entry, email notifications, and error alert path, then activate the workflow in n8n.

---

## Repository Structure

```text
Automated_Restaurant_Feedback_N8N/
├── Automated_Restaurant_Feedback.json        # Sanitized n8n workflow export
├── Automated_Restaurant_Feedback_Page.html   # Bilingual customer survey form
├── Restaurant_Feedback.xlsx                  # Sample/logged feedback dataset
├── LICENSE                                   # Repository license
└── README.md                                 # Project documentation
```

---

## Security & Sanitization Note

Before publishing workflow exports, web forms, or datasets publicly, ensure all API keys, credentials, webhook/ngrok URLs, chat/sheet IDs, and personal contact details are replaced with placeholders or anonymized sample records.
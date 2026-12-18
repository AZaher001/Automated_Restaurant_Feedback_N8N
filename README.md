# Automated Restaurant Feedback & AI Triage System

An event-driven **n8n** workflow paired with a bilingual (English/Arabic) customer feedback web form that validates survey responses, scores 10 service criteria, logs records to Google Sheets, sends tiered HTML email notifications, triages negative reviews with a **Groq LLM**, and sends **Telegram** error alerts in the `Africa/Cairo` timezone[cite: 2, 4, 5, 7].

---

## Key Features

- **Bilingual Feedback Form (`Automated_Restaurant_Feedback_Page.html`):** Collects customer name, email, and `Yes`/`No` answers across 10 restaurant experience criteria with a live completion progress bar and `POST` submission to the n8n webhook[cite: 4, 6].
- **Validation & Scoring (`Validate Data` & `Calculate Score`):** Enforces required name, valid email format, and strict `yes`/`no` inputs; formats timestamps in `Africa/Cairo` (`YYYY-MM-DD HH:mm:ss`); computes `Total Score` (`0`–`10`); classifies `Positive Feedback` (`> 5`) vs. `Negative Feedback` (`<= 5`); and extracts `Areas to Improve`.
- **Customer & Management Email Routing (SMTP):**
  - **`Feedback Thanks`:** Sends an English/Arabic thank-you confirmation email to the customer.
  - **`Score = 10` (`Positive Admin Email (10/10)`):** Sends a full-score report to management when all 10 criteria are met.
  - **`Positive Admin Email` (`6–9/10`):** Sends a positive feedback report to management along with `Areas to Improve`.
  - **`Negative Admin Email` (`<= 5/10`):** Runs `AI Analysis` (`chainLlm` + `Groq Chat Model` using `openai/gpt-oss-120b`) to produce a structured management report, converts Markdown bolding to HTML `<strong>`, and emails management.
- **Google Sheets Logging & Telegram Error Alerting:** Appends structured rows in `Google Sheets – Save Feedback` (with `retryOnFail`) and triggers `Error Message` via Telegram on workflow errors using `Africa/Cairo` timestamps[cite: 2].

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

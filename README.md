# AI Email Assistant — n8n

A local-first AI email triage system built with n8n. It monitors Gmail, analyzes each new email with an LLM, records structured decisions, alerts on important messages, prepares reply drafts for review, sends a daily inbox summary, and includes a separate evaluation pipeline plus centralized error handling.

> The repository contains sanitized n8n workflow templates. Credentials, personal identifiers, Google Sheet IDs, Telegram chat IDs, n8n instance IDs, workflow IDs, and Data Table IDs have been removed or replaced with placeholders.

## Main workflow

![Main email triage workflow](docs/screenshots/main-workflow.png)

The live workflow:

1. Polls Gmail for new messages.
2. Checks Google Sheets to avoid processing the same email twice.
3. Retrieves the full message.
4. Sends only the required email fields to the LLM.
5. Enforces a structured output schema.
6. Applies deterministic post-LLM guardrails.
7. Stores the analysis in Google Sheets.
8. Sends a Telegram alert for important messages.
9. Creates a Gmail reply draft when a written reply is required.
10. Leaves the final send decision to the user.

## Key design decisions

### Structured AI output

The model returns a fixed schema containing:

- `category`
- `priority`
- `attention_type`
- `importance_reason`
- `summary`
- `action_required`
- `action_summary`
- `deadline`
- `reply_required`

This makes downstream automation deterministic instead of relying on free-form model text.

### Deterministic guardrail

Promotional and spam messages are normalized after the LLM so artificial marketing urgency cannot create a false urgent alert:

```text
promotion / spam
→ priority: low
→ attention_type: ignore
→ action_required: false
→ deadline: empty
→ reply_required: false
```

This guardrail was added after a real promotional email was correctly classified as `promotion` but incorrectly assigned high priority because the offer had an expiration date.

### Human-in-the-loop replies

The system never automatically sends an AI-written email. When a reply is required, it creates a Gmail draft for manual review.

### Duplicate protection

Before running the AI analysis, the workflow checks the tracking sheet using the Gmail message ID. Already-processed messages are skipped.

### Error handling

Production workflows can point to a dedicated error workflow that records failure details and sends a Telegram alert.

## Supporting workflows

### Daily summary

![Daily summary workflow](docs/screenshots/daily-summary.png)

Runs on a schedule and summarizes emails processed during the previous 24 hours into:

- Act now
- Read soon
- Reference
- Ignored
- Reply required
- Emails with deadlines

Long Telegram messages are split below Telegram's message-size limit.

### Evaluation workflow

![Evaluation workflow](docs/screenshots/evaluation-workflow.png)

The evaluation workflow is intentionally separated from the live Gmail path. It:

- fetches synthetic labeled test cases,
- removes expected labels before model inference,
- evaluates the same structured fields used in production,
- applies the same deterministic guardrail as the live workflow,
- records field-level metrics,
- stores actual outputs and evaluation results.

The current evaluation pipeline also calculates `exact_case_match` for future runs.

### Evaluation dataset seeding

![Evaluation dataset seeding workflow](docs/screenshots/seed-evaluation-dataset.png)

A manual workflow creates 20 synthetic test cases covering career, education, finance, meetings, security, account events, shopping, travel, personal mail, newsletters, promotions, and spam.

### Error handler

![Error handler workflow](docs/screenshots/error-handler.png)

Captures workflow failures, records the failed workflow/node and error message, and sends an alert through Telegram.

## Evaluation

The archived `v4` evaluation run used:

- Model: `openai/gpt-oss-20b`
- Test cases: 20
- Evaluated fields per case: 6
- Field checks: 120
- Matching field checks: 115
- Field-level accuracy: **95.8%**

![Selected evaluation metrics](docs/screenshots/evaluation-metrics.png)

The archived result above was produced before the later deterministic promotion/spam guardrail was added. The project does not claim a new post-guardrail evaluation score until the evaluation suite is run again.

## Tech stack

- n8n
- Gmail OAuth
- Groq
- `openai/gpt-oss-20b`
- Google Sheets
- Telegram Bot API
- n8n Data Tables
- JavaScript Code nodes
- Structured Output Parser

## Repository structure

```text
.
├── README.md
├── workflows/
│   ├── ai-email-triage-and-request-tracker.json
│   ├── ai-email-daily-summary.json
│   ├── ai-email-triage-evaluation.json
│   ├── seed-email-evaluation-dataset.json
│   └── email-triage-error-handler.json
└── docs/
    └── screenshots/
        ├── main-workflow.png
        ├── daily-summary.png
        ├── evaluation-workflow.png
        ├── seed-evaluation-dataset.png
        ├── error-handler.png
        └── evaluation-metrics.png
```

## Setup

1. Run n8n and import the five JSON files from `workflows/`.
2. Reconnect your own Gmail, Google Sheets, Groq, and Telegram credentials.
3. Create or select a Google Sheet for the request tracker and error log.
4. Replace the placeholder Google Sheet and sheet-tab references in the imported nodes.
5. Create the two n8n Data Tables used by the evaluation workflow:
   - `AI Email Evaluation Dataset`
   - `AI Email Evaluation Results`
6. Re-select those Data Tables in the evaluation and seed workflows.
7. Set your Telegram chat ID in the Telegram nodes.
8. Set the workflow timezone to your preferred timezone. The original project uses `Asia/Riyadh`.
9. In Workflow Settings, configure `Email Triage - Error Handler` as the Error Workflow for:
   - the main triage workflow,
   - the daily summary workflow,
   - the evaluation workflow.
10. Review all nodes and credentials before activation.
11. Activate/publish only:
   - `AI Email Triage and Request Tracker`
   - `AI Email Daily Summary`
   - `Email Triage - Error Handler`

Keep the evaluation and dataset-seeding workflows manual unless you intentionally want to run tests.

## Public-repository safety

The workflow files in this repository are sanitized templates. They intentionally do **not** contain:

- OAuth credentials or tokens
- Groq API keys
- Telegram credentials
- Telegram chat ID
- Google Sheet ID
- n8n instance ID
- workflow IDs
- generated webhook IDs
- Data Table IDs

All exported templates are also set to `active: false` so importing the repository cannot start processing email automatically.

## Notes

This project was built as a local self-hosted learning project while following production-oriented practices such as structured outputs, deterministic guardrails, duplicate detection, human approval for outbound email, isolated evaluation, retry behavior, and centralized error handling.

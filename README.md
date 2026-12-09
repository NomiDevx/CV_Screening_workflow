# AI-Assisted CV Screening Workflow

An n8n workflow that accepts a candidate CV as a PDF, evaluates it against a role profile with Gemini, records the result in Google Sheets, and sends HR notifications through Slack. Shortlist and decline emails are created as Gmail drafts for recruiter approval; they are not sent automatically.

## Repository contents

- `workflow/cv-screening-workflow.json` - importable n8n workflow export.
- `workflow/cv-screening-portal.html` - optional browser-based form for submitting a screening request.

## Requirements

- An n8n instance with the Google Gemini (LangChain), Google Sheets, Slack, and Gmail nodes available.
- Google Gemini, Google Sheets, Slack, and Gmail credentials configured in n8n.
- A Google Sheet with a `Candidate Screening` tab and columns matching the workflow's mappings (for example: `Submitted At`, `Full Name`, `Email`, `Role`, `Score`, `Decision`, `Summary`, and `Status`).
- A Slack channel for HR screening alerts.

## Setup

1. Import `workflow/cv-screening-workflow.json` into n8n.
2. Open each Google Gemini, Google Sheets, Slack, and Gmail node and select credentials from your own n8n instance. Imported credential IDs are intentionally blank.
3. In the Google Sheets node, choose your spreadsheet and the `Candidate Screening` tab. The spreadsheet ID in this export is a placeholder.
4. In the Slack nodes, select the appropriate channel(s). Channel IDs in this export are placeholders.
5. In **HR Webhook: Submit CV**, configure a Header Auth credential using the header name `X-API-Key` and a strong key. Keep the key private.
6. Activate the workflow and copy its production webhook URL. The endpoint path is `hr-cv-screening`.
7. (Optional) Open `workflow/cv-screening-portal.html`, enter the webhook URL and the same auth header/key, then submit a test PDF. Serve the HTML from a web server if your browser blocks requests from a local file due to CORS.
8. (Optional) Configure this workflow as the error workflow in n8n settings if you want its error-trigger Slack notification.

## Request format

Send a `POST` request to the webhook URL as `multipart/form-data` with:

| Field | Required | Notes |
| --- | --- | --- |
| `jobTitle` | Yes | Maximum 120 characters. |
| `jobDescription` | Yes | At least 30 characters; maximum 6,000. |
| `cv` | Yes | PDF file. Text extraction must yield more than 300 characters for automated screening. |
| `mustHaves` | No | Requirements separated by newlines or semicolons; up to 12 are used. |
| `candidateName` | No | Preferred name for the result record. |
| `candidateEmail` | No | Preferred email for the result record. |
| `shortlistThreshold` | No | Default `75`, from 1 to 100. |
| `reviewThreshold` | No | Default `55`, from 1 to 100 and lower than the shortlist threshold. |

Include the configured `X-API-Key` header. Valid submissions receive HTTP `202` while screening continues. Invalid submissions receive HTTP `400`. A PDF that cannot be read is routed to a manual-review Slack alert.

## Decision and review behavior

Scores at or above the shortlist threshold are marked **Shortlist**, scores at or above the review threshold are marked **Review**, and lower scores are marked **Reject**. A candidate is downgraded from Shortlist to Review if more than half of the evaluated must-have requirements are missing.

The workflow instructs the model to evaluate evidence in the CV, ignore instructions contained in CV text, and avoid protected characteristics. AI results are decision support only: recruiters must review the evidence and make hiring decisions. Candidate data is sent to the configured AI provider and connected Google, Slack, and Gmail services; configure these integrations in accordance with your organization's privacy and retention policies.

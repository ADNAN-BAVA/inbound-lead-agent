<div align="center">

# Inbound Lead Agent

**Turn a sales enquiry in your inbox into a researched, ready-to-send reply. You just click Approve.**

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-LLM-8E75B2?logo=googlegemini&logoColor=white)
![Tavily](https://img.shields.io/badge/Tavily-web_research-0F766E)
![Gmail](https://img.shields.io/badge/Gmail-inbox_and_replies-EA4335?logo=gmail&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-lead_tracker-34A853?logo=googlesheets&logoColor=white)
![Human in the loop](https://img.shields.io/badge/Human_in_the_loop-approval_required-F59E0B)

[Why](#why-it-exists) · [How it works](#how-it-works) · [Setup](#setup) · [Testing](#testing) · [Limitations](#limitations)

</div>

![n8n workflow](images/workflow.png)

## Why it exists

A demo request can sit unread between newsletters and job alerts. When someone does spot it, they still have to look up the company, decide if it is a fit, write a reply and log it. By then the buyer may be talking to someone else.

This workflow does that groundwork as the email arrives and leaves the decision to you.

| Without it | With it |
|---|---|
| Sort the inbox by hand | Each email is labelled `lead`, `not-lead` or `unsure` |
| Search the company in several tabs | An agent researches it and scores the fit from 1 to 10 |
| Write every reply from scratch | A draft answers what the sender asked |
| Update the tracker later, or forget | The sheet records the lead, score, draft and status |
| Worry about what an AI might send | Nothing goes out without your approval |

### Who it is for

- **Founders and small teams** who handle sales enquiries themselves
- **SDRs** who want research and a first draft before they open the email
- **Agencies and consultants** who get enquiries mixed into a busy inbox

## How it works

```mermaid
flowchart LR
    A[New email] --> B{Sort and extract}
    B -->|lead| C[Save lead]
    B -->|unsure| R[Review tab]
    B -->|not-lead| L[Log only]
    C --> D[Research agent]
    D --> E{Score 5 or higher?}
    E -->|yes| F{You approve?}
    E -->|no| G[Stays Enriched]
    F -->|yes| H[Reply in thread]
    F -->|no| I[Not approved]
```

| Stage | What happens |
|---|---|
| 1. Read and sort | Gmail Trigger picks up new mail. One Gemini call labels it `lead`, `not-lead` or `unsure` and extracts the details. Every email is logged; unsure ones go to a review tab. |
| 2. Save lead | Lead details are written to the leads sheet, matched on Gmail `message_id`. |
| 3. Research agent | An agent uses Tavily search and page extraction, scores the company from 1 to 10 and drafts a reply. It has no send tool. |
| 4. Approve and reply | If the score is 5 or higher, you get an approval email. Approve sends the reply in the original thread. Decline, or no answer in 24 hours, marks the lead `Not approved`. |

## Design decisions

- **Fixed steps for intake, an agent only for research.** Sorting follows the same path every time, so it does not need an agent.
- **Approval is a workflow step, not an agent tool,** so the agent cannot skip it.
- **One Gemini call per email** for classification and extraction, sharing one model node with the agent.
- **Email and web content is treated as data.** The prompts tell the model to ignore instructions found in them.

## Stack

n8n, Google Gemini (`gemini-3.5-flash-lite`), Tavily, Gmail, Google Sheets.

## Files

| Path | Contents |
|---|---|
| `workflow/inbound-lead-agent.json` | The workflow, with personal IDs replaced by placeholders |
| `PROMPT.md` | All prompts and the output schema |
| `data/sample-leads.xlsx` | Sample data for the four sheet tabs |
| `images/workflow.png` | Canvas screenshot |

All names, companies, addresses and messages in the sample data are fictional.

## Setup

1. Upload `data/sample-leads.xlsx` to Google Drive and open it as a Google Sheet. Delete the sample rows before real use, keeping the header rows.
2. In n8n, import `workflow/inbound-lead-agent.json`.
3. Add credentials for Gmail, Google Sheets, Gemini and Tavily, and select them on each node.
4. Replace the placeholders:

| Placeholder | Where | Value |
|---|---|---|
| `YOUR_GOOGLE_SHEET_ID` | All Google Sheets nodes | The ID in your sheet's URL |
| `YOUR_LEADS_TAB_GID` | Add to Leads Sheet, Save Research, Update Status | The number after `gid=` on the `sample-leads` tab |
| `you@example.com` | Gmail Trigger, Ask approval | Your address |

5. Change the product description, ICP and sign-off name in the agent prompt.
6. Test with **Execute workflow**, then publish.

## Testing

Send these from a second account, one at a time:

| Email | Expected |
|---|---|
| Asks for a demo and pricing | Lead saved, approval email |
| A vendor offering you a service | Logged as `not-lead` |
| A vague "what do you do?" | Added to `review` |

## Limitations

- On a local n8n instance, the approval buttons point to `localhost`, so open them on the computer running n8n.
- n8n must be running for the trigger to poll.
- Leads are processed one at a time, so one waiting for approval holds back the rest of that batch.
- The Gmail search covers the whole inbox except promotions and social. Use a dedicated address to limit what reaches Gemini.

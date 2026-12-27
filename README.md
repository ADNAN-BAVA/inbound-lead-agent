# Inbound Lead Agent

An n8n workflow that reads incoming email, finds sales enquiries, researches the sender's company and drafts a reply. Nothing is sent until a person approves it.

![n8n workflow](images/workflow.png)

## How it works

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

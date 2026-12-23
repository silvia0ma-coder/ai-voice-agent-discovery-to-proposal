# Setup Guide

## 1. Prerequisites
- n8n with **Data Tables** and the AI Agent node
- Google account (Docs, Slides, Drive, Gmail) and a Gemini API key
- OpenRouter API key
- Airtable base and personal access token
- Vapi account and assistant

## 2. Import
n8n > Workflows > **Import from file** > `workflows/ai-voice-agent-discovery-to-proposal.json`. It imports inactive.

## 3. Credentials
| Nodes | Credential |
|---|---|
| Google Docs nodes and the Docs HTTP Request nodes | Google Docs OAuth2 |
| Google Slides nodes | Google Slides OAuth2 |
| Google Drive - Move Proposal to Folder | Google Drive OAuth2 |
| Gmail nodes | Gmail OAuth2 |
| Airtable nodes | Airtable Personal Access Token |
| Google Gemini Chat Model | Google Gemini API |
| OpenRouter Business Research Model | OpenRouter API |

## 4. Research model
Open **OpenRouter Business Research Model** and pick a model that searches the web (for example a Perplexity Sonar model, or a model with OpenRouter's `:online` suffix). Without this, the research and its source links come from model memory and may be wrong. Check the links in your first audits.

## 5. Placeholders
| Placeholder | Value |
|---|---|
| `REPLACE_WITH_LONG_RANDOM_SECRET` | Long random string in the webhook path |
| `YOUR_INQUIRY_FOLDER_ID` | Drive folder for inquiry docs |
| `YOUR_AUDIT_AND_PROPOSAL_FOLDER_ID` | Drive folder for audit and proposal docs |
| `YOUR_SLIDES_FOLDER_ID` | Drive folder for decks |
| `YOUR_DATA_TABLE_ID` | n8n data table |
| `YOUR_AIRTABLE_BASE_ID`, `YOUR_*_TABLE_ID` | Your base and tables (select from the list) |
| `YOUR_FIELD_ID_*` | Refresh the column list in each Airtable node |
| `YOUR_AIRTABLE_USER_ID` | Default contact and task owner |
| `YOUR_ALERT_EMAIL@example.com` | Where failure alerts go |

Replace "Client Discovery Team" in prompts, titles, slides and the follow-up email with your own name.

## 6. Airtable tables
**Clients:** Name, Client Key, Email, Business, Phone, Contact Role, Business Need, Desired Outcome, Current Systems, Follow-up Consent (checkbox), Client Status, Next Follow-up Date (date), Contact Owner (user)

**Calls:** Vapi Call ID, Client (link), Call Date, Discovery Summary, Proposal Status, Google Doc Link, Google Slides Link, Transcript Link (Restricted Drive), Processing Status, Call Type, Business Audit Link, Business Audit Status, Failure Summary

**Follow-up Tasks:** Task, Client (link), Call (link), Task Type, Status, Approval Required (checkbox), Due Date (date), Owner (user)

## 7. n8n data table
Columns: `call_id`, `status`, `started_at` (date/time), `last_execution_id`, `error_message`, `dedupe_key`. Select it in the Idempotency Gate, Record Processing Start, Mark Case Complete and Mark Case Failed nodes.

## 8. Connect Vapi
1. Add **Header Auth** to the webhook node (it ships without authentication).
2. Set the Vapi Server URL to the **production** webhook URL, with the same header.
3. Server messages: `end-of-call-report` only. See [VAPI.md](VAPI.md).

## 9. Follow-up
- Set **Wait - One-day Follow-up** to 1 day (it is set to 1 minute for testing).
- Review the email text. It is sent without manual approval.
- Due dates use the `Africa/Lagos` time zone; change it if needed.

## 10. Test and go live
Send the sample payload or make a test call. Confirm the three documents, the deck, the Airtable rows and a `COMPLETE` state row. Then publish.

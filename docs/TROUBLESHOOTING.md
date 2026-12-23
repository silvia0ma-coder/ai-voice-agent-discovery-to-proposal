# Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Nothing runs after a call | Vapi uses the `webhook-test` URL, or workflow not published | Use the production URL and publish |
| Re-sent call does nothing | Call ID already in the data table | Delete that row, or use a new call ID |
| Audit stage fails | Missing headings or citations, or output cut off at the 1,500 token limit | Use a web-search model; raise Max Tokens |
| Audit links are dead or invented | Research model has no web search | Change the model (SETUP step 4) |
| Proposal fails the quality gate | `REVISE` verdict, missing heading, short text or unlabelled target | Inspect the agent output in the execution |
| No follow-up email | Consent value not accepted, or invalid email | Send `yes` or `true` for consent |
| Follow-up arrives after a minute | Wait node still on test value | Set it to 1 day |
| Airtable field errors | Column IDs are placeholders | Re-select base and table, then refresh columns |
| Google 403 or file not found | Wrong folder ID or no access | Check IDs and permissions |
| Empty customer fields | Structured output field names differ | See [VAPI.md](VAPI.md) |

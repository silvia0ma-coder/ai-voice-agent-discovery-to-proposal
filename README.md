# AI Voice Agent: Discovery Call to Proposal

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Vapi](https://img.shields.io/badge/Vapi-voice%20AI-6C47FF)
![Google Workspace](https://img.shields.io/badge/Google-Docs%20%7C%20Slides%20%7C%20Drive%20%7C%20Gmail-4285F4?logo=google&logoColor=white)
![Airtable](https://img.shields.io/badge/Airtable-CRM-18BFFF?logo=airtable&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

An **AI voice agent**, built with Vapi and n8n, that runs a client discovery call and turns it into a client record, an inquiry document, a business audit, a proposal document and a slide deck, then handles the follow-up.

> Proposals are drafts for human review and are not sent to the client. One short follow-up email **is** sent automatically, only when the caller consented and gave a valid email.

## Demo video

[![Watch the demo](https://img.youtube.com/vi/muWC2uELX_8/hqdefault.jpg)](https://youtu.be/muWC2uELX_8)

[Watch on YouTube](https://youtu.be/muWC2uELX_8)

## Workflow canvas

![n8n workflow canvas](docs/images/workflow-canvas.png)

## How it works

```mermaid
flowchart TD
  A[AI voice agent finishes the call] --> B[1. Intake and duplicate check]
  B --> C[2. Airtable CRM client]
  C --> D[3-4. Inquiry Google Doc, formatted]
  D --> E[5. AI business and competitor research]
  E --> F[6-7. Business Audit Google Doc, formatted]
  F --> G[8. Gemini proposal agent and quality gate]
  G --> H[9-10. Proposal Google Doc, formatted]
  H --> I[11. Google Slides deck, moved to Drive folder]
  I --> J[12. Airtable call log]
  J --> K[13. Follow-up task and consent check]
  K -->|consent and email| L[Wait, then Gmail follow-up]
  K -->|otherwise| M[Task cancelled]
  L --> N[(Case COMPLETE)]
  M --> N
  B -.failure in stages 2-13.-> X[14. Log, mark FAILED, alert Operations]
  Y[15. Unhandled error trigger] --> Z[Email Operations]
```

More diagrams (stages, sequence, failure paths and data model) are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Sample output

All examples below come from test runs. Some personal details are covered.

### Slide deck cover
![Slide deck cover](docs/images/sample-slides-cover.jpg)

### Discovery inquiry document
![Discovery inquiry document](docs/images/sample-inquiry-doc.jpg)

### Audit and proposal document
![Audit and proposal document](docs/images/sample-proposal-doc.jpg)

### Airtable client table
![Airtable client table](docs/images/sample-airtable-clients.jpg)

### Airtable client directory
![Airtable client directory](docs/images/sample-airtable-directory.png)

## Repository structure

| Path | Purpose |
|---|---|
| `workflows/ai-voice-agent-discovery-to-proposal.json` | Sanitized n8n workflow (import this) |
| `docs/SETUP.md` | Full setup guide |
| `docs/VAPI.md` | Vapi assistant settings and fields |
| `docs/ARCHITECTURE.md` | Diagrams, stage reference and data model |
| `docs/TROUBLESHOOTING.md` | Common problems and fixes |
| `docs/images/` | Workflow screenshot |
| `examples/` | Sample Vapi end-of-call report (fake data) |
| `scripts/` | Sanitization checks and test sender |

## Quick start

1. Import `workflows/ai-voice-agent-discovery-to-proposal.json` into n8n.
2. Create and select credentials: Google Docs, Slides, Drive, Gmail, Airtable, Google Gemini and OpenRouter.
3. Choose a **web-search capable model** in the OpenRouter node (see [setup](docs/SETUP.md)).
4. Replace the `YOUR_*` and `REPLACE_*` placeholders.
5. Create the Airtable tables and the n8n data table, then point Vapi at the production webhook URL.

## Security

The workflow file holds placeholders in place of credentials, IDs, emails and the webhook path. The webhook ships **without authentication**; add it before going live. Never commit a raw n8n export. See [SECURITY.md](SECURITY.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Run `python3 scripts/check_sanitized.py` before every commit.

## License

[MIT](LICENSE)

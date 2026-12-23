# Architecture

## End-to-end sequence

```mermaid
sequenceDiagram
  participant V as Vapi
  participant N as n8n
  participant A as Airtable
  participant G as Google Workspace
  participant AI as AI models
  participant M as Gmail
  V->>N: end-of-call-report
  N->>N: Normalize and skip seen call IDs
  N->>A: Upsert client and lead status
  N->>G: Create and format inquiry doc
  N->>AI: Research public business (OpenRouter)
  N->>G: Create and format audit doc
  N->>AI: Draft proposal (Gemini)
  N->>N: Quality gate
  N->>G: Create proposal doc and slide deck
  N->>A: Log call with links
  N->>A: Create follow-up task
  opt Consent and valid email
    N->>M: Send follow-up after wait
  end
  N->>N: Mark case COMPLETE
```

## Intake and CRM (stages 1-2)

```mermaid
flowchart LR
  A[Vapi Discovery Webhook] --> B[Normalize Vapi Payload] --> C{Call ID already seen?}
  C -- yes --> S[Stop]
  C -- no --> D[Record Processing Start] --> E[Upsert CRM Client] --> F[Set Lead Status and Follow-up]
```

## Documents and AI (stages 3-10)

```mermaid
flowchart TD
  A[Create and write inquiry doc] --> B[Read and format inquiry doc]
  B --> C[Research Customer Business and Competitors]
  C --> D{Audit evidence valid?}
  D -- yes --> E[Create, write and format audit doc]
  E --> F[Analyze call and draft proposal]
  F --> G{Quality gate PASS?}
  G -- yes --> H[Prepare package]
  H --> I[Create, write and format proposal doc]
  D -- no --> X[Failure handling]
  G -- no --> X
```

## Slides, log and follow-up (stages 11-13)

```mermaid
flowchart TD
  A[Create presentation] --> B[Build slide requests] --> C[Populate via Slides API] --> D[Move to Drive folder]
  D --> E[Upsert call log] --> F[Create follow-up task] --> G{Consent and valid email?}
  G -- no --> H[Task Cancelled]
  G -- yes --> I[Wait] --> J[Send Gmail follow-up]
  J -- sent --> K[Task Done]
  J -- error --> L[Task Failed and failure handling]
  H --> M[Mark Case Complete]
  K --> M
```

## Failure handling (stages 14-15)

```mermaid
flowchart LR
  A[Error output of a stage] --> B[Airtable - Log Failed Call] --> C[Mark Case Failed] --> D[Email Operations]
  E[Error Trigger] --> F[Email Operations]
```

If writing the call log fails, the case is marked FAILED and Operations is emailed directly.

## Data model

```mermaid
erDiagram
  CLIENTS ||--o{ CALLS : has
  CLIENTS ||--o{ FOLLOW_UP_TASKS : has
  CALLS ||--o{ FOLLOW_UP_TASKS : triggers
  CLIENTS {
    string Client_Key
    string Name
    string Email
  }
  CALLS {
    string Vapi_Call_ID
    string Processing_Status
    string Proposal_Status
  }
  FOLLOW_UP_TASKS {
    string Task
    string Status
    date Due_Date
  }
```

## Stage reference

| Stage | Main nodes | Output |
|---|---|---|
| 1 Intake | Webhook, Normalize, Idempotency Gate, Record Processing Start | One clean item per new call |
| 2 CRM | Upsert CRM Client, Set Client Lead Status | Client record |
| 3-4 Inquiry | Create / Write / Get / Format / Apply | Inquiry doc |
| 5 Research | Research agent, OpenRouter model, Validate Business Audit Evidence | Audit text, `COMPLETE` or `PARTIAL` |
| 6-7 Audit | Create / Write / Get / Format / Apply | Audit doc |
| 8 Proposal | Gemini agent, Validate AI Proposal Output, Prepare Proposal Package | Approved draft text |
| 9-10 Proposal doc | Create / Write / Get / Format / Apply | Proposal doc |
| 11 Slides | Create, Build Batch Requests, Populate, Move | Deck |
| 12 Log | Upsert Client Call Log | Row with all links |
| 13 Follow-up | Create Task, IF, Wait, Gmail, Mark Sent / Skip / Failed | Email or cancelled task |
| 14-15 Failures | Log Failed Call, Mark Case Failed, Gmail alerts, Error Trigger | Alert to Operations |

## Required proposal sections (14)
Executive Summary, Discovery Findings, Business & Competitive Audit, Current-State Workflow, Pain Points and Business Impact, Automation Opportunities, Recommended Solution, Future-State Workflow, Recommended Tools and Alternatives, Architecture and Integrations, Data, Security and Access, Implementation Roadmap and Acceptance Criteria, Risks, Assumptions and Validation, Investment, Success Metrics and Next Steps.

The deck has a cover, slides for these sections (long ones continue onto more slides) and a proposal summary.

## Quality gates
- **Audit:** a status line, all nine headings, a limitation statement, at least 500 characters, and three or more URLs for `COMPLETE`. It checks that URLs are present, not that they are real.
- **Proposal:** `QUALITY_VERDICT: PASS`, all 14 headings, at least 3,000 characters, and no numeric target left unlabelled.

## Known limitations
- The wait node (named "One-day Follow-up") is set to **1 minute**. Change it to 1 day for production.
- The exported research model node has no model selected, so n8n's default is used, which does not search the web.
- Follow-up consent is accepted only as `true`, `yes`, `y`, `1`, `granted` or `consented`.
- In Normalize Vapi Payload, the transcript fallbacks for systems, pain points, goal and weekly volume use double-escaped patterns and do not match. Send these as structured output fields.
- A failed call keeps its original state row, so re-sending the same call ID is skipped.

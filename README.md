# AI email assistant

[n8n portfolio](https://github.com/kertomaj) · Technical case study · 13 nodes

A busy inbox mixes urgent requests with routine questions. The workflow assigns priority, records sentiment and prepares the next action in Gmail.

## Workflow overview

```mermaid
flowchart TD
  N0["Unread Gmail message"]
  N0 --> N1["Filter"]
  N1 --> N2["Structured AI analysis"]
  N2 --> N3["Priority router"]
  N3 --> N4["Draft, review, reply or label"]
  style N2 fill:#373080,color:#fff,stroke:#a5b4fc
```

P1 and P2 go to drafts. P3 passes through a human review check before a possible delayed reply. P4 receives a label. A parallel branch logs the analysis in Google Sheets.

## Test environment

Connect a test Gmail account, OpenRouter and a test sheet. Select separate labels for low priority and human review. Disable outbound sending while evaluating classifications.

## Example test

> My order arrived damaged. I want a refund and need to speak to a person.

Check that human review is requested and no automatic reply is sent. Inspect the draft or review label and the matching analytics row.

## Before deployment

Test conflicting priority and review flags. Put a final human-review check immediately before sending and exclude automated senders to avoid reply loops.

---

This repository documents the design. The example describes expected behavior and uses synthetic data.

# Daily Connect Ideas

A living repository of daily AI + Amazon Connect use-case ideas, architectures, and implementation blueprints.

## Structure

```
.
├── ideas/
│   └── YYYY-MM-DD/
│       ├── README.md          # Day's overview
│       └── idea-name/
│           ├── README.md      # Full architecture document
│           └── assets/        # Diagrams, images, static files
├── templates/
│   └── idea-template.md       # Reusable markdown template
├── backlog/
│   └── raw-seeds.md           # Raw use-case seeds
├── .gitignore
└── README.md                  # This file
```

## Reference Examples

**[2026-06-11 — Autonomous Claims Fraud Intelligence Center](ideas/2026-06-11/)**

Day 3 moves into insurance fintech: a real-time, multi-channel AI defense center that detects, investigates, and resolves claims fraud before payouts occur. The system combines graph-neural-network fraud scoring on Amazon Neptune, Bedrock vision analysis for manipulated evidence photos, adaptive AI voice interviews with behavioral biometrics, and automated fast-track settlement for honest claimants. SIU investigators get Amazon Q copilot support with full dossiers, while Connect Cases tracks every investigation across email, web chat, social media, voice, and SMS.

- **Channels:** Email, Web Chat, Social Media, Voice, SMS
- **AI:** Connect AI Agents (Bedrock), Amazon Q in Connect, Contact Lens, SageMaker GNN, Textract, Bedrock Guardrails
- **Outbound:** Connect Outbound Campaigns v2 for fraud-alert notifications and settlement-offer delivery
- **Integrations:** Verisk ISO ClaimSearch, DMV/NMVITS, Plaid banking APIs, IoT telematics, social media (public data), DocuSign
- **Diagrams:** Full Mermaid architecture diagram with 9 subgraphs, fraud-graph legend, SIU escalation flow

**[2026-06-10 — AI-Powered Proactive Health Concierge](ideas/2026-06-10/)**

Day 2 flips the model from reactive to proactive healthcare. A fully autonomous health concierge monitors EHRs, wearables, and pharmacy data to predict readmissions before they happen, proactively reaches out to patients, handles routine inquiries autonomously, and escalates to nurses with full clinical context only when thresholds are breached. Built for HIPAA compliance with encrypted audit trails and strict PHI guardrails.

- **Channels:** Voice, SMS, WhatsApp, Email
- **AI:** Connect AI Agents (Bedrock), Amazon Q in Connect, Contact Lens, SageMaker custom risk models
- **Outbound:** Connect Outbound Campaigns v2 for risk-stratified proactive wellness checks and appointment reminders
- **Integrations:** Epic/Cerner FHIR, Surescripts pharmacy, Apple HealthKit/Fitbit wearables
- **Diagrams:** Full Mermaid architecture diagram with 8 subgraphs, HIPAA data-flow legend

**[2026-06-09 — Cross-Channel Retail Concierge](ideas/2026-06-09/)**

The first daily idea: a fully autonomous, omnichannel AI concierge for a global fashion retailer. Demonstrates WhatsApp → Voice → SMS handoffs with persistent AI agent context, real-time sentiment guardrails, proactive outbound outreach, and a complete cost model from 1K to 100K contacts/day.

- **Channels:** WhatsApp, Voice, SMS, Web Chat
- **AI:** Connect AI Agents (Bedrock), Amazon Q in Connect, Contact Lens, Lex
- **Outbound:** Connect Outbound Campaigns v2 for proactive delivery-delay alerts
- **Diagrams:** Full Mermaid architecture diagram + channel-switch sequence diagram

## How to Navigate

- **Browse by date:** Every day gets a folder under `/ideas/YYYY-MM-DD/`. Open any folder to see what was explored that day.
- **Use the template:** Copy `/templates/idea-template.md` when adding a new idea to ensure consistent structure.
- **Backlog:** Drop raw, half-formed seeds in `/backlog/raw-seeds.md`. Promote them to full ideas when they mature.
- **Search:** Use GitHub's repo search (or `grep -r`) to find ideas by channel, tool, or use-case keyword.

## Tags & Channels

Common tags you'll find in idea files:
- **Channel:** `inbound`, `outbound`, `SMS`, `WhatsApp`, `email`, `chat`
- **AI Agent:** `Lex`, `Bedrock`, `self-service`, `agent-assist`, `post-call`
- **Tool Stack:** `Amazon Connect`, `Amazon Lex`, `Amazon Bedrock`, `Amazon SNS`, `Amazon SQS`, `AWS Lambda`, `CloudWatch`, `Step Functions`

## Contributing a Daily Idea

1. Create a new folder: `ideas/YYYY-MM-DD/`
2. Copy `templates/idea-template.md` into a subfolder: `ideas/YYYY-MM-DD/idea-name/README.md`
3. Fill in each section — especially the Architecture Diagram and Think Big scaling note
4. Update `ideas/YYYY-MM-DD/README.md` with the day's index
5. Update this root README to link to the new entry
6. Commit and push

---

*Last updated: 2026-06-11*

# Cross-Channel Retail Concierge — Architecture Diagram

## Mermaid Source

The full architecture diagram is embedded in [README.md](README.md). Below is a cleaned-up version optimized for rendering in GitHub, Mermaid Live Editor, or documentation generators.

```mermaid
flowchart TB
    subgraph Customer["Customer Devices"]
        WA[WhatsApp]
        PH[Phone / PSTN]
        SMS[SMS]
        WEB[Web Chat Widget]
    end

    subgraph Inbound["Inbound Layer"]
        WAPI[End User Messaging Social]
        SAPI[End User Messaging SMS]
        CON[Amazon Connect]
        LEX[Amazon Lex]
    end

    subgraph AI["AI Layer"]
        AIAG[Connect AI Agents<br/>Bedrock Claude 3.5]
        QIN[Amazon Q in Connect]
        CL[Contact Lens]
        BED[Amazon Bedrock Guardrails]
    end

    subgraph Data["Data & State Layer"]
        DDB[DynamoDB<br/>Session State]
        CPROF[Customer Profiles]
        CASES[Connect Cases]
        S3[(S3<br/>Recordings & Transcripts)]
    end

    subgraph Logic["Business Logic"]
        LAM[AWS Lambda]
        OMS[Shopify OMS API]
        CARR[Carrier Tracking API]
        STRIPE[Stripe API]
    end

    subgraph Outbound["Outbound & Proactive"]
        OC[Connect Outbound Campaigns v2]
        OUTSMS[End User Messaging SMS]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch]
        XRAY[X-Ray]
        QS[QuickSight]
    end

    WA -->|Inbound Message| WAPI
    WAPI -->|Intent + Text| CON
    WEB -->|Chat| CON
    PH -->|PSTN| CON
    SMS -->|Two-way| SAPI
    SAPI -->|Intent + Text| CON

    CON -->|Classify Intent| LEX
    LEX -->|High Confidence| DDB
    LEX -->|Needs Reasoning| AIAG

    DDB -->|Fetch Context| CPROF
    CPROF -->|Enrich| AIAG
    AIAG -->|Tool Call| LAM
    LAM -->|Order Lookup| OMS
    LAM -->|Tracking| CARR
    LAM -->|Refund| STRIPE
    LAM -->|Generate Label| LAM
    LAM -->|Update Case| CASES
    LAM -->|Persist State| DDB

    AIAG -->|Autonomous Response| CON
    CON -->|Voice Transfer| QIN
    QIN -->|Agent Recommendations| AGENT[Live Agent]
    AGENT -->|Screen| CPROF
    CL -->|Real-time Sentiment| CW
    CL -->|Post-Contact Summary| CASES
    CL -->|Recording| S3

    CON -->|Escalation Trigger| CW
    CW -->|Alert| SUP[Supervisor Dashboard]

    CARR -->|Delay Detected| EVENT[EventBridge]
    EVENT -->|Trigger| OC
    OC -->|Proactive SMS| OUTSMS
    OUTSMS --> SMS

    CON -->|Transcript| S3
    AIAG -->|Guardrails Check| BED
    BED -->|PII Redaction| S3

    CW -->|Metrics| QS
    XRAY -->|Trace| LAM
```

### How to Render

1. **GitHub:** The diagram above renders natively in any Markdown file on GitHub that supports Mermaid (most repos do since 2022).
2. **Mermaid Live Editor:** Copy the code block (without the `mermaid` fences) into [mermaid.live](https://mermaid.live) for interactive editing.
3. **Static export:** Use the Mermaid CLI (`npm install -g @mermaid-js/mermaid-cli`) to generate PNG/SVG:
   ```bash
   mmdc -i architecture.mmd -o architecture.svg
   ```

### Data Flow Legend

- **Solid arrows:** Real-time synchronous flow (customer → system)
- **Dashed arrows:** Async / event-driven flow (EventBridge, post-processing)
- **Blue subgraphs:** AWS managed services
- **Green subgraphs:** Third-party integrations

### Simplified View: Channel Switch Sequence

For presentations or quick reference, this sequence diagram shows the WhatsApp → Voice → SMS handoff:

```mermaid
sequenceDiagram
    participant C as Customer
    participant WA as WhatsApp
    participant WAPI as End User Messaging Social
    participant AI as Connect AI Agent
    participant DB as DynamoDB
    participant CON as Amazon Connect
    participant AG as Live Agent
    participant Q as Amazon Q in Connect
    participant SMS as End User Messaging SMS

    C->>WA: "Where's my order?"
    WA->>WAPI: Webhook
    WAPI->>CON: StartChatContact
    CON->>AI: Intent: WISMO
    AI->>DB: Fetch customer context
    DB->>AI: Order #12345, shipped
    AI->>C: "Order 12345 is en route..."
    C->>WA: "I want to return it"
    AI->>C: "I can help with that. Is it defective?"
    C->>WA: "No, wrong size. I want to speak to someone."
    AI->>DB: Flag escalation intent
    DB->>CON: Warm voice queue
    CON->>C: "Connecting you now..."
    CON->>AG: Voice call with pre-loaded context
    Q->>AG: "Customer: return, wrong size. Suggest exchange."
    AG->>C: "I can exchange that for you..."
    AG->>CON: Disposition: exchange authorized
    CON->>SMS: Send prepaid label
    SMS->>C: "Your return label: [link]"
```

---

*Part of the Cross-Channel Retail Concierge daily idea | 2026-06-09*

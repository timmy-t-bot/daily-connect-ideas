# Cross-Channel Retail Concierge

**Date:** 2026-06-09  
**Author:** @timmy-t-bot  
**Tags:** #omnichannel #retail #ai-agent #whatsapp #voice #sms #bedrock #connect-cases

---

## Use Case

A global fashion retailer wants to eliminate channel silos. A customer starts a "Where's my order?" inquiry on WhatsApp, escalates to voice for a complex return authorization, and receives an SMS with a prepaid return label — all without re-explaining themselves. The AI agent persists context across every channel switch, pre-populates the human agent's screen, and autonomously resolves 70% of inquiries end-to-end.

> **Business outcome:** Reduce average handle time by 40%, increase CSAT by 25 points, and deflect 70% of routine inquiries to fully autonomous resolution.

---

## Channel

- [x] Inbound Voice
- [ ] Outbound Voice
- [x] SMS
- [x] WhatsApp
- [ ] Email
- [x] Chat (Web / Mobile)
- [ ] Social Media

**Primary channel:** WhatsApp (deflection entry point)  
**Escalation path:** WhatsApp → Voice (complex cases) → SMS (follow-up / resolution)  
**Hand-off points:** AI agent detects escalation intent ("I need to speak to someone") and warms a voice queue with full context.

---

## AI Agent Touchpoints

| Touchpoint | AI Service | Purpose |
|------------|-----------|---------|
| Intent classification (all channels) | Amazon Lex + Connect AI Agents | Detect "order status", "return", "exchange", "complaint" intents from natural language |
| Context persistence across channels | Amazon DynamoDB + Connect Customer Profiles | Store session state, recent orders, sentiment trajectory so the customer never repeats themselves |
| Autonomous resolution | Connect AI Agents (Bedrock) | Handle WISMO (Where Is My Order), initiate returns, process exchanges, schedule callbacks without human involvement |
| Live agent copilot | Amazon Q in Connect | Suggest responses, surface knowledge-base articles, and recommend next-best-actions during voice escalation |
| Real-time sentiment guardrail | Contact Lens | Detect frustration spikes during voice calls; auto-supervisor alert + offer retention coupon via SMS |
| Post-contact summarization | Contact Lens generative AI | Auto-generate structured case notes, flag product-quality trends, update CRM |
| Proactive outreach trigger | Amazon Bedrock + Connect Outbound Campaigns v2 | Predict delivery delays from carrier APIs and proactively notify customer before they call |

---

## Tool Stack

- **Amazon Connect** — Core contact center: voice routing, chat widget, queue management, real-time metrics
- **AWS End User Messaging Social** — WhatsApp Business API integration, inbound/outbound message handling, template management
- **AWS End User Messaging SMS** — Two-way SMS for follow-ups, OTP, and proactive notifications
- **Connect AI Agents** — Bedrock-powered autonomous agents that can take actions (refund, return label, reschedule) via API tools
- **Amazon Q in Connect** — Real-time generative copilot for human agents during voice escalations
- **Contact Lens** — Real-time sentiment, generative post-contact summaries, auto-categorization, compliance redaction
- **Amazon Lex** — Structured intent classification for high-confidence routing decisions
- **Connect Customer Profiles** — Unified 360-degree customer view aggregating order history, loyalty tier, past contacts, and preferences
- **Connect Cases** — Case management with AI-powered summarization; tracks issue lifecycle across channels
- **Amazon Bedrock** — Foundation model orchestration (Claude 3.5 Sonnet for reasoning, Nova for summarization) with Guardrails for PII redaction and topic boundaries
- **AWS Lambda** — Business logic glue: order API calls, carrier tracking lookups, return-label generation, CRM updates
- **Amazon DynamoDB** — Hot session state, channel-switch context cache, rate-limiting counters
- **Amazon S3** — Call recordings, chat transcripts, post-contact artifacts, training data for model fine-tuning
- **Amazon EventBridge** — Event bus for cross-service orchestration (delivery-delay detected → trigger proactive SMS)
- **Amazon CloudWatch + X-Ray** — Observability, custom dashboards, distributed tracing across Lambda and API calls
- **Amazon QuickSight** — Executive dashboards: CSAT by channel, AI resolution rate, agent copilot adoption
- **Third-party APIs:** Shopify/OMS (order data), ShipStation/carrier APIs (tracking), Stripe (refund processing), SendGrid (email backup channel)

---

## Architecture Diagram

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

### Data Flow Legend
- **Solid arrows:** Real-time synchronous flow (customer → system)
- **Dashed arrows:** Async / event-driven flow (EventBridge, post-processing)
- **Blue subgraphs:** AWS managed services
- **Green subgraphs:** Third-party integrations

---

## Data Flow & Integration Points

### 1. Ingress
- **WhatsApp:** Customer sends message to the retailer's WhatsApp Business number. AWS End User Messaging Social receives the webhook, normalizes the payload, and injects it into Amazon Connect as a chat contact.
- **Voice:** Customer dials the support line. PSTN terminates into Connect, triggering a contact flow.
- **SMS:** Customer replies to a proactive SMS or sends a new message to the short code. End User Messaging SMS publishes to an SNS topic; Lambda invokes Connect StartChatContact API.
- **Web Chat:** Customer clicks the support widget on the order-tracking page. Connect embedded widget opens a chat session pre-authenticated via JWT.

### 2. Authentication
- **WhatsApp / SMS:** Phone number (ANI) is the primary identity key. Connect Customer Profiles matches ANI to the CRM record (Shopify customer ID, loyalty tier).
- **Web Chat:** JWT token from the retailer's login session carries `customer_id` and `order_id` as custom attributes.
- **Voice:** Voice ID optionally verifies identity for high-value transactions (refunds > $500).

### 3. Session State
- **DynamoDB `session-context` table:** Partition key = `contact_id`, Sort key = `channel#timestamp`. TTL = 24 hours.
- **Stored fields:** Current intent, last order referenced, sentiment trajectory, escalation count, AI agent action history, channel switch count.
- **Channel switch logic:** When WhatsApp detects escalation intent ("I want to talk to someone"), Lambda creates a voice callback task with `PreviousContactId` and pre-warms the agent's CCP with Customer Profiles overlay.

### 4. API Calls
| API | Purpose | Latency Budget | Fallback |
|-----|---------|---------------|----------|
| Shopify OMS | Order lookup, return eligibility | 800ms | Cached DynamoDB snapshot |
| ShipStation / Carrier | Real-time tracking, delivery exception detection | 1.2s | Last-known status from EventBridge cache |
| Stripe | Refund processing, payment method validation | 1.5s | Queue to retry via SQS; notify agent if > 3 retries |
| Internal Label Service | Generate prepaid return label (PDF) | 2s | Email label within 5 min via async processor |

### 5. Error Handling
- **Downstream API timeout:** AI agent receives a "Let me check that for you" hold message; Lambda retries with exponential backoff (SQS dead-letter after 3 attempts). If all retries fail, AI agent offers callback scheduling and creates a Connect Case.
- **Bedrock Guardrails violation:** If the customer inputs PII or off-topic content, Guardrails redact and the AI agent pivots: "I'm not able to help with that, but I can connect you with an agent."
- **Connect instance limits:** Reserved concurrency on Lambda (5,000), provisioned Connect agent capacity, Bedrock Provisioned Throughput for high-volume seasons (Black Friday).

### 6. Egress / Completion
- **Autonomous resolution:** AI agent confirms resolution ("Your return label has been sent via SMS. Anything else?"), closes the contact, and triggers post-contact summarization.
- **Voice escalation:** Live agent resolves the issue, dispositions the contact, and the AI copilot auto-generates follow-up actions (send confirmation SMS, update CRM).
- **Proactive outreach:** EventBridge detects a carrier delay, Connect Outbound Campaigns v2 sends an SMS with new ETA and a "Reply HELP for options" two-way hook.

---

## Think Big — Scaling Notes

### What if this went to 100,000+ interactions/day?

**Scaling vectors and mitigations:**

| Bottleneck | Limit | Mitigation |
|------------|-------|------------|
| Connect chat sessions | Instance-level soft limits | Multi-instance sharding by region; use AWS Organizations for governance |
| Bedrock TPM | Region-dependent | Provisioned Throughput for Claude 3.5; fallback to Nova Lite for summarization |
| Lambda concurrency | 1,000 default / 5,000 reserved | Reserved concurrency + SQS buffering for async jobs (label generation, CRM sync) |
| DynamoDB hot partitions | 3,000 RCU/WCU per partition | Composite key design (`customer_id#date`) + DAX caching for read-heavy profiles |
| WhatsApp API rate limits | Meta Business API tiers | Request higher tier early; implement backoff + queue (SQS) for outbound |
| Third-party API rate limits | Shopify 2 req/s (basic) | Implement API Gateway caching, circuit breakers, and graceful degradation to cached data |

**Multi-region strategy:**
- Primary: `us-east-1` (North America customers)
- Secondary: `eu-west-1` (Europe customers, GDPR data residency)
- Failover: Route 53 health checks redirect voice to secondary Connect instance; DynamoDB Global Tables sync session state.

**Cost model (back-of-envelope):**

| Volume | Connect (voice+chat) | Bedrock (Claude 3.5) | Messaging (SMS/WhatsApp) | Lambda + DDB | Total /day |
|--------|---------------------|----------------------|--------------------------|--------------|------------|
| 1,000 contacts | $150 | $80 | $50 | $30 | ~$310 |
| 10,000 contacts | $1,500 | $800 | $500 | $200 | ~$3,000 |
| 100,000 contacts | $12,000 | $6,000 | $4,000 | $1,500 | ~$23,500 |

> Assumptions: 60% chat/WhatsApp, 40% voice; avg 6 turns per AI conversation; 30% escalate to human.

### Future enhancements (how future ideas can build on / remix this)

- **Real-time translation (remix with Seed 12):** Add Amazon Translate + Bedrock multilingual models to serve customers in 20+ languages without hiring bilingual agents.
- **Voice biometrics (remix with Seed 2):** Replace PINs with Voice ID for seamless, secure authentication on voice escalations.
- **Proactive predictive outreach (remix with Seed 5):** Feed Amazon Forecast demand signals into Outbound Campaigns v2 to pre-empt "Where's my order?" calls during peak shipping windows.
- **Agent knowledge graph (remix with Seed 9):** Replace Q in Connect's basic KB with Amazon Neptune-powered relationship graph that surfaces "This customer also bought X, has an open complaint on Y."
- **Visual IVR (remix with Seed 3):** On WhatsApp, send rich cards (carousel of order images) instead of text lists, reducing cognitive load.
- **Autonomous QA (remix with Seed 10):** Feed every contact into the Post-Contact Autonomous QA pipeline to auto-score AI agent performance and retrain Bedrock prompts weekly.

---

## Open Questions / Risks

- [ ] **Meta WhatsApp Business API policy changes:** Template message approval delays could break proactive SMS fallback. Mitigation: dual-channel strategy (SMS always works as fallback).
- [ ] **PII / PCI-DSS:** If the AI agent handles refunds, it must never log full card numbers. Bedrock Guardrails + Connect recording redaction required.
- [ ] **GDPR data residency:** European customer data must stay in `eu-west-1`. Customer Profiles and Connect Cases need region pinning.
- [ ] **AI hallucination on return policy:** Bedrock Guardrails must constrain responses to an approved knowledge base; unauthorized policy promises create liability.
- [ ] **Shopify API versioning:** Breaking changes in REST/GraphQL APIs require automated contract testing (Pact) in CI/CD.
- [ ] **Carrier API reliability:** During peak season (Black Friday), carrier tracking APIs degrade. Implement circuit breakers and cached last-known-good status.

---

## Related Ideas

- `[2026-05-28 Order Status Bot](../2026-05-28/order-status-bot.md)` — Simpler, single-channel WISMO bot; this idea extends it to full omnichannel.
- `[2026-05-28 Real-Time Agent Copilot with Knowledge Graph](../2026-05-28/agent-copilot-knowledge-graph.md)` — The Q in Connect enhancement layer for voice escalation.
- `[2026-05-28 Proactive Care Campaign Engine](../2026-05-28/proactive-care-campaigns.md)` — The outbound / proactive messaging engine that feeds this concierge.
- `[2026-05-28 Post-Contact Autonomous QA](../2026-05-28/post-contact-autonomous-qa.md)` — The quality assurance pipeline that scores every interaction in this system.

---

## References

- [Amazon Connect AI Agents](https://docs.aws.amazon.com/connect/latest/adminguide/connect-ai-agent.html) — Bedrock-powered autonomous and agent-assist AI
- [AWS End User Messaging Social — WhatsApp Integration](https://docs.aws.amazon.com/connect/latest/adminguide/whatsapp-integration.html) — WhatsApp Business setup in Connect
- [AWS End User Messaging SMS — Two-Way SMS](https://docs.aws.amazon.com/sms-voice/latest/userguide/two-way-sms.html) — Interactive SMS with SNS and Lambda
- [Amazon Q in Connect API Reference](https://docs.aws.amazon.com/amazon-q-connect/latest/APIReference/Welcome.html) — Real-time recommendations and knowledge base
- [Contact Lens Post-Contact Summaries](https://docs.aws.amazon.com/connect/latest/adminguide/view-generative-ai-contact-summaries.html) — Generative AI after-contact documentation
- [Connect Outbound Campaigns v2](https://docs.aws.amazon.com/connect/latest/adminguide/enable-outbound-campaigns-customer-profiles.html) — Multi-channel proactive outreach
- [Connect Cases Generative AI Summarization](https://docs.aws.amazon.com/connect/latest/adminguide/use-generative-ai-case-summarization.html) — AI-powered case notes
- [Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html) — Topic boundaries, PII redaction, content filters
- [Connect Forecasting & Scheduling](https://docs.aws.amazon.com/connect/latest/adminguide/forecasting-capacity-planning-scheduling.html) — ML workforce optimization

---

*Document version: 1.0 | Next review: 2026-06-16*

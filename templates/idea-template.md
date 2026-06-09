# Idea Title

**Date:** YYYY-MM-DD  
**Author:** @author  
**Tags:** #tag1 #tag2 #tag3

---

## Use Case

Describe the customer problem or business opportunity in 2-3 sentences. Focus on the *outcome* (e.g., reduce handle time, increase CSAT, deflect tickets) rather than the technology.

> Example: A retail contact center wants to let customers check order status and reschedule delivery via voice without waiting for a live agent.

---

## Channel

- [ ] Inbound Voice
- [ ] Outbound Voice
- [ ] SMS
- [ ] WhatsApp
- [ ] Email
- [ ] Chat (Web / Mobile)
- [ ] Social Media

Select all that apply. If multi-channel, note the primary channel and hand-off points.

---

## AI Agent Touchpoints

Map every point where an AI agent (Lex, Bedrock, Lambda, etc.) interacts with the customer or the system.

| Touchpoint | AI Service | Purpose |
|------------|-----------|---------|
| Greeting & routing | Amazon Lex | Intent classification, route to self-service or queue |
| Data lookup | AWS Lambda + DynamoDB | Fetch customer/order context |
| Conversation | Amazon Bedrock (Claude 3.5 Sonnet) | Natural-language dialogue, complex reasoning |
| Post-call summary | Amazon Bedrock | Generate structured notes for CRM |
| Sentiment escalation | Amazon Comprehend | Real-time mood detection, supervisor alert |

Add or remove rows as needed.

---

## Tool Stack

List all AWS (and third-party) services involved. Include *why* each is chosen.

- **Amazon Connect** — Contact center backbone, call routing, real-time metrics
- **Amazon Lex** — Conversational IVR / chatbot intents
- **Amazon Bedrock** — LLM-powered responses and summarization
- **AWS Lambda** — Business logic, API orchestration, data transforms
- **Amazon DynamoDB** — Session state, customer context caching
- **Amazon SNS / SQS** — Async notifications, cross-service events
- **Amazon CloudWatch** — Observability, alarms, dashboards
- **AWS Step Functions** — Multi-step workflow orchestration (optional)
- **Amazon S3** — Call recordings, post-call artifacts
- **Third-party APIs** — CRM, OMS, payment gateways (specify which)

---

## Architecture Diagram

Provide a Mermaid diagram or an embedded image. The diagram should show data flow, service boundaries, and failure paths.

### Mermaid Example

```mermaid
flowchart TD
    A[Customer Phone] -->|PSTN| B[Amazon Connect]
    B --> C{Lex Bot}
    C -->|Self-service| D[Lambda Lookup]
    D --> E[DynamoDB]
    C -->|Complex query| F[Bedrock LLM]
    F -->|Response| B
    B -->|Transfer| G[Live Agent]
    B -->|Recording| H[S3]
    D -->|Event| I[SQS]
    I --> J[Post-call Processor]
    J -->|Summary| K[CRM]
```

*Tip: If the flow is too complex for Mermaid, embed a PNG/SVG in an `assets/` subfolder and link it here.*

---

## Data Flow & Integration Points

1. **Ingress:** How does the customer interaction start? (PSTN, web widget, WhatsApp API?)
2. **Authentication:** How is the customer identified? (ANI lookup, JWT, SSO?)
3. **Session State:** Where is conversation context held? (DynamoDB, Lex session attributes?)
4. **API Calls:** Which external systems are queried? (CRM, OMS, billing?)
5. **Error Handling:** What happens when a downstream service fails? (fallback message, queue transfer, retry?)
6. **Egress / Completion:** How does the interaction end? (hang-up, callback scheduled, ticket created?)

---

## Think Big — Scaling Notes

### What if this went to 10,000+ interactions/day?

- **Scaling vectors:** Which service hits a bottleneck first? (Connect instance limits? Bedrock TPM? Lambda concurrency?)
- **Mitigations:** Reserved concurrency, provisioned Lex bots, Bedrock Provisioned Throughput, Step Functions Express
- **Multi-region:** Should this be deployed across multiple Connect instances / regions for resiliency?
- **Cost model:** Back-of-envelope pricing at 1K, 10K, 100K calls/day

### Future enhancements

- Real-time translation for multi-language support
- Voice biometrics for authentication
- Proactive outreach based on predictive analytics
- Integration with Amazon Q in Connect for agent assistance

---

## Open Questions / Risks

- [ ] Regulatory compliance (PCI-DSS, HIPAA, GDPR)?
- [ ] Data residency requirements?
- [ ] Third-party API rate limits or SLAs?
- [ ] Known anti-patterns or pitfalls?

---

## Related Ideas

- Link to other ideas in this repo that touch similar channels or tools.
- `[2026-05-28 Order Status Bot](../2026-05-28/order-status-bot.md)`

---

## References

- AWS Documentation links
- Blog posts or case studies
- Re:Invent sessions


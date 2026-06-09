# Autonomous Claims Fraud Intelligence Center

**Date:** 2026-06-11  
**Author:** @timmy-t-bot  
**Tags:** #insurance #fintech #fraud-detection #ai-agent #email #webchat #social-media #bedrock #connect-cases #siu #graph-analytics

---

## Use Case

A national property-and-casualty insurer processes 150,000 claims per month across auto, home, and life lines. Fraudulent claims cost the company $340M annually, yet the Special Investigations Unit (SIU) can manually review only 3% of flagged cases. Meanwhile, honest claimants wait 14–21 days for payouts because every claim gets routed through the same heavy verification pipeline. The organization wants an **AI-first fraud center** that:

1. **Instantly clears low-risk claims** — AI agents verify identity, validate policy coverage, cross-check repair estimates, and authorize same-day ACH payout without human touch.
2. **Proactively investigates anomalies** — A graph-neural-network fraud engine scores every claim in real-time against 200+ signals (telematics, social media, public records, prior claims history, repair-shop networks).
3. **Engages claimants conversationally** — Instead of static forms, AI agents conduct adaptive interviews via email, web chat, and social media DMs, requesting evidence photos, police reports, and witness statements, then using Bedrock vision models to detect image manipulation.
4. **Escalates complex fraud rings to SIU with full dossiers** — When the graph model detects organized fraud (e.g., the same body shop + the same witness + clustered claim dates), Connect Cases assembles an investigation dossier with all AI-extracted evidence, timeline, and risk score.

> **Business outcome:** Reduce fraud leakage by 40% ($136M annual savings), cut honest-claimant payout time from 21 days to 24 hours for 65% of auto claims, and expand SIU capacity by 5× without headcount increase by automating evidence collection and triage.

---

## Channel

- [x] Inbound Voice
- [x] Outbound Voice
- [x] SMS
- [ ] WhatsApp
- [x] Email
- [x] Chat (Web / Mobile)
- [x] Social Media

**Primary channel:** Email + Web Chat (initial claim submission, evidence collection, status updates)  
**Escalation channel:** Voice (SIU investigator interviews, high-stakes denial explanations, claimant appeals)  
**Social channel:** Facebook Messenger, X/Twitter DMs, Instagram (claim reporting from accident scenes via mobile)  
**SMS:** Two-factor authentication, claim-status micro-updates, repair-shop appointment reminders  

**Hand-off points:**
1. AI agent detects fraud-score spike during email evidence collection → escalates to SIU investigator with synthesized dossier; investigator initiates outbound voice interview via Connect.
2. Claimant disputes denial during web chat → AI agent schedules appeal voice call with senior claims manager and pre-loads all prior evidence into Q in Connect.
3. Social-media DM report arrives with photo evidence → AI vision model validates image; if genuine, routes to fast-track settlement; if flagged, opens Connect Case.

---

## AI Agent Touchpoints

| Touchpoint | AI Service | Purpose |
|------------|-----------|---------|
| Intake triage (email/web/social) | Connect AI Agents (Bedrock) | Parse unstructured claim narratives, extract entities (date, location, parties, damages), classify claim type, route to fast-track, standard, or fraud-review queues |
| Evidence photo validation | Amazon Bedrock (Claude 3.5 Sonnet vision) | Analyze uploaded images/video for signs of manipulation (Photoshop metadata, lighting inconsistencies, clone-stamp artifacts), vehicle-damage severity estimation, water-line height verification |
| Fraud risk scoring | Amazon SageMaker (Graph Neural Network) | Score claim against 200+ signals: policyholder graph centrality, repair-shop network clustering, witness overlap, telematics gap analysis, prior claim velocity |
| Adaptive voice interview | Connect AI Agents + Amazon Lex | Conduct fraud-interview calls with dynamic question trees; if claimant hesitates or contradicts prior statement, Bedrock generates follow-up probes in real-time |
| Behavioral biometrics | Contact Lens | Detect stress markers in voice (jitter, shimmer, speaking-rate anomalies) during live fraud interviews; flag for investigator if thresholds breached |
| Claimant communication | Connect AI Agents (Bedrock) | Generate personalized email/chat responses explaining claim status, requesting additional docs, or delivering settlement offers; tone adapts based on sentiment and fraud tier |
| Document OCR & extraction | Amazon Bedrock + Amazon Textract | Extract structured data from police reports, medical records, repair estimates; cross-reference against claimant-provided narrative for inconsistencies |
| Social-media intelligence | Amazon Bedrock + AWS Lambda | Analyze claimant public posts around claim date for activity patterns inconsistent with reported injuries (e.g., gym check-ins after whiplash claim) |
| SIU copilot | Amazon Q in Connect | During live voice escalation, surface fraud dossier, prior claim history, graph-network visualization, and recommended interview questions to the investigator |
| Post-contact summarization | Contact Lens generative AI | Auto-generate investigation notes with evidence timeline, risk-score trajectory, and recommended action for the SIU case file |
| Settlement optimization | Amazon Bedrock (Claude 3.5) | Recommend reserve amounts and settlement ranges based on damage severity, comparable claims, jurisdiction precedents, and claimant litigation risk |

---

## Tool Stack

- **Amazon Connect** — Core contact center: voice routing for SIU interviews, queue management, real-time metrics, encrypted call recordings
- **Connect AI Agents** — Bedrock-powered autonomous agents that parse claim emails, conduct adaptive voice interviews, request evidence, and negotiate settlements via tool use
- **Amazon Q in Connect** — Real-time generative copilot for SIU investigators during live fraud-interview calls
- **Contact Lens** — Real-time voice biometrics (stress detection), post-contact investigation summaries, compliance keyword spotting ("lawsuit", "attorney"), PII redaction
- **Amazon Lex** — Structured intent classification for high-confidence routing ("file claim", "check status", "upload photo", "speak to agent")
- **Connect Customer Profiles** — Unified 360° policyholder view: policies, endorsements, prior claims, payment history, fraud flags, credit score (permissible purpose)
- **Connect Cases** — Case management for fraud investigations; tracks evidence collection, interview history, and SIU actions across channels
- **Connect Outbound Campaigns v2** — Multi-channel proactive outreach: fraud-alert notifications to repair shops, witness-contact campaigns, settlement-offer delivery
- **Amazon Bedrock (Claude 3.5 Sonnet)** — LLM reasoning for claim triage, evidence validation, adaptive interviewing, settlement optimization; vision mode for photo analysis
- **Amazon Bedrock Guardrails** — Block toxic outputs, constrain advice to policy language, prevent hallucination of coverage terms
- **Amazon SageMaker** — Graph Neural Network (GNN) fraud model trained on claim-repair-witness-shop networks; real-time inference via SageMaker Endpoints
- **Amazon Neptune** — Graph database storing policyholder-repair-shop-witness-vehicle relationships for GNN feature extraction
- **AWS Lambda** — Business logic: email parsing, image pre-processing, API orchestration, fraud-score aggregation, social-media scraping (public data only)
- **Amazon DynamoDB** — Session state for multi-turn email/chat conversations; hot cache for fraud scores and policy lookups
- **Amazon S3** — Claim evidence storage (photos, videos, documents) with object-lock for litigation hold; call recordings
- **Amazon EventBridge** — Event bus connecting claim submission, fraud-score triggers, SIU escalation, and settlement workflows
- **AWS Step Functions** — Multi-step fraud investigation workflows: evidence request → review → scoring → decision → payout or denial
- **Amazon SNS / SQS** — Async notifications (claim status updates, fraud alerts), cross-service decoupling
- **Amazon SES** — Transactional email: claim acknowledgments, evidence requests, settlement letters, denial explanations
- **Amazon CloudWatch** — Observability, fraud-model drift detection alarms, SIU queue-depth dashboards
- **Amazon QuickSight** — Executive fraud-dashboards: loss-ratio by line, SIU productivity, model precision/recall, geographic fraud heat-maps
- **AWS WAF** — Protect web-chat widget and API Gateway from bot abuse and credential stuffing
- **Third-party integrations:**
  - **ISO ClaimSearch / Verisk** — Industry fraud-history database cross-reference
  - **DMV / NMVITS** — Vehicle ownership and accident-report validation
  - **Social media APIs** (public data) — Activity verification
  - **Banking APIs (Plaid / Yodlee)** — Verify ACH account ownership for payouts
  - **IoT telematics (OBD-II, smart home sensors)** — Accident-force telemetry, water-leak timestamps
  - **DocuSign** — Digital settlement releases and e-signature

---

## Architecture Diagram

→ See the standalone Mermaid diagram in [`assets/architecture-diagram.md`](assets/architecture-diagram.md)

---

## Data Flow & Integration Points

1. **Ingress — Multi-channel claim submission:**
   - **Email:** SES receives claimant email with narrative + attachments → Lambda triggers Bedrock for entity extraction and image validation
   - **Web Chat:** Connect chat widget on policyholder portal → Lex classifies intent → AI Agent guides evidence collection
   - **Social Media:** End User Messaging Social ingests DMs from Facebook/X/Instagram → AI Agent validates identity via policy-number + DOB before processing
   - **Voice:** PSTN inbound for complex claims or SIU appeals → Connect routes to appropriate queue

2. **Authentication & identity:**
   - Policy number + last-4 SSN + DOB verified against Customer Profiles
   - SMS one-time passcode for high-value claims (>$25K)
   - Voice biometrics enrollment during first call for frictionless future authentication

3. **Session state:**
   - DynamoDB holds conversation context across email threads, chat sessions, and voice callbacks
   - Connect Cases maintains investigation state: evidence checklist, interview log, risk-score history
   - S3 object metadata links evidence files to claim_id and case_id

4. **API calls:**
   - **Verisk ISO ClaimSearch:** Query prior claim history across carriers
   - **DMV:** Validate registered owner matches claimant; confirm VIN consistency
   - **Telematics provider:** Pull accident-force data, GPS location, speed at impact
   - **Social media (public):** Lambda scrapes public posts around claim date via approved APIs
   - **Banking (Plaid):** Verify payout account ownership to prevent mule-account fraud
   - **Repair-shop network:** Query estimating platforms (CCC / Mitchell / Audatex) for comparable estimates

5. **Error handling:**
   - Third-party API timeout → SQS retry queue with exponential backoff; if still failing after 3 attempts, flag for manual SIU review
   - Fraud-model inference failure → fallback to rules-based scoring (velocity checks, prior-flag matching) to avoid blocking honest claimants
   - Image upload corruption → AI Agent automatically requests re-upload via preferred channel with specific guidance
   - Bedrock hallucination on coverage terms → Guardrails enforce retrieval-augmented generation (RAG) from approved policy documents only

6. **Egress / Completion:**
   - **Fast-track settlement:** AI Agent approves claim → ACH initiated via banking API → claimant receives SMS confirmation with DocuSign release
   - **Standard settlement:** Human claims adjuster reviews AI-synthesized package → approves → same flow
   - **Fraud denial:** AI Agent composes regulatory-compliant denial letter (state-specific language) → sent via SES → claimant can appeal via voice callback scheduled through Connect
   - **SIU referral:** Full dossier (evidence, timeline, graph visualization, risk score) committed to Connect Case → investigator receives email alert with case link

---

## Think Big — Scaling Notes

### What if this went to 1,000,000+ claims/month?

- **Scaling vectors:**
  - **SageMaker inference:** GNN fraud scoring is compute-heavy. At 1M claims/month (~23/min), a single `ml.c5.2xlarge` endpoint will saturate. Deploy **SageMaker multi-model endpoints** or **AWS Inferentia2** accelerators for batch inference on claims submitted overnight.
  - **Neptune reads:** Graph traversals for network-clustering queries grow superlinearly. Enable **Neptune Serverless** with read replicas across AZs; cache hot subgraphs in ElastiCache Redis.
  - **Bedrock TPM:** Vision-mode analysis of 3 photos per claim × 1M claims = 3M multimodal API calls/month. Negotiate **Provisioned Throughput** for Claude 3.5 Sonnet; offload simple image checks (blur, resolution) to **Amazon Rekognition** before sending to Bedrock.
  - **Connect concurrent calls:** SIU voice interviews peak during business hours. Use **Connect instance scaling** (auto-provisioned agents) and reserve capacity during known surge periods (post-hurricane, holiday travel).

- **Multi-region resiliency:**
  - Primary: `us-east-1` (Connect primary instance, Bedrock, SageMaker)
  - Warm standby: `us-west-2` (replicated Neptune read replica, async DynamoDB Global Tables, S3 Cross-Region Replication)
  - Failover: Route53 health checks shift claim-submission APIs and voice numbers within 60 seconds

- **Cost model:**

| Tier | Claims/Month | Key Drivers | Est. Monthly Cost |
|------|-------------|-------------|-----------------|
| **Starter** | 10,000 | Bedrock on-demand, single SageMaker endpoint, 2 Connect agents | $18,000 |
| **Growth** | 100,000 | Bedrock provisioned throughput, Neptune Serverless, 10 Connect agents, QuickSight | $85,000 |
| **Enterprise** | 1,000,000 | Inferentia2 inference fleet, multi-region Neptune, 50+ Connect agents, dedicated EventBridge bus | $420,000 |

*ROI at Enterprise tier: $136M annual fraud savings + $22M adjuster-productivity gains vs. $5.04M platform cost = **27:1 return**.*

### Future enhancements

- **Real-time accident reconstruction:** Integrate drone/satellite imagery (via Bedrock vision) to verify vehicle location and damage context against claimant narrative
- **Voice deepfake detection:** Add Resemble AI or ElevenLabs deepfake-detection Lambda to Contact Lens pipeline for high-value claim interviews
- **Blockchain evidence notarization:** Hash evidence files to Amazon Managed Blockchain for immutable litigation-chain-of-custody
- **Predictive fraud forecasting:** Use Amazon Forecast to project fraud-volume spikes by region/season, pre-positioning SIU capacity
- **Claimant litigation risk model:** Train separate SageMaker model on attorney-retention signals to proactively offer mediation before lawsuit filing

---

## Implementation Phases

### Phase 1 — Foundation (Weeks 1–4)
- Deploy Amazon Connect instance with voice queues for SIU and standard claims
- Configure SES for inbound claim email ingestion and transactional outbound email
- Build Lambda-based email parser with Bedrock entity extraction
- Implement Lex bot for web chat intent classification ("file claim", "check status", "upload evidence")
- Set up DynamoDB session store and S3 evidence vault with object-lock
- Integrate Connect Customer Profiles with policyholder data feed
- Connect Cases configuration for fraud-review tracking

### Phase 2 — AI Core (Weeks 5–10)
- Launch Connect AI Agents for autonomous email/chat triage and evidence collection
- Implement Bedrock vision pipeline for photo manipulation detection
- Deploy SageMaker GNN fraud model with Neptune graph database
- Build EventBridge-driven fraud-score triggers and SIU escalation workflows
- Add Amazon Q in Connect for live SIU copilot support
- Integrate Contact Lens for voice biometrics and post-contact summarization
- Deploy Step Functions for multi-step investigation orchestration

### Phase 3 — Multi-Channel & External (Weeks 11–16)
- Enable End User Messaging Social for Facebook/X/Instagram DM claim submission
- Add SMS two-factor authentication and status micro-updates via End User Messaging SMS
- Integrate Verisk ClaimSearch and DMV APIs for cross-reference validation
- Connect Plaid banking APIs for ACH payout verification
- Add IoT telematics ingestion (OBD-II, smart home sensors) for accident validation
- Implement social-media public-data checks via Lambda and Bedrock analysis
- Deploy Connect Outbound Campaigns v2 for proactive fraud-alert and settlement campaigns

### Phase 4 — Scale & Harden (Weeks 17–24)
- Performance test at 100K claims/month; tune Neptune read replicas and ElastiCache
- Enable multi-region warm standby in `us-west-2`
- Implement QuickSight executive fraud dashboards
- Complete compliance audit: Colorado AI Act, state insurance regulator review
- Deploy AWS WAF on chat widget and API Gateway
- Train SIU investigators on Q in Connect copilot and confirmation-bias guardrails
- Go-live with 10% traffic ramp, then full cutover

---

## Open Questions / Risks

- [ ] **Regulatory compliance:** State insurance regulations vary on AI decision transparency. Some states (e.g., Colorado AI Act) require algorithmic accountability reports. Does the fraud-score model need to be explainable (SHAP/LIME) rather than black-box GNN?
- [ ] **Privacy & GDPR/CCPA:** Social-media scraping of claimants, even public data, may violate platform ToS and privacy laws. Need legal review and opt-in consent framework.
- [ ] **Fairness & bias:** GNN trained on historical fraud data may encode racial or geographic bias in repair-shop networks. Regular fairness audits (disparate impact analysis) required.
- [ ] **Deepfake evidence arms race:** As generative AI improves, fraudsters will submit synthetic photos/videos. How often must the vision-validation model be retrained, and who signs off on false-positive rates that could deny honest claims?
- [ ] **Telematics data ownership:** Policyholder consent for OBD-II / smart-home sensor data varies by state. What happens if claimant refuses telemetry access — does the claim enter manual review by default, creating a "digital divide"?
- [ ] **SIU investigator reliance on AI copilot:** Over-trust in Amazon Q recommendations could lead to confirmation bias. What guardrails ensure investigators independently verify AI-suggested interview questions?
- [ ] **TCPA / CAN-SPAM:** Outbound campaigns to witnesses and repair shops must respect Do-Not-Call and email-opt-out lists. Are scrubbing processes automated?
- [ ] **Third-party API SLA cascading:** If Verisk or DMV APIs experience outage during a hurricane surge, the system must not create a backlog that delays honest emergency claims.

---

## Related Ideas

- [2026-06-10 — AI-Powered Proactive Health Concierge](../2026-06-10/) — Similar proactive AI model; different vertical (healthcare vs. insurance) and compliance domain (HIPAA vs. state insurance regulation)
- [2026-06-09 — Cross-Channel Retail Concierge](../2026-06-09/) — Omnichannel handoff patterns and AI agent context persistence; swap retail transactions for insurance claims

---

## References

- AWS Documentation: [Amazon Connect](https://docs.aws.amazon.com/connect/)
- AWS Documentation: [Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/)
- AWS Documentation: [Amazon SageMaker](https://docs.aws.amazon.com/sagemaker/)
- AWS Documentation: [Amazon Neptune](https://docs.aws.amazon.com/neptune/)
- AWS Blog: "Detecting fraud with graph neural networks on Amazon Neptune"
- Verisk ClaimSearch API documentation
- NAMIC (National Association of Mutual Insurance Companies) AI guidance whitepaper
- Colorado Division of Insurance: Algorithmic Accountability Requirements (SB 205)

---

*Generated: 2026-06-11*

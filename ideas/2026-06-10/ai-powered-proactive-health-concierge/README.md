# AI-Powered Proactive Health Concierge

**Date:** 2026-06-10  
**Author:** @timmy-t-bot  
**Tags:** #healthcare #hipaa #proactive #ai-agent #voice #sms #fhir #iot #bedrock #connect-cases

---

## Use Case

A regional health system and its affiliated Medicare Advantage insurer struggle with preventable hospital readmissions, missed preventive-care appointments, and overloaded nurse triage lines. Patients with chronic conditions (diabetes, CHF, COPD) receive reactive care only after they call in sick. The organization wants to **flip the model**: continuously monitor patient wellness signals from EHRs, wearables, and pharmacy systems, proactively reach out before acute episodes, autonomously handle routine inquiries (scheduling, Rx refills, symptom checking), and escalate to clinicians with full context only when clinical thresholds are breached.

> **Business outcome:** Reduce 30-day hospital readmissions by 35%, increase annual wellness visit completion from 62% to 90%, cut nurse triage call volume by 50%, and improve HEDIS / Star Ratings by closing care gaps at scale.

---

## Channel

- [x] Inbound Voice
- [x] Outbound Voice
- [x] SMS
- [x] WhatsApp
- [x] Email
- [ ] Chat (Web / Mobile)
- [ ] Social Media

**Primary channel:** Outbound Voice + SMS (proactive outreach engine)  
**Patient-initiated path:** Inbound Voice or WhatsApp → AI triage → autonomous resolution or nurse escalation  
**Hand-off points:**
1. AI agent detects a clinical red-flag during proactive outreach (e.g., "I've been dizzy for 3 days") → warm-transfer to on-call nurse with FHIR record + recent vitals pre-loaded.
2. Patient escalates during inbound voice ("I need a doctor now") → Connect routes to after-hours answering service or 911 dispatch per protocol.

---

## AI Agent Touchpoints

| Touchpoint | AI Service | Purpose |
|------------|-----------|---------|
| Proactive risk scoring | Amazon Bedrock (Claude 3.5 Sonnet) + Amazon SageMaker | Analyze FHIR records, claims history, and wearable trend data to predict readmission risk, depression onset, or medication non-adherence |
| Personalized outreach scripting | Connect AI Agents (Bedrock) | Generate empathetic, literacy-appropriate outreach messages in the patient's preferred language and channel |
| Clinical triage (inbound) | Connect AI Agents + Amazon Lex | Collect symptoms, duration, severity; apply CDC / MDCalc triage logic; route to self-care advice, nurse, or urgent care |
| Medication adherence bot | Connect AI Agents | Answer "Did I take my pill?", send refill reminders, check pharmacy stock, schedule delivery |
| Appointment scheduling | Connect AI Agents + Lambda + EHR API | Find next-available slot by provider preference, confirm insurance eligibility, send calendar invite via SMS/email |
| Nurse copilot | Amazon Q in Connect | Surface latest vitals, recent labs, active meds, and evidence-based protocols during live voice escalation |
| Post-contact summarization | Contact Lens generative AI | Auto-generate clinical note (SOAP-style) for EHR; flag care-gap closure |
| Sentiment & suicide-risk guardrail | Contact Lens + Amazon Comprehend | Detect emotional distress keywords; auto-escalate to crisis counselor + alert care team |
| Care plan generation | Amazon Bedrock | Draft personalized care-plan PDF (diet, exercise, med schedule) after wellness visit; deliver via secure patient portal link |

---

## Tool Stack

- **Amazon Connect** — Core contact center: voice routing, queue management, real-time metrics, call recordings with HIPAA redaction
- **Connect Outbound Campaigns v2** — Multi-channel proactive outreach: risk-stratified lists, A/B message testing, compliance-time windows (TCPA, state Do-Not-Call)
- **Connect AI Agents** — Bedrock-powered autonomous agents that can schedule, triage, refill, and educate via API tool use
- **Amazon Q in Connect** — Real-time generative copilot for nurses and care coordinators during live interactions
- **Contact Lens** — Real-time sentiment, post-contact clinical summarization, compliance keyword spotting ("suicide", "abuse"), redaction of PHI/PCI
- **Amazon Lex** — Structured intent classification for high-confidence routing ("schedule", "refill", "symptoms", "billing")
- **Connect Customer Profiles** — Unified 360° patient view: demographics, insurance, PCP, last visit, active meds, allergies, social determinants of health
- **Connect Cases** — Case management for complex episodes (e.g., "CHF readmission risk"); AI-powered summarization; tracks closure across channels
- **Amazon Bedrock** — Foundation model orchestration (Claude 3.5 Sonnet for clinical reasoning, Nova for summarization) with **Guardrails** for PHI blocking, medical-claim constraints, and topic boundaries
- **Amazon SageMaker** — Custom ML models: 30-day readmission risk predictor, medication-adherence classifier, depression-screening NLP
- **AWS Lambda** — Business logic: FHIR API calls, wearable data ingestion, pharmacy stock checks, insurer eligibility verification, care-gap queries
- **Amazon DynamoDB** — Hot session state, patient-context cache, rate-limiting for outbound campaigns, wearable data buffer
- **Amazon S3** — Call recordings (encrypted at rest, bucket policy for HIPAA), chat transcripts, care-plan PDFs, model training datasets
- **AWS Glue + Athena** — ETL for FHIR bulk extracts, claims data normalization, population-health analytics
- **Amazon EventBridge** — Event bus: "HbA1c > 9% detected" → trigger proactive SMS; "Missed appointment" → rescheduling campaign; "ER admission" → care-team alert
- **Amazon SNS / SQS** — Async notifications, cross-service events, dead-letter queues for failed EHR syncs
- **Amazon CloudWatch + X-Ray** — Observability, HIPAA audit logging, custom dashboards (nurse queue depth, AI resolution rate)
- **Amazon QuickSight** — Population-health dashboards: care-gap closure by zip code, readmission trends, campaign ROI
- **AWS IAM + AWS KMS** — Strict RBAC, encryption key rotation, audit trails for every PHI access
- **Third-party APIs:**
  - Epic / Cerner FHIR R4 APIs (patient chart, scheduling, orders)
  - Surescripts / CoverMyMeds (pharmacy eligibility, prior auth)
  - Apple HealthKit / Fitbit Web API (wearable vitals: steps, sleep, glucose, BP)
  - Twilio (backup SMS carrier if AWS SMS fails — secondary path only)
  - Salesforce Health Cloud (care-team coordination, social worker notes)

---

## Architecture Diagram

```mermaid
flowchart TB
    subgraph Patient["Patient Touchpoints"]
        PH[Phone / PSTN]
        SMS[SMS]
        WA[WhatsApp]
        EM[Email]
        IOT[Wearables<br/>Apple Watch / Fitbit / CGM]
    end

    subgraph Inbound["Inbound Layer"]
        CON[Amazon Connect]
        LEX[Amazon Lex]
        WAPI[End User Messaging Social]
        SAPI[End User Messaging SMS]
    end

    subgraph AI["AI & ML Layer"]
        AIAG[Connect AI Agents<br/>Bedrock Claude 3.5]
        QIN[Amazon Q in Connect]
        CL[Contact Lens]
        BED[Amazon Bedrock Guardrails]
        SM[SageMaker<br/>Readmission Risk Model]
    end

    subgraph Data["Data & State Layer"]
        DDB[DynamoDB<br/>Session + Wearable Buffer]
        CPROF[Connect Customer Profiles<br/>360° Patient View]
        CASES[Connect Cases<br/>Episode Tracking]
        S3[(S3<br/>Encrypted Recordings & PDFs)]
        GLUE[AWS Glue<br/>FHIR ETL]
    end

    subgraph EHR["Clinical Systems"]
        FHIR[Epic / Cerner<br/>FHIR R4 API]
        PHARM[Surescripts<br/>Pharmacy Network]
        CRM[Salesforce Health Cloud]
    end

    subgraph Logic["Business Logic"]
        LAM[AWS Lambda]
        EB[EventBridge]
        SQS[(SQS<br/>Retry Queues)]
    end

    subgraph Outbound["Outbound & Proactive"]
        OC[Connect Outbound Campaigns v2]
        OUTSMS[End User Messaging SMS]
        OUTEMAIL[SES / Email]
    end

    subgraph Observability["Observability & Compliance"]
        CW[CloudWatch]
        XRAY[X-Ray]
        QS[QuickSight]
        KMS[AWS KMS]
        IAM[IAM<br/>RBAC & Audit]
    end

    IOT -->|HealthKit Webhook| LAM
    LAM -->|Ingest Vitals| DDB
    DDB -->|Trend Stream| SM
    SM -->|Risk Score| EB
    EB -->|Trigger Campaign| OC
    OC -->|Proactive Voice| PH
    OC -->|Proactive SMS| OUTSMS
    OUTSMS --> SMS
    OC -->|Care Plan Email| OUTEMAIL
    OUTEMAIL --> EM

    PH -->|PSTN| CON
    SMS -->|Two-way| SAPI
    SAPI --> CON
    WA -->|Inbound| WAPI
    WAPI --> CON

    CON -->|Classify| LEX
    LEX -->|High Confidence| DDB
    LEX -->|Clinical Reasoning| AIAG

    DDB -->|Fetch Context| CPROF
    CPROF -->|Enrich| AIAG
    AIAG -->|FHIR Query| LAM
    LAM -->|Patient Chart| FHIR
    LAM -->|Pharmacy Check| PHARM
    LAM -->|Care Team Note| CRM
    LAM -->|Update Case| CASES
    LAM -->|Persist State| DDB

    AIAG -->|Autonomous Response| CON
    CON -->|Nurse Escalation| QIN
    QIN -->|Vitals + Protocols| NURSE[Nurse / Care Coordinator]
    NURSE -->|Chart Review| CPROF

    CL -->|Sentiment + Risk| CW
    CL -->|Clinical Summary| CASES
    CL -->|Recording| S3
    BED -->|PHI Redaction| S3

    FHIR -->|Batch ETL| GLUE
    GLUE -->|Population Analytics| QS

    CW -->|Alert| SUP[Supervisor / Compliance Officer]
    XRAY -->|Trace| LAM
    IAM -->|Audit Log| S3
    KMS -->|Encrypt| S3
```

### Data Flow Legend
- **Solid arrows:** Real-time synchronous flow
- **Dashed arrows:** Async / event-driven (EventBridge, batch ETL)
- **Blue subgraphs:** AWS managed services
- **Green subgraphs:** Third-party clinical integrations
- **Red border:** HIPAA-sensitive data paths (encrypted + audited)

---

## Data Flow & Integration Points

### 1. Ingress
- **Proactive (Outbound):** EventBridge receives a risk-score event ("Patient 12345 readmission probability 0.78"). Connect Outbound Campaigns v2 schedules a voice call within the patient's preferred time window (TCPA-compliant, 8am–9pm local). If no answer after 2 attempts, fallback to SMS then email.
- **Inbound Voice:** Patient dials the health system's nurse line. PSTN terminates into Connect; Voice ID optionally verifies identity using previously enrolled voiceprint (HIPAA-strong authentication for high-risk transactions like discussing STD results).
- **Inbound SMS / WhatsApp:** Patient replies to a proactive SMS or initiates a new conversation. End User Messaging publishes to SNS; Lambda invokes `StartChatContact` with `patient_id` pre-populated from phone-number lookup in Customer Profiles.
- **Wearables (Apple HealthKit / Fitbit):** Patient opts in via patient-portal OAuth. Wearable vendor pushes daily aggregate data (steps, sleep, glucose, BP) to a Lambda HTTPS endpoint. Data is buffered in DynamoDB (`wearable-telemetry` table, TTL 90 days) and fed to the SageMaker risk model nightly.

### 2. Authentication
- **Voice:** ANI matched to Patient ID in Customer Profiles. For clinical results discussion, Voice ID biometric check + spoken last-4-of-SSN.
- **SMS / WhatsApp:** Phone number (ANI) is the primary identity key. For Rx refill authorization, patient replies with a pre-issued 6-digit PIN delivered via secure mail.
- **Wearables:** OAuth 2.0 token from patient portal, scoped to `read:activity`, `read:sleep`. Refresh token stored in AWS Secrets Manager, rotated every 90 days.

### 3. Session State
- **DynamoDB `clinical-session` table:** Partition key = `contact_id`, Sort key = `patient_id#timestamp`. TTL = 72 hours (longer than retail because episodes span multiple days).
- **Stored fields:** Current intent, symptom cluster, triage score (1–5), escalation count, nurse callback window, wearable trend summary, last FHIR fetch timestamp.
- **Episode continuity:** A "CHF monitoring" case (Connect Cases) stays open for 30 days. Every interaction appends to the case thread; AI agent reads the case summary before each new contact so the patient never repeats their history.

### 4. API Calls
| API | Purpose | Latency Budget | Fallback |
|-----|---------|---------------|----------|
| Epic FHIR R4 (Patient, Observation, MedicationRequest) | Retrieve problem list, active meds, recent labs | 1.2s | Cached DynamoDB snapshot from last 4 hours; queue re-sync via SQS |
| Surescripts / CoverMyMeds | Real-time pharmacy eligibility, prior-auth status | 2s | Notify patient: "Your pharmacy request is pending; we'll text you when approved." |
| Apple HealthKit / Fitbit REST | Fetch daily health metrics | 800ms | Skip wearable enrichment for this contact; rely on EHR data only |
| Salesforce Health Cloud | Care-team assignment, social-worker notes | 1s | Write to SQS; care coordinator manually reconciles in EHR |
| Internal Scheduling API | Find next-available appointment slot | 1.5s | Offer 3 specific slots via SMS callback; patient replies "1", "2", or "3" |

### 5. Error Handling
- **FHIR API timeout / Epic maintenance:** AI agent receives a "I'm looking up your record — one moment" hold; Lambda retries with exponential backoff (SQS DLQ after 3 attempts). If still failing, agent offers: "I'm unable to pull your chart right now. A nurse will call you back within 30 minutes with your information ready." Case created with `priority=high`.
- **Bedrock Guardrails PHI violation:** If the patient pastes a full SSN or reveals another patient's data, Guardrails redacts and the AI agent responds: "For your privacy, I've removed that detail. How else can I help you today?" — no data persisted.
- **SageMaker model drift:** Weekly batch inference on holdout set triggers CloudWatch alarm if AUC drops below 0.82. Automatic rollback to previous model version via SageMaker Model Registry.
- **HIPAA audit failure:** Any unauthorized PHI access attempt triggers IAM `AccessDenied` → EventBridge → PagerDuty → Compliance Officer within 5 minutes.

### 6. Egress / Completion
- **Autonomous resolution:** AI agent confirms action ("Your appointment with Dr. Chen is set for Thursday at 10am. I've sent a calendar invite."), closes the contact, and triggers Contact Lens post-contact summary into the EHR via FHIR `DocumentReference`.
- **Nurse escalation:** Nurse resolves the clinical issue, dispositions the contact (e.g., "Triage → Home care"), and Q in Connect auto-generates follow-up tasks: schedule home-health visit in 48 hours, send discharge instructions via SMS, update case status.
- **Proactive episode closure:** After 30 days of CHF monitoring with no red flags, EventBridge closes the Connect Case, sends a congratulatory wellness SMS, and archives the episode to S3 Glacier for 7-year retention.

---

## Think Big — Scaling Notes

### What if this went to 500,000+ enrolled patients / 50,000 contacts/day?

**Scaling vectors and mitigations:**

| Bottleneck | Limit | Mitigation |
|------------|-------|------------|
| Connect voice port capacity | Instance-level soft limits | Multi-instance by region; use AWS Organizations + delegated admin for governance |
| Bedrock TPM (Claude 3.5) | Region-dependent | Provisioned Throughput for clinical reasoning; fallback to Nova Lite for summarization |
| SageMaker real-time inference | Endpoint concurrency limits | Auto-scaling target tracking (invocations per instance); multi-model endpoints for shared GPU utilization |
| FHIR API rate limits (Epic) | ~100 req/min per app | Implement client-side caching (DynamoDB DAX), request coalescing, and batch reads |
| DynamoDB hot partitions | 3,000 RCU/WCU per partition | Composite key (`patient_id#date`) + DAX for read-heavy profile lookups |
| Wearable data firehose | Millions of daily metric writes | Kinesis Data Streams → Lambda micro-batch → DynamoDB with on-demand capacity |
| S3 storage growth | Unlimited but costly | Intelligent Tiering; move recordings to Glacier after 90 days; PHI scrubbed before long-term archive |
| SMS/WhatsApp rate limits | Carrier/Meta tiers | Request higher tier 60 days in advance; implement backoff + SQS for outbound |

**Multi-region strategy:**
- **Primary:** `us-east-1` (Northeast / Southeast patients)
- **Secondary:** `us-west-2` (West Coast patients)
- **Failover:** Route 53 health checks redirect voice to secondary Connect instance; DynamoDB Global Tables sync patient context. **Note:** PHI must not cross region without BAA amendment; each region has its own KMS key.

**Cost model (back-of-envelope):**

| Volume | Connect (voice+chat) | Bedrock + SageMaker | Messaging (SMS/WhatsApp) | Lambda + DDB + S3 | Total /day |
|--------|---------------------|----------------------|--------------------------|-------------------|------------|
| 5,000 contacts | $800 | $600 | $400 | $300 | ~$2,100 |
| 50,000 contacts | $8,000 | $4,500 | $3,500 | $2,000 | ~$18,000 |
| 500,000 contacts | $65,000 | $35,000 | $30,000 | $15,000 | ~$145,000 |

> Assumptions: 70% proactive outbound (SMS/voice), 30% inbound; avg 8 turns per AI conversation; 20% escalate to nurse; SageMaker endpoint runs 24/7 with auto-scaling.

### Future enhancements (how future ideas can build on / remix this)

- **Genomic precision outreach (remix with Seed X):** Integrate 23andMe / Color Genomics variant data into the risk model. Proactively reach out to BRCA1-positive patients for preventive screening.
- **Real-time translation + health literacy (remix with Seed 12):** Serve immigrant populations in 30+ languages with Bedrock-translated, Flesch-Kincaid-adjusted messaging (4th-grade reading level).
- **Behavioral economics nudges (remix with Seed Y):** Apply gamification (streaks, micro-incentives) via Amazon Pinpoint to drive medication adherence and step-count goals.
- **Telehealth bridge (remix with Seed Z):** On escalation, drop the patient into an Amazon Chime SDK video call with the nurse directly from the WhatsApp chat widget — no app download.
- **Federated learning (remix with Seed W):** Train the readmission model across 12 hospital systems without centralizing PHI, using AWS Clean Rooms + SageMaker Federated Learning.
- **Ambient clinical documentation (remix with Seed V):** Replace post-contact summaries with real-time ambient listening during nurse-patient voice calls, auto-drafting the EHR note via Bedrock + Amazon Transcribe Medical.

---

## Open Questions / Risks

- [ ] **HIPAA / HITECH compliance:** Every service handling PHI must have a signed BAA with AWS. Bedrock Guardrails logs may contain PHI — verify log redaction or restrict to `us-east-1` only.
- [ ] **FDA Software-as-a-Medical-Device (SaMD):** If the AI agent provides clinical advice ("Your BP is high, take your meds"), does it constitute a diagnostic device? Legal review required before go-live.
- [ ] **State licensure:** Nurses providing triage across state lines require multi-state compact licensure (NLC). AI agent must geolocate the patient and route to in-state nurses only.
- [ ] **TCPA / HIPAA marketing overlap:** Proactive outreach about preventive care is likely "healthcare" exempt under TCPA, but promotional wellness-program invites may not be. Legal must classify each campaign.
- [ ] **Epic FHIR API versioning:** Breaking changes in `R4` to `R5` migration require automated contract testing (Pact) in CI/CD and a 6-month dual-read window.
- [ ] **Wearable data accuracy:** Consumer-grade Fitbit BP readings are not FDA-cleared. AI agent must caveat: "Your watch shows elevated BP. For confirmation, please visit a clinic."
- [ ] **AI hallucination on dosing:** Bedrock Guardrails must constrain medication advice to an approved drug-interaction database (First Databank / Lexicomp). Unauthorized dosing advice creates malpractice liability.
- [ ] **Suicide-risk false positives:** Over-aggressive keyword detection could flood crisis counselors with benign mentions ("I could die from this pain"). Requires human-in-the-loop tuning of the Comprehend custom classifier.

---

## Related Ideas

- `[2026-06-09 Cross-Channel Retail Concierge](../2026-06-09/cross-channel-retail-concierge/README.md)` — The omnichannel pattern this idea extends into healthcare; compare channel mix, scaling limits, and compliance surface area.
- `[2026-05-28 Proactive Care Campaign Engine](../2026-05-28/proactive-care-campaigns.md)` — The foundational outbound campaign engine that powers this proactive health concierge.
- `[2026-05-28 Real-Time Agent Copilot with Knowledge Graph](../2026-05-28/agent-copilot-knowledge-graph.md)` — Enhances the nurse copilot layer with Neptune-powered clinical relationship graphs.
- `[2026-05-28 Post-Contact Autonomous QA](../2026-05-28/post-contact-autonomous-qa.md)` — The QA pipeline that scores every clinical interaction for protocol adherence and empathy.

---

## References

- [Amazon Connect AI Agents](https://docs.aws.amazon.com/connect/latest/adminguide/connect-ai-agent.html) — Bedrock-powered autonomous and agent-assist AI
- [Amazon Q in Connect API Reference](https://docs.aws.amazon.com/amazon-q-connect/latest/APIReference/Welcome.html) — Real-time recommendations and knowledge base
- [Contact Lens Post-Contact Summaries](https://docs.aws.amazon.com/connect/latest/adminguide/view-generative-ai-contact-summaries.html) — Generative AI after-contact documentation
- [Connect Outbound Campaigns v2](https://docs.aws.amazon.com/connect/latest/adminguide/enable-outbound-campaigns-customer-profiles.html) — Multi-channel proactive outreach
- [Connect Cases Generative AI Summarization](https://docs.aws.amazon.com/connect/latest/adminguide/use-generative-ai-case-summarization.html) — AI-powered case notes
- [Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html) — Topic boundaries, PHI redaction, content filters
- [Amazon SageMaker Model Registry](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html) — Model versioning and rollback
- [AWS HIPAA Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/aws-hipaa-compliance/aws-hipaa-compliance.html) — Architecture guidance for HIPAA workloads
- [Epic FHIR R4 API Documentation](https://fhir.epic.com/) — Patient chart, scheduling, and orders
- [Surescripts API Documentation](https://developer.surescripts.com/) — Pharmacy eligibility and prior auth
- [Apple HealthKit Documentation](https://developer.apple.com/healthkit/) — Wearable data ingestion

---

*Document version: 1.0 | Next review: 2026-06-17*

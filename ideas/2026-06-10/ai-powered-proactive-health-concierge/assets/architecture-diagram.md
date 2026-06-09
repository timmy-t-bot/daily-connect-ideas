# Architecture Diagram — AI-Powered Proactive Health Concierge

*Standalone asset for presentations / PDF export. Source: `../README.md`*

```mermaid
flowchart TB
    subgraph Patient["Patient Touchpoints"]
        PH[Phone / PSTN]
        SMS[SMS]
        WA[WhatsApp]
        EM[Email]
        IOT[Wearables
Apple Watch / Fitbit / CGM]
    end

    subgraph Inbound["Inbound Layer"]
        CON[Amazon Connect]
        LEX[Amazon Lex]
        WAPI[End User Messaging Social]
        SAPI[End User Messaging SMS]
    end

    subgraph AI["AI & ML Layer"]
        AIAG[Connect AI Agents
Bedrock Claude 3.5]
        QIN[Amazon Q in Connect]
        CL[Contact Lens]
        BED[Amazon Bedrock Guardrails]
        SM[SageMaker
Readmission Risk Model]
    end

    subgraph Data["Data & State Layer"]
        DDB[DynamoDB
Session + Wearable Buffer]
        CPROF[Connect Customer Profiles
360° Patient View]
        CASES[Connect Cases
Episode Tracking]
        S3[(S3
Encrypted Recordings & PDFs)]
        GLUE[AWS Glue
FHIR ETL]
    end

    subgraph EHR["Clinical Systems"]
        FHIR[Epic / Cerner
FHIR R4 API]
        PHARM[Surescripts
Pharmacy Network]
        CRM[Salesforce Health Cloud]
    end

    subgraph Logic["Business Logic"]
        LAM[AWS Lambda]
        EB[EventBridge]
        SQS[(SQS
Retry Queues)]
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
        IAM[IAM
RBAC & Audit]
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

### Legend
- **Solid arrows:** Real-time synchronous flow
- **Dashed arrows:** Async / event-driven
- **Blue subgraphs:** AWS managed services
- **Green subgraphs:** Third-party clinical integrations
- **Red border:** HIPAA-sensitive data paths

### Key Design Decisions
1. **Wearable data never touches the EHR directly.** It flows through a Lambda ingestion layer that validates, anonymizes trends, and flags anomalies before any clinical action.
2. **Every PHI access is audited.** IAM policies enforce least-privilege; CloudWatch Logs capture every Lambda invocation with patient_id hash.
3. **SageMaker risk model runs independently.** It reads from DynamoDB, writes risk scores to EventBridge — never the other way around — to prevent feedback loops.
4. **FHIR API calls are coalesced.** A single patient contact may trigger 3–4 FHIR reads; Lambda batches them into one `$everything` query where possible.
5. **Guardrails constrain medical advice.** Bedrock Guardrails block off-topic queries and restrict drug-related responses to an approved knowledge base.

---

*Generated: 2026-06-10 | Tool: Mermaid v10+*

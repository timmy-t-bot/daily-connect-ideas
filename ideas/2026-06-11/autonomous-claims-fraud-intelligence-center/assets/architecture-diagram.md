# Architecture Diagram — Autonomous Claims Fraud Intelligence Center

*Standalone asset for presentations / PDF export. Source: `../README.md`*

```mermaid
flowchart TB
    subgraph Claimant["Claimant Touchpoints"]
        EM[Email / Gmail / Outlook]
        WC[Web Chat / Mobile App]
        SOC[Social Media DMs
Facebook / X / Instagram]
        PH[Phone / PSTN]
        SMS[SMS]
    end

    subgraph Inbound["Inbound Layer"]
        SES[Amazon SES]
        WAPI[Connect Chat Widget]
        EU[End User Messaging Social]
        CON[Amazon Connect]
        SAPI[End User Messaging SMS]
    end

    subgraph AI["AI & ML Layer"]
        AIAG[Connect AI Agents
Bedrock Claude 3.5]
        LEX[Amazon Lex]
        BED[Amazon Bedrock Guardrails]
        VISION[Bedrock Vision
Photo/Video Analysis]
        TEX[Amazon Textract
OCR & Document Parsing]
        SMG[SageMaker GNN
Fraud Scoring]
    end

    subgraph Data["Data & State Layer"]
        DDB[DynamoDB
Session + Claim Cache]
        CPROF[Connect Customer Profiles
360° Policyholder]
        CASES[Connect Cases
SIU Investigation]
        S3[(S3
Evidence Vault + Recordings)]
        NEP[(Amazon Neptune
Fraud Graph DB)]
    end

    subgraph External["External Systems"]
        VERISK[Verisk ISO ClaimSearch]
        DMV[DMV / NMVITS]
        PLAID[Plaid / Banking APIs]
        IOT[IoT Telematics
OBD-II / Smart Home]
        SOCIAL[Social Media APIs
Public Data]
        DOCUSIGN[DocuSign
E-Signature]
    end

    subgraph Logic["Business Logic"]
        LAM[AWS Lambda]
        EB[EventBridge]
        SF[Step Functions
Investigation Workflow]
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
        CL[Contact Lens
Voice Biometrics + Summary]
        KMS[AWS KMS]
        IAM[IAM
RBAC + Audit]
        WAF[AWS WAF]
    end

    subgraph SIU["SIU & Human Layer"]
        INV[Investigator
Live Interview]
        ADJ[Claims Adjuster
Settlement Review]
        SUP[Supervisor / Compliance]
    end

    EM -->|Claim + Attachments| SES
    SES -->|Trigger| LAM
    WC -->|Chat Session| WAPI
    WAPI --> CON
    SOC -->|DM| EU
    EU --> CON
    PH -->|PSTN| CON
    SMS -->|Two-way| SAPI
    SAPI --> CON

    CON -->|Classify| LEX
    LEX -->|High Confidence| DDB
    LEX -->|Complex / Fraud| AIAG

    LAM -->|Parse Email| AIAG
    LAM -->|Extract Images| VISION
    LAM -->|Parse Documents| TEX
    LAM -->|Fraud Query| NEP
    LAM -->|Telematics Pull| IOT
    LAM -->|Social Check| SOCIAL

    VISION -->|Manipulation Score| S3
    TEX -->|Structured Data| DDB
    NEP -->|Graph Features| SMG
    SMG -->|Risk Score| EB

    EB -->|Fast Track| SF
    SF -->|Approve| ADJ
    SF -->|Investigate| CASES
    SF -->|Deny| OUTEMAIL
    SF -->|Payout| PLAID

    EB -->|Alert Campaign| OC
    OC -->|Fraud Alert Voice| PH
    OC -->|Evidence Request| OUTSMS
    OUTSMS --> SMS
    OC -->|Settlement Offer| OUTEMAIL
    OUTEMAIL --> EM

    DDB -->|Fetch Context| CPROF
    CPROF -->|Enrich| AIAG
    AIAG -->|API Tool Use| LAM
    LAM -->|Claim History| VERISK
    LAM -->|Ownership Check| DMV
    LAM -->|Account Verify| PLAID
    LAM -->|Update Case| CASES
    LAM -->|Persist State| DDB

    AIAG -->|Autonomous Response| CON
    CON -->|SIU Escalation| INV
    INV -->|Copilot| QIN[Amazon Q in Connect]
    QIN -->|Dossier + Questions| INV
    INV -->|Chart Review| CPROF

    CL -->|Biometrics + Summary| CASES
    CL -->|Recording| S3
    BED -->|PII Redaction| S3
    BED -->|Coverage Guardrails| AIAG

    ADJ -->|Settlement Auth| DOCUSIGN
    DOCUSIGN -->|Release| EM

    CW -->|Fraud Alert| SUP
    XRAY -->|Trace| LAM
    QS -->|Executive Dashboard| SUP
    IAM -->|Audit Log| S3
    KMS -->|Encrypt| S3
    WAF -->|Protect| WAPI
```

### Legend
- **Solid arrows:** Real-time synchronous flow
- **Dashed arrows:** Async / event-driven
- **Blue subgraphs:** AWS managed services
- **Green subgraphs:** Third-party integrations
- **Orange subgraphs:** Human SIU / adjuster layer
- **Red border:** Fraud-sensitive evidence paths with litigation-hold requirements

### Key Design Decisions
1. **Evidence photos never touch the claim system unvalidated.** Every uploaded image passes through Bedrock vision analysis for manipulation detection before being committed to the S3 evidence vault.
2. **GNN fraud model runs asynchronously.** Claims are never blocked waiting for graph scoring; fast-track decisions use cached scores or rules-based fallback.
3. **Social-media checks are scoped to public data only.** Lambda queries public APIs with rate limiting; no private profile scraping. Results are hashed and retained only for investigation duration.
4. **Neptune graph is updated nightly.** New claim-repair-witness edges are batched via Glue ETL to avoid write contention during peak submission hours.
5. **Contact Lens voice biometrics are opt-in.** Policyholders consent during first call; biometric templates are encrypted with KMS and never leave Connect.
6. **ACH payouts require dual verification.** Plaid confirms account ownership + claimant matches policyholder name before any funds transfer.

---

*Generated: 2026-06-11 | Tool: Mermaid v10+*

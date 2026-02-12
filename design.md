# VitalFlow AI - Design Document

## 1. System Overview

**Project:** VitalFlow AI  
**Architecture:** AWS Serverless  
**Primary Services:** Amazon Bedrock, Lambda, Transcribe Medical, Textract, DynamoDB, S3  
**Design Philosophy:** Serverless-first, HIPAA-compliant, Human-in-the-loop

### 1.1 Design Goals

- Scalable serverless architecture supporting 10,000+ daily appointments
- Sub-3-second response times for critical operations
- 99.9% availability with automated failover
- Zero-trust security model with end-to-end encryption
- Modular design enabling independent service updates

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────┐
│   Patient Web   │
│   Application   │
│  (React + AWS   │
│    Amplify)     │
└────────┬────────┘
         │
         ├──────────────────────────────────────┐
         │                                      │
         ▼                                      ▼
┌────────────────┐                    ┌────────────────┐
│  Voice Input   │                    │   Document     │
│   Processing   │                    │    Upload      │
│  (Transcribe   │                    │   (S3 + API    │
│   Medical)     │                    │    Gateway)    │
└────────┬───────┘                    └────────┬───────┘
         │                                      │
         ▼                                      ▼
┌────────────────────────────────────────────────────┐
│         AWS Lambda Orchestration Layer             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────┐ │
│  │  Interview   │  │ Summarization│  │  Prior   │ │
│  │ Orchestrator │  │   Engine     │  │   Auth   │ │
│  └──────────────┘  └──────────────┘  └──────────┘ │
└────────┬───────────────────┬───────────────┬───────┘
         │                   │               │
         ▼                   ▼               ▼
┌────────────────┐  ┌────────────────┐  ┌──────────┐
│  Amazon        │  │   Amazon S3    │  │ DynamoDB │
│  Bedrock       │  │  (Documents &  │  │ (Patient │
│ (Claude 3)     │  │    Audio)      │  │  Data)   │
└────────────────┘  └────────────────┘  └──────────┘
         │
         ▼
┌────────────────┐
│  Amazon        │
│  Textract      │
│  (OCR)         │
└────────────────┘
```

### 2.2 Component Architecture


#### Frontend Layer
- **Technology:** React.js with TypeScript
- **Hosting:** AWS Amplify (CI/CD, hosting, CDN)
- **Authentication:** Amazon Cognito (MFA enabled)
- **State Management:** React Context + React Query
- **UI Framework:** Material-UI with healthcare-specific theming

#### API Layer
- **Service:** Amazon API Gateway (REST + WebSocket)
- **Authentication:** Cognito User Pools + JWT
- **Rate Limiting:** 1000 requests/minute per user
- **CORS:** Configured for web application domain only

#### Compute Layer
- **Service:** AWS Lambda (Python 3.11)
- **Memory:** 1024-3008 MB based on function
- **Timeout:** 30s (API), 15min (batch processing)
- **Concurrency:** Reserved capacity for critical functions

#### AI/ML Layer
- **Conversation Engine:** Amazon Bedrock (Claude 3 Sonnet)
- **Voice Processing:** Amazon Transcribe Medical
- **Document Intelligence:** Amazon Textract
- **Guardrails:** Custom prompt engineering + output validation

#### Data Layer
- **Structured Data:** Amazon DynamoDB
- **Document Storage:** Amazon S3 (versioning enabled)
- **Caching:** Amazon ElastiCache (Redis)
- **Search:** Amazon OpenSearch (for historical queries)

## 3. Detailed Component Design

### 3.1 Voice Intake System

#### 3.1.1 Audio Capture Module
```
Component: AudioCaptureService
Responsibilities:
- Capture audio from browser microphone
- Stream audio chunks to backend
- Handle connection interruptions
- Provide visual feedback to user

Technology Stack:
- WebRTC for audio capture
- WebSocket for streaming
- Audio format: PCM 16-bit, 16kHz mono
```

#### 3.1.2 Transcription Service
```
Component: TranscriptionService
AWS Service: Amazon Transcribe Medical
Configuration:
- Specialty: PRIMARYCARE
- Type: CONVERSATION
- Vocabulary: Custom medical terms
- Real-time streaming enabled

Output Format:
{
  "transcript": "I have a sharp pain in my lower back",
  "confidence": 0.98,
  "medical_entities": ["pain", "lower back"],
  "timestamp": "2026-02-12T10:30:00Z"
}
```

### 3.2 Conversational AI Agent

#### 3.2.1 Interview Orchestrator
```
Component: InterviewOrchestrator
Lambda Function: vitalflow-interview-orchestrator
Runtime: Python 3.11
Memory: 2048 MB

Workflow:
1. Receive initial patient complaint
2. Analyze complaint using Bedrock
3. Generate follow-up questions
4. Maintain conversation context
5. Calculate triage score
6. Book appointment when complete

Bedrock Configuration:
- Model: anthropic.claude-3-sonnet-20240229-v1:0
- Temperature: 0.3 (consistent medical responses)
- Max tokens: 2048
- System prompt: Clinical interview guidelines
```

#### 3.2.2 Triage Scoring Engine
```
Component: TriageScorer
Algorithm: Rule-based + AI-assisted

Scoring Criteria:
Level 5 (Emergency): Life-threatening symptoms
  - Chest pain with radiation
  - Difficulty breathing
  - Severe bleeding
  - Loss of consciousness

Level 4 (Urgent): Needs same-day care
  - High fever (>103°F)
  - Severe pain (8-10/10)
  - Acute injury

Level 3 (Semi-urgent): 2-3 days
  - Moderate pain (5-7/10)
  - Persistent symptoms
  - Follow-up needed

Level 2 (Routine): 1-2 weeks
  - Mild symptoms
  - Preventive care
  - Chronic condition management

Level 1 (Non-urgent): Flexible scheduling
  - Annual checkups
  - Medication refills
  - Administrative visits

Output:
{
  "triage_score": 4,
  "urgency_level": "Urgent",
  "reasoning": "Patient reports severe pain (8/10) with acute onset",
  "recommended_timeframe": "same_day",
  "alert_provider": true
}
```

### 3.3 Clinical Summarization System

#### 3.3.1 RAG (Retrieval Augmented Generation) Pipeline
```
Component: ClinicalSummarizer
Lambda Function: vitalflow-summarizer
Memory: 3008 MB (for large document processing)

Pipeline Stages:

Stage 1: Document Retrieval
- Query DynamoDB for patient ID
- Retrieve document references from S3
- Filter by relevance to current complaint
- Rank by recency and importance

Stage 2: Document Processing
- Extract text from PDFs using Textract
- Parse structured data (labs, vitals)
- Chunk documents for context window
- Create embeddings for semantic search

Stage 3: Context Assembly
- Combine interview transcript
- Add relevant historical documents
- Include current medications/allergies
- Prepare prompt for Bedrock

Stage 4: SOAP Note Generation
- Generate structured clinical note
- Include citations for all claims
- Flag uncertain information
- Format for EHR compatibility

Stage 5: Validation
- Check for hallucinations
- Verify citations exist
- Ensure medical terminology accuracy
- Mark as "Draft - Requires Review"
```

#### 3.3.2 SOAP Note Structure
```
Output Format:

SUBJECTIVE:
- Chief Complaint: [Patient's primary concern]
- History of Present Illness: [Detailed symptom description]
- Review of Systems: [Relevant positive/negative findings]
- Past Medical History: [Relevant conditions] [Citation: doc_id]
- Medications: [Current medications] [Citation: doc_id]
- Allergies: [Known allergies] [Citation: doc_id]

OBJECTIVE:
- Vital Signs: [If available from recent visits]
- Physical Exam: [Not applicable - pre-visit]
- Labs/Imaging: [Recent results if relevant] [Citation: doc_id]

ASSESSMENT:
- Differential Diagnosis: [AI-suggested possibilities]
- Risk Factors: [Identified risk factors]
- Triage Score: [1-5 with reasoning]

PLAN:
- Appointment scheduled: [Date/Time]
- Recommended workup: [Suggested tests/procedures]
- Prior authorization needed: [Yes/No - which procedures]
- Patient instructions: [Pre-visit preparation]

CITATIONS:
[1] Medical_History_2024.pdf, Page 3
[2] Lab_Results_2025-11.pdf
[3] Current_Interview_Transcript.txt, Line 45-52

DISCLAIMER: This is an AI-generated draft requiring physician review and approval.
```

### 3.4 Document Intelligence System

#### 3.4.1 Insurance Card Processing
```
Component: InsuranceCardProcessor
AWS Service: Amazon Textract
API: AnalyzeDocument with FORMS feature

Extraction Fields:
- Insurance Provider Name
- Policy Number
- Group Number
- Member ID
- Effective Date
- Copay Information
- Contact Numbers

Validation:
- Verify policy number format
- Check expiration date
- Validate against known insurers
- Flag incomplete information

Output:
{
  "provider": "Blue Cross Blue Shield",
  "policy_number": "ABC123456789",
  "member_id": "987654321",
  "group_number": "GRP001",
  "effective_date": "2025-01-01",
  "copay_primary": "$25",
  "confidence_score": 0.96,
  "requires_verification": false
}
```

#### 3.4.2 Prior Authorization Generator
```
Component: PriorAuthGenerator
Lambda Function: vitalflow-prior-auth

Input:
- Patient symptoms/diagnosis
- Requested procedure/test
- Insurance information
- Clinical justification

Process:
1. Identify procedure codes (CPT)
2. Map to diagnosis codes (ICD-10)
3. Retrieve insurance requirements
4. Generate authorization form
5. Attach supporting documentation

Output: PDF form ready for submission
```

### 3.5 Provider Dashboard

#### 3.5.1 Dashboard Components
```
Component: ProviderDashboard
Features:

1. Appointment Queue
   - Sorted by triage score
   - Color-coded urgency indicators
   - One-click access to patient summary

2. Patient Summary View
   - Chief complaint (prominent)
   - Triage score with reasoning
   - AI-generated SOAP note
   - Historical records timeline
   - Pending prior authorizations

3. Review Workflow
   - Edit/approve SOAP note
   - Add clinical observations
   - Sign and finalize
   - Push to EHR (future)

4. Analytics Dashboard
   - Daily appointment volume
   - Triage distribution
   - Average intake time
   - Documentation time saved
```

## 4. Data Models

### 4.1 DynamoDB Tables

#### Table: Patients
```
Primary Key: patient_id (String)
Sort Key: N/A

Attributes:
- patient_id: UUID
- first_name: String
- last_name: String
- date_of_birth: String (ISO 8601)
- contact_phone: String (encrypted)
- contact_email: String (encrypted)
- insurance_info: Map
- created_at: Number (timestamp)
- updated_at: Number (timestamp)

GSI: email-index (for login lookup)
```

#### Table: Appointments
```
Primary Key: appointment_id (String)
Sort Key: N/A

Attributes:
- appointment_id: UUID
- patient_id: String
- provider_id: String
- scheduled_time: Number (timestamp)
- triage_score: Number (1-5)
- status: String (scheduled|completed|cancelled)
- interview_transcript_s3: String
- soap_note_s3: String
- created_at: Number

GSI: patient-appointments (patient_id, scheduled_time)
GSI: provider-schedule (provider_id, scheduled_time)
```

#### Table: ClinicalDocuments
```
Primary Key: document_id (String)
Sort Key: patient_id (String)

Attributes:
- document_id: UUID
- patient_id: String
- document_type: String (lab|imaging|history|insurance)
- s3_key: String
- upload_date: Number
- extracted_data: Map
- textract_job_id: String

GSI: patient-documents (patient_id, upload_date)
```

### 4.2 S3 Bucket Structure
```
vitalflow-documents-{env}/
├── audio-recordings/
│   └── {patient_id}/
│       └── {appointment_id}/
│           └── recording.wav
├── medical-documents/
│   └── {patient_id}/
│       ├── labs/
│       ├── imaging/
│       └── history/
├── insurance-cards/
│   └── {patient_id}/
│       └── card_{timestamp}.jpg
└── soap-notes/
    └── {appointment_id}/
        ├── draft.json
        └── final.pdf
```

## 5. Security Architecture

### 5.1 Authentication & Authorization
```
Service: Amazon Cognito User Pools

User Types:
1. Patients
   - Self-registration with email verification
   - MFA required
   - Access: Own records only

2. Providers
   - Admin-provisioned accounts
   - MFA required
   - Access: Assigned patients

3. Administrators
   - Admin-provisioned accounts
   - Hardware MFA required
   - Access: System configuration

Authorization Model:
- Role-Based Access Control (RBAC)
- Fine-grained permissions via IAM policies
- API Gateway authorizers for all endpoints
```

### 5.2 Data Encryption
```
At Rest:
- S3: AES-256 encryption (SSE-S3)
- DynamoDB: AWS-managed keys (SSE-KMS)
- Secrets: AWS Secrets Manager

In Transit:
- TLS 1.3 for all connections
- Certificate pinning for mobile (future)
- VPC endpoints for AWS service communication

Application-Level:
- PII fields encrypted with customer-managed keys
- Field-level encryption for sensitive data
- Tokenization for payment information
```

### 5.3 Compliance & Auditing
```
HIPAA Compliance:
- BAA signed with AWS
- Audit logging enabled (CloudTrail)
- Access logs for all data operations
- Encryption enforced
- Minimum necessary access principle

Audit Trail:
- Who accessed what data
- When access occurred
- What changes were made
- IP address and user agent
- Retention: 7 years
```

## 6. AI Safety & Guardrails

### 6.1 Hallucination Prevention
```
Strategy: Multi-layered validation

Layer 1: Prompt Engineering
- Explicit instructions to cite sources
- Instruction to admit uncertainty
- Prohibition on making diagnoses

Layer 2: Output Validation
- Parse citations and verify existence
- Check medical terminology against ontology
- Flag unsupported claims

Layer 3: Human Review
- All outputs marked as "Draft"
- Physician approval required
- Edit capability before finalization

Layer 4: Feedback Loop
- Track physician edits
- Identify common errors
- Retrain prompts based on patterns
```

### 6.2 Bias Mitigation
```
Training Data:
- Synthea-generated diverse patient population
- Balanced across demographics
- Multiple languages (future)

Monitoring:
- Track triage score distribution by demographics
- Alert on statistical anomalies
- Regular bias audits

Transparency:
- Explain triage reasoning
- Show confidence scores
- Allow provider override
```

## 7. Performance Optimization

### 7.1 Caching Strategy
```
ElastiCache (Redis):
- Patient demographic data (TTL: 1 hour)
- Provider schedules (TTL: 15 minutes)
- Insurance verification results (TTL: 24 hours)
- Common medical terminology (TTL: 7 days)

CloudFront CDN:
- Static assets (React app)
- Public documentation
- Edge locations for low latency
```

### 7.2 Lambda Optimization
```
Cold Start Mitigation:
- Provisioned concurrency for critical functions
- Lambda SnapStart for Java functions (if used)
- Lightweight dependencies

Memory Allocation:
- Interview Orchestrator: 2048 MB
- Summarizer: 3008 MB
- API handlers: 1024 MB
- Optimized based on profiling

Async Processing:
- SQS queues for non-critical tasks
- Step Functions for complex workflows
- EventBridge for event-driven architecture
```

## 8. Monitoring & Observability

### 8.1 Metrics
```
CloudWatch Metrics:

Application Metrics:
- Interview completion rate
- Average interview duration
- SOAP note generation time
- Triage score distribution
- Prior auth success rate

System Metrics:
- Lambda invocation count/errors
- API Gateway latency
- DynamoDB throttles
- S3 request rate
- Bedrock token usage

Business Metrics:
- Daily active users
- Appointments booked
- Provider satisfaction scores
- Time saved per appointment
```

### 8.2 Logging
```
CloudWatch Logs:

Log Groups:
- /aws/lambda/vitalflow-*
- /aws/apigateway/vitalflow
- /application/audit-trail

Log Levels:
- ERROR: System failures
- WARN: Degraded performance
- INFO: Business events
- DEBUG: Detailed troubleshooting (dev only)

Structured Logging:
{
  "timestamp": "2026-02-12T10:30:00Z",
  "level": "INFO",
  "service": "interview-orchestrator",
  "patient_id": "hashed_id",
  "event": "interview_completed",
  "duration_ms": 450000,
  "triage_score": 3
}
```

### 8.3 Alerting
```
SNS Topics:

Critical Alerts (PagerDuty):
- System downtime
- Data loss events
- Security breaches
- HIPAA violations

Warning Alerts (Email):
- High error rates (>1%)
- Latency degradation (>5s)
- Cost anomalies
- Capacity thresholds

Info Alerts (Dashboard):
- Daily summary reports
- Usage statistics
- Performance trends
```

## 9. Deployment Architecture

### 9.1 Infrastructure as Code
```
Tool: AWS CDK (Python)

Stack Organization:
- NetworkStack: VPC, subnets, security groups
- DataStack: DynamoDB, S3, ElastiCache
- ComputeStack: Lambda functions, layers
- AIStack: Bedrock configurations
- FrontendStack: Amplify, CloudFront
- MonitoringStack: CloudWatch, alarms

Environments:
- dev: Development testing
- staging: Pre-production validation
- prod: Production environment
```

### 9.2 CI/CD Pipeline
```
Tool: AWS CodePipeline + GitHub Actions

Pipeline Stages:

1. Source
   - GitHub webhook trigger
   - Branch: main (prod), develop (staging)

2. Build
   - Run unit tests
   - Run integration tests
   - Build Lambda packages
   - Build React application
   - Security scanning (Snyk)

3. Deploy
   - CDK deploy to target environment
   - Database migrations
   - Smoke tests

4. Validation
   - End-to-end tests
   - Performance tests
   - Rollback on failure

Deployment Strategy:
- Blue/Green for Lambda
- Canary for API Gateway
- Rolling for frontend
```

## 10. Disaster Recovery

### 10.1 Backup Strategy
```
DynamoDB:
- Point-in-time recovery enabled
- Daily backups to S3
- Cross-region replication (prod only)
- Retention: 30 days

S3:
- Versioning enabled
- Cross-region replication
- Lifecycle policies for archival
- Glacier for long-term storage (>1 year)

Configuration:
- Infrastructure code in Git
- Secrets in AWS Secrets Manager
- Automated backup verification
```

### 10.2 Recovery Procedures
```
RTO (Recovery Time Objective): 4 hours
RPO (Recovery Point Objective): 1 hour

Failure Scenarios:

1. Region Failure
   - Failover to secondary region
   - DNS update via Route 53
   - Restore from cross-region replicas

2. Data Corruption
   - Restore from point-in-time backup
   - Validate data integrity
   - Replay transactions if needed

3. Security Incident
   - Isolate affected resources
   - Rotate all credentials
   - Forensic analysis
   - Restore from clean backup
```

## 11. Future Enhancements

### 11.1 Phase 2 Features
- EHR Integration (FHIR API)
- Multilingual Support (AWS Translate)
- Post-visit Follow-up Automation
- Mobile Native Applications (iOS/Android)

### 11.2 Phase 3 Features
- Telemedicine Video Integration
- Prescription Management
- Lab Result Integration
- Wearable Device Data Ingestion

### 11.3 Scalability Roadmap
- Multi-region deployment
- Edge computing for voice processing
- GraphQL API for flexible queries
- Real-time collaboration features

## 12. Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | React.js + TypeScript | User interface |
| Hosting | AWS Amplify | Web hosting + CI/CD |
| API | API Gateway | REST + WebSocket APIs |
| Compute | AWS Lambda (Python) | Serverless functions |
| AI/ML | Amazon Bedrock (Claude 3) | Conversation + Summarization |
| Voice | Transcribe Medical | Speech-to-text |
| OCR | Amazon Textract | Document extraction |
| Database | DynamoDB | NoSQL data store |
| Storage | Amazon S3 | Document storage |
| Cache | ElastiCache (Redis) | Performance optimization |
| Auth | Amazon Cognito | User authentication |
| Monitoring | CloudWatch | Logs + Metrics |
| IaC | AWS CDK (Python) | Infrastructure deployment |

## 13. Design Principles

1. **Serverless First:** Minimize operational overhead, maximize scalability
2. **Security by Design:** Encryption, least privilege, audit everything
3. **Human-in-the-Loop:** AI assists, humans decide
4. **Fail Safe:** Graceful degradation, no data loss
5. **Observable:** Comprehensive logging and monitoring
6. **Modular:** Independent services, clear interfaces
7. **Cost-Optimized:** Pay for what you use, optimize continuously

---

**Document Version:** 1.0  
**Last Updated:** February 12, 2026  
**Status:** Approved for Implementation

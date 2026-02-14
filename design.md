# JeevanRaksha - System Design Document

## Table of Contents
1. [System Architecture](#system-architecture)
2. [Module Design](#module-design)
3. [Data Flow Architecture](#data-flow-architecture)
4. [Database Design](#database-design)
5. [Technology Stack](#technology-stack)
6. [Security Architecture](#security-architecture)
7. [API Design](#api-design)
8. [Deployment Architecture](#deployment-architecture)

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Presentation Layer                       │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   Mobile Apps   │    Web Portal   │    Emergency Kiosks         │
│   (iOS/Android) │   (React SPA)   │    (Offline Capable)        │
└─────────────────┴─────────────────┴─────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                         │
├─────────────────────────────────────────────────────────────────┤
│  • Authentication & Authorization                               │
│  • Rate Limiting & Throttling                                  │
│  • Request Routing & Load Balancing                            │
│  • API Versioning & Documentation                              │
└─────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────────┐
│                    Microservices Layer                         │
├─────────────┬─────────────┬─────────────┬─────────────────────┤
│   Patient   │   Medical   │  Emergency  │    Integration      │
│   Service   │   Records   │   Access    │    Service          │
│             │   Service   │   Service   │                     │
├─────────────┼─────────────┼─────────────┼─────────────────────┤
│    AI/ML    │   Notification │ Analytics │    Audit &         │
│   Service   │    Service     │  Service  │   Compliance       │
└─────────────┴─────────────────┴───────────┴─────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────────┐
│                      Data Layer                                │
├─────────────┬─────────────┬─────────────┬─────────────────────┤
│  PostgreSQL │   MongoDB   │    Redis    │    Elasticsearch    │
│ (Relational)│ (Documents) │   (Cache)   │     (Search)        │
├─────────────┼─────────────┼─────────────┼─────────────────────┤
│   AWS S3    │   Message   │  Blockchain │    Data Lake        │
│ (File Store)│   Queue     │ (Audit Log) │   (Analytics)       │
└─────────────┴─────────────┴─────────────┴─────────────────────┘
```

### Architecture Principles

1. **Microservices Architecture**: Loosely coupled services for independent scaling and deployment
2. **Event-Driven Design**: Asynchronous communication using message queues
3. **CQRS Pattern**: Separate read and write operations for optimal performance
4. **Zero-Trust Security**: Every request authenticated and authorized
5. **Cloud-Native**: Containerized services with auto-scaling capabilities

## Module Design

### Core Modules

#### 1. Patient Management Module
```
PatientService/
├── controllers/
│   ├── PatientController.js
│   ├── ProfileController.js
│   └── ConsentController.js
├── services/
│   ├── PatientService.js
│   ├── IdentityVerificationService.js
│   └── ConsentManagementService.js
├── models/
│   ├── Patient.js
│   ├── Profile.js
│   └── Consent.js
└── validators/
    ├── PatientValidator.js
    └── ProfileValidator.js
```

**Responsibilities:**
- Patient registration and profile management
- Identity verification and KYC
- Consent management for data sharing
- Emergency contact management

#### 2. Medical Records Module
```
MedicalRecordsService/
├── controllers/
│   ├── RecordsController.js
│   ├── DocumentController.js
│   └── VersionController.js
├── services/
│   ├── RecordStorageService.js
│   ├── DocumentProcessingService.js
│   ├── OCRService.js
│   └── ValidationService.js
├── models/
│   ├── MedicalRecord.js
│   ├── Document.js
│   └── RecordVersion.js
└── processors/
    ├── PDFProcessor.js
    ├── ImageProcessor.js
    └── HL7Processor.js
```

**Responsibilities:**
- Medical record storage and retrieval
- Document processing and OCR
- Data validation and quality checks
- Version control and audit trails

#### 3. Emergency Access Module
```
EmergencyAccessService/
├── controllers/
│   ├── EmergencyController.js
│   ├── QRCodeController.js
│   └── OfflineController.js
├── services/
│   ├── EmergencyAccessService.js
│   ├── QRCodeService.js
│   ├── GeolocationService.js
│   └── OfflineSyncService.js
├── models/
│   ├── EmergencyAccess.js
│   ├── AccessLog.js
│   └── OfflineData.js
└── cache/
    ├── CriticalDataCache.js
    └── OfflineDataManager.js
```

**Responsibilities:**
- Emergency access via QR codes/NFC
- Offline critical data access
- Emergency service integration
- Access logging and audit

#### 4. AI/ML Processing Module
```
AIMLService/
├── controllers/
│   ├── SummarizationController.js
│   ├── TranslationController.js
│   └── AnalyticsController.js
├── services/
│   ├── MedicalSummarizationService.js
│   ├── TerminologyTranslationService.js
│   ├── RiskAssessmentService.js
│   └── InsightGenerationService.js
├── models/
│   ├── MLModel.js
│   ├── Summary.js
│   └── Insight.js
└── ml/
    ├── summarization_model/
    ├── translation_model/
    └── risk_assessment_model/
```

**Responsibilities:**
- Medical history summarization
- Medical terminology translation
- Risk factor identification
- Health insights generation

#### 5. Integration Module
```
IntegrationService/
├── controllers/
│   ├── HospitalIntegrationController.js
│   ├── HL7Controller.js
│   └── FHIRController.js
├── services/
│   ├── HospitalAPIService.js
│   ├── HL7ProcessingService.js
│   ├── FHIRMappingService.js
│   └── DataSynchronizationService.js
├── models/
│   ├── HospitalConnection.js
│   ├── DataMapping.js
│   └── SyncStatus.js
└── adapters/
    ├── HL7Adapter.js
    ├── FHIRAdapter.js
    └── CustomAPIAdapter.js
```

**Responsibilities:**
- Hospital system integration
- HL7/FHIR data processing
- Data synchronization
- Third-party API management

## Data Flow Architecture

### 1. Patient Registration Flow
```
Mobile App → API Gateway → Patient Service → Identity Verification → Database
     ↓
Notification Service → SMS/Email Confirmation → Patient Activation
```

### 2. Medical Record Upload Flow
```
Hospital System → Integration Service → Data Validation → AI Processing
     ↓                    ↓                    ↓              ↓
File Storage ← Document Processing ← OCR Service ← Medical Records Service
     ↓
Search Index Update → Notification → Patient App
```

### 3. Emergency Access Flow
```
QR Code Scan → Emergency Access Service → Authentication → Critical Data Cache
     ↓                    ↓                     ↓              ↓
Access Logging → Audit Service → Real-time Alerts → Emergency Contacts
```

### 4. AI Summarization Flow
```
Medical Records → AI/ML Service → NLP Processing → Summary Generation
     ↓                ↓              ↓               ↓
Context Analysis → Risk Assessment → Insight Generation → Patient Dashboard
```

## Database Design

### Primary Database (PostgreSQL)

#### Patients Table
```sql
CREATE TABLE patients (
    patient_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    national_id VARCHAR(50) UNIQUE NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    date_of_birth DATE NOT NULL,
    gender VARCHAR(10),
    blood_type VARCHAR(5),
    phone_number VARCHAR(20),
    email VARCHAR(255),
    emergency_contact_name VARCHAR(200),
    emergency_contact_phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT true
);
```

#### Medical Records Table
```sql
CREATE TABLE medical_records (
    record_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES patients(patient_id),
    hospital_id UUID REFERENCES hospitals(hospital_id),
    record_type VARCHAR(50) NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    record_date DATE NOT NULL,
    doctor_name VARCHAR(200),
    department VARCHAR(100),
    diagnosis TEXT,
    treatment TEXT,
    medications JSONB,
    allergies JSONB,
    vital_signs JSONB,
    lab_results JSONB,
    document_urls TEXT[],
    is_critical BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Emergency Access Logs Table
```sql
CREATE TABLE emergency_access_logs (
    log_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES patients(patient_id),
    accessed_by VARCHAR(200) NOT NULL,
    access_method VARCHAR(50) NOT NULL, -- QR, NFC, Emergency Override
    access_location POINT,
    hospital_id UUID REFERENCES hospitals(hospital_id),
    access_reason TEXT,
    data_accessed JSONB,
    access_timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    session_duration INTERVAL
);
```

### Document Database (MongoDB)

#### Medical Documents Collection
```javascript
{
  _id: ObjectId,
  recordId: UUID,
  patientId: UUID,
  documentType: String, // "lab_report", "prescription", "scan", "discharge_summary"
  fileName: String,
  fileSize: Number,
  mimeType: String,
  s3Url: String,
  ocrText: String,
  extractedData: {
    medications: [String],
    allergies: [String],
    diagnoses: [String],
    procedures: [String],
    vitals: Object
  },
  processingStatus: String, // "pending", "processed", "failed"
  createdAt: Date,
  updatedAt: Date
}
```

#### AI Summaries Collection
```javascript
{
  _id: ObjectId,
  patientId: UUID,
  summaryType: String, // "complete", "emergency", "condition_specific"
  summary: {
    criticalInfo: {
      allergies: [String],
      currentMedications: [Object],
      chronicConditions: [String],
      recentProcedures: [Object]
    },
    timeline: [Object],
    riskFactors: [String],
    recommendations: [String]
  },
  generatedAt: Date,
  validUntil: Date,
  confidence: Number
}
```

### Cache Database (Redis)

#### Critical Data Cache Structure
```
patient:{patientId}:critical = {
  bloodType: "O+",
  allergies: ["penicillin", "shellfish"],
  currentMedications: [...],
  emergencyContacts: [...],
  chronicConditions: [...],
  lastUpdated: timestamp
}

patient:{patientId}:summary = {
  completeSummary: "...",
  emergencySummary: "...",
  generatedAt: timestamp,
  expiresAt: timestamp
}
```

## Technology Stack

### Backend Services
- **Runtime**: Node.js 18+ with TypeScript
- **Framework**: Express.js with Helmet for security
- **API Documentation**: OpenAPI 3.0 with Swagger UI
- **Authentication**: JWT with refresh tokens
- **Validation**: Joi for request validation

### Databases
- **Primary Database**: PostgreSQL 14+ with read replicas
- **Document Store**: MongoDB 6.0+ for unstructured data
- **Cache**: Redis 7.0+ for session and critical data caching
- **Search Engine**: Elasticsearch 8.0+ for full-text search
- **File Storage**: AWS S3 with CloudFront CDN

### AI/ML Stack
- **ML Framework**: TensorFlow 2.x / PyTorch
- **NLP**: spaCy, Transformers (Hugging Face)
- **Medical NLP**: ClinicalBERT, BioBERT
- **OCR**: Tesseract with custom medical models
- **Model Serving**: TensorFlow Serving / MLflow

### Frontend
- **Web Application**: React 18 with TypeScript
- **State Management**: Redux Toolkit
- **UI Framework**: Material-UI / Ant Design
- **Mobile Apps**: React Native with Expo
- **Offline Support**: Redux Persist + AsyncStorage

### Infrastructure
- **Cloud Provider**: AWS (multi-region deployment)
- **Containerization**: Docker with multi-stage builds
- **Orchestration**: Kubernetes (EKS)
- **Service Mesh**: Istio for microservices communication
- **Monitoring**: Prometheus + Grafana + ELK Stack

### DevOps & CI/CD
- **Version Control**: Git with GitFlow
- **CI/CD**: GitHub Actions / Jenkins
- **Infrastructure as Code**: Terraform
- **Configuration Management**: Helm charts
- **Security Scanning**: SonarQube, OWASP ZAP

## Security Architecture

### Authentication & Authorization
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client App    │───▶│   API Gateway   │───▶│  Auth Service   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       ▼                       ▼
         │              ┌─────────────────┐    ┌─────────────────┐
         │              │  Rate Limiting  │    │   JWT Token     │
         │              │   & Throttling  │    │   Validation    │
         │              └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Encrypted      │    │   Request       │    │   Role-Based    │
│  Communication  │    │   Routing       │    │   Access        │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Data Encryption Strategy
- **At Rest**: AES-256 encryption for all databases
- **In Transit**: TLS 1.3 for all communications
- **Application Level**: Field-level encryption for PII
- **Key Management**: AWS KMS with key rotation

### Security Layers
1. **Network Security**: VPC with private subnets, WAF
2. **Application Security**: OWASP Top 10 compliance
3. **Data Security**: Encryption, masking, tokenization
4. **Access Security**: MFA, RBAC, audit logging
5. **Compliance**: HIPAA, GDPR, SOC 2 Type II

## API Design

### RESTful API Structure
```
/api/v1/
├── /auth
│   ├── POST /login
│   ├── POST /logout
│   ├── POST /refresh
│   └── POST /verify-mfa
├── /patients
│   ├── GET /{patientId}
│   ├── PUT /{patientId}
│   ├── POST /{patientId}/consent
│   └── GET /{patientId}/summary
├── /medical-records
│   ├── GET /patient/{patientId}
│   ├── POST /patient/{patientId}
│   ├── PUT /{recordId}
│   └── DELETE /{recordId}
├── /emergency
│   ├── POST /access
│   ├── GET /critical-data/{patientId}
│   └── POST /log-access
├── /integration
│   ├── POST /hl7/inbound
│   ├── POST /fhir/inbound
│   └── GET /sync-status
└── /ai
    ├── POST /summarize
    ├── POST /translate
    └── GET /insights/{patientId}
```

### GraphQL Schema (Alternative)
```graphql
type Patient {
  id: ID!
  nationalId: String!
  firstName: String!
  lastName: String!
  dateOfBirth: Date!
  bloodType: String
  medicalRecords: [MedicalRecord!]!
  criticalInfo: CriticalInfo!
  summary: PatientSummary
}

type MedicalRecord {
  id: ID!
  type: RecordType!
  title: String!
  date: Date!
  hospital: Hospital!
  doctor: String
  diagnosis: String
  medications: [Medication!]!
  documents: [Document!]!
}

type Query {
  patient(id: ID!): Patient
  emergencyAccess(qrCode: String!): CriticalInfo
  medicalRecords(patientId: ID!, filter: RecordFilter): [MedicalRecord!]!
}

type Mutation {
  updatePatient(id: ID!, input: PatientInput!): Patient!
  addMedicalRecord(patientId: ID!, input: RecordInput!): MedicalRecord!
  generateSummary(patientId: ID!, type: SummaryType!): PatientSummary!
}
```

## Deployment Architecture

### Multi-Region Deployment
```
┌─────────────────────────────────────────────────────────────────┐
│                        Global Load Balancer                     │
│                         (AWS Route 53)                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┴─────────────┐
                │                           │
┌─────────────────────────────┐   ┌─────────────────────────────┐
│        Primary Region       │   │       Secondary Region      │
│         (us-east-1)         │   │        (eu-west-1)          │
├─────────────────────────────┤   ├─────────────────────────────┤
│  ┌─────────────────────────┐│   │  ┌─────────────────────────┐│
│  │     EKS Cluster         ││   │  │     EKS Cluster         ││
│  │  ┌─────┬─────┬─────┐   ││   │  │  ┌─────┬─────┬─────┐   ││
│  │  │ API │ ML  │ DB  │   ││   │  │  │ API │ ML  │ DB  │   ││
│  │  │ Svc │ Svc │ Svc │   ││   │  │  │ Svc │ Svc │ Svc │   ││
│  │  └─────┴─────┴─────┘   ││   │  │  └─────┴─────┴─────┘   ││
│  └─────────────────────────┘│   │  └─────────────────────────┘│
│                             │   │                             │
│  ┌─────────────────────────┐│   │  ┌─────────────────────────┐│
│  │     RDS PostgreSQL      ││   │  │    RDS Read Replica     ││
│  │    (Multi-AZ)           ││   │  │                         ││
│  └─────────────────────────┘│   │  └─────────────────────────┘│
└─────────────────────────────┘   └─────────────────────────────┘
```

### Container Orchestration
```yaml
# kubernetes-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: patient-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: patient-service
  template:
    metadata:
      labels:
        app: patient-service
    spec:
      containers:
      - name: patient-service
        image: jeevanraksha/patient-service:latest
        ports:
        - containerPort: 3000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: url
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
```

### Monitoring & Observability
- **Application Metrics**: Prometheus with custom metrics
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)
- **Tracing**: Jaeger for distributed tracing
- **Alerting**: PagerDuty integration for critical alerts
- **Health Checks**: Kubernetes liveness and readiness probes

---

*This design document provides the technical foundation for implementing the JeevanRaksha system. It should be reviewed and updated as the system evolves and new requirements emerge.*
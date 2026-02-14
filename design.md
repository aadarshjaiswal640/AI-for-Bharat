# System Design Document (SDD)
## ZK-Shield: Behavioral Analytics & Zero-Knowledge Authentication System

**Document Version:** 1.0  
**Date:** February 14, 2026  
**Project Name:** ZK-Shield  
**Architecture Model:** 3-Tier Architecture  
**Prepared By:** Architecture Team  

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [High-Level Architecture](#2-high-level-architecture)
3. [System Components](#3-system-components)
4. [Module Breakdown](#4-module-breakdown)
5. [Database Schema Design](#5-database-schema-design)
6. [API Design](#6-api-design)
7. [Data Flow](#7-data-flow)
8. [Deployment Architecture](#8-deployment-architecture)
9. [Technology Stack](#9-technology-stack)
10. [Security Architecture](#10-security-architecture)
11. [Performance Considerations](#11-performance-considerations)
12. [Scalability Strategy](#12-scalability-strategy)

---

## 1. Introduction

### 1.1 Purpose
This System Design Document (SDD) provides a comprehensive technical design for the ZK-Shield behavioral analytics and authentication system. It describes the system architecture, components, data models, APIs, and deployment strategy using a 3-tier architecture pattern.

### 1.2 Scope
This document covers the complete system design including:
- Presentation Layer (Client Tier)
- Application Layer (Business Logic Tier)
- Data Layer (Database Tier)
- Integration points and data flows
- Security and performance considerations

### 1.3 Design Principles
- **Separation of Concerns**: Clear boundaries between presentation, business logic, and data layers
- **Modularity**: Independent, reusable components
- **Scalability**: Horizontal and vertical scaling capabilities
- **Security First**: Privacy-preserving design with zero-knowledge proofs
- **Performance**: Optimized for real-time behavioral monitoring
- **Maintainability**: Clean code architecture with comprehensive documentation

### 1.4 References
- Software Requirements Specification (SRS) v1.0
- React 18 Architecture Best Practices
- RESTful API Design Guidelines
- PostgreSQL Database Design Patterns
- Zero-Knowledge Proof Implementation Standards

---

## 2. High-Level Architecture

### 2.1 3-Tier Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     PRESENTATION TIER (Client)                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  React SPA (Single Page Application)                      │  │
│  │  - UI Components (React 18)                               │  │
│  │  - State Management (Redux Toolkit)                       │  │
│  │  - Client-Side Routing (React Router v6)                  │  │
│  │  - Real-time Behavioral Tracking                          │  │
│  │  - Data Visualization (D3.js, Recharts)                   │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↕ HTTPS/REST API
┌─────────────────────────────────────────────────────────────────┐
│                   APPLICATION TIER (Business Logic)              │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  API Gateway / Load Balancer                              │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Microservices Architecture                               │  │
│  │  ┌────────────────┐  ┌────────────────┐                  │  │
│  │  │ Authentication │  │   Behavioral   │                  │  │
│  │  │    Service     │  │    Analytics   │                  │  │
│  │  └────────────────┘  └────────────────┘                  │  │
│  │  ┌────────────────┐  ┌────────────────┐                  │  │
│  │  │  Zero-Knowledge│  │     Return     │                  │  │
│  │  │ Proof Service  │  │  Verification  │                  │  │
│  │  └────────────────┘  └────────────────┘                  │  │
│  │  ┌────────────────┐  ┌────────────────┐                  │  │
│  │  │    Anomaly     │  │   Notification │                  │  │
│  │  │   Detection    │  │    Service     │                  │  │
│  │  └────────────────┘  └────────────────┘                  │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↕ Database Connections
┌─────────────────────────────────────────────────────────────────┐
│                        DATA TIER (Persistence)                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Primary Database (PostgreSQL)                            │  │
│  │  - User Profiles                                          │  │
│  │  - Authentication Data                                    │  │
│  │  - Behavioral Metrics                                     │  │
│  │  - ZKP Metadata                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Time-Series Database (TimescaleDB)                       │  │
│  │  - Real-time Behavioral Data                             │  │
│  │  - Historical Analytics                                   │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Cache Layer (Redis)                                      │  │
│  │  - Session Management                                     │  │
│  │  - Trust Score Cache                                      │  │
│  │  - API Response Cache                                     │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```


### 2.2 Architecture Layers

#### 2.2.1 Presentation Tier (Client Layer)
**Responsibility**: User interface, user interaction, client-side logic

**Key Components**:
- React-based Single Page Application (SPA)
- Redux state management
- Client-side routing
- Real-time behavioral data collection
- Data visualization components
- Form validation and user input handling

**Technologies**: React 18, Redux Toolkit, React Router, D3.js, Recharts, TailwindCSS

#### 2.2.2 Application Tier (Business Logic Layer)
**Responsibility**: Business logic, data processing, API endpoints, authentication

**Key Components**:
- RESTful API Gateway
- Authentication & Authorization Service
- Behavioral Analytics Engine
- Zero-Knowledge Proof Generator/Validator
- Return Eligibility Service
- Anomaly Detection Service
- Notification Service

**Technologies**: Node.js, Express.js, JWT, zk-SNARKs libraries

#### 2.2.3 Data Tier (Persistence Layer)
**Responsibility**: Data storage, retrieval, caching

**Key Components**:
- Primary relational database (PostgreSQL)
- Time-series database (TimescaleDB)
- In-memory cache (Redis)
- File storage for ZKP artifacts

**Technologies**: PostgreSQL 15+, TimescaleDB, Redis 7+

### 2.3 Communication Patterns

**Client ↔ Application Tier**:
- Protocol: HTTPS/REST
- Format: JSON
- Authentication: JWT Bearer Tokens
- Real-time: WebSocket for live updates (optional)

**Application ↔ Data Tier**:
- Protocol: TCP/IP
- ORM: Prisma or TypeORM
- Connection Pooling: pg-pool
- Caching Strategy: Cache-aside pattern

---

## 3. System Components

### 3.1 Presentation Tier Components

#### 3.1.1 Core Application Components

**App Component**
- Root component
- Routing configuration
- Global error boundary
- Theme provider

**Authentication Module**
- Login page
- Session management
- Authentication guard
- Token refresh logic

**Dashboard Module**
- Behavioral monitoring dashboard
- Analytics dashboard
- Navigation header
- Layout components

**Behavioral Monitoring Module**
- Real-time metric cards
- Trust score visualization
- Activity log
- Monitoring controls

**Zero-Knowledge Proof Module**
- Proof generation interface
- Verification status display
- Technical details panel
- Verification logs

**Return Verification Module**
- Return request form
- Eligibility display
- Audit trail viewer
- Decision actions

**Attacker Comparison Module**
- Comparison charts
- Variance indicators
- Risk assessment display
- Educational tooltips

#### 3.1.2 Shared UI Components

**Component Library**:
- Button, Input, Select, Checkbox
- Modal, Tooltip, Dropdown
- Card, Panel, Alert
- Loading indicators
- Error boundaries

**Chart Components**:
- Line chart (time-series)
- Bar chart (comparisons)
- Circular progress (trust score)
- Heatmap (behavioral patterns)


### 3.2 Application Tier Components

#### 3.2.1 API Gateway
**Purpose**: Single entry point for all client requests

**Responsibilities**:
- Request routing
- Load balancing
- Rate limiting
- API versioning
- Request/response transformation
- CORS handling
- SSL termination

**Technology**: Express.js with middleware stack

#### 3.2.2 Authentication Service
**Purpose**: User authentication and authorization

**Responsibilities**:
- User login/logout
- JWT token generation and validation
- Session management
- Password hashing (bcrypt)
- Token refresh
- Role-based access control (RBAC)

**Endpoints**:
- POST /api/v1/auth/login
- POST /api/v1/auth/logout
- POST /api/v1/auth/refresh
- GET /api/v1/auth/verify

#### 3.2.3 Behavioral Analytics Service
**Purpose**: Process and analyze behavioral data

**Responsibilities**:
- Receive behavioral data from client
- Calculate trust scores
- Store behavioral metrics
- Generate analytics reports
- Historical trend analysis
- Real-time metric aggregation

**Endpoints**:
- POST /api/v1/behavioral/metrics
- GET /api/v1/behavioral/trust-score/:userId
- GET /api/v1/behavioral/analytics/:userId
- GET /api/v1/behavioral/history/:userId

#### 3.2.4 Zero-Knowledge Proof Service
**Purpose**: Generate and verify zero-knowledge proofs

**Responsibilities**:
- ZKP generation from behavioral data
- Proof verification
- Cryptographic operations (zk-SNARKs)
- Proof metadata management
- Signature generation and validation

**Endpoints**:
- POST /api/v1/zkp/generate
- POST /api/v1/zkp/verify
- GET /api/v1/zkp/proof/:proofId
- GET /api/v1/zkp/status/:proofId


#### 3.2.5 Return Eligibility Service
**Purpose**: Process return requests and determine eligibility

**Responsibilities**:
- Receive return requests
- Evaluate eligibility based on trust score
- Apply business rules
- Generate audit trail
- Decision logging

**Endpoints**:
- POST /api/v1/returns/request
- GET /api/v1/returns/eligibility/:requestId
- GET /api/v1/returns/audit-trail/:userId
- PUT /api/v1/returns/decision/:requestId

#### 3.2.6 Anomaly Detection Service
**Purpose**: Detect suspicious behavioral patterns

**Responsibilities**:
- Compare user behavior against attacker profiles
- Calculate variance indicators
- Risk assessment
- Alert generation
- Pattern matching

**Endpoints**:
- POST /api/v1/anomaly/analyze
- GET /api/v1/anomaly/comparison/:userId
- GET /api/v1/anomaly/risk-score/:userId
- GET /api/v1/anomaly/alerts/:userId

#### 3.2.7 Notification Service
**Purpose**: Send notifications and alerts

**Responsibilities**:
- Email notifications
- In-app notifications
- Alert management
- Notification templates
- Delivery tracking

**Endpoints**:
- POST /api/v1/notifications/send
- GET /api/v1/notifications/:userId
- PUT /api/v1/notifications/:notificationId/read
- DELETE /api/v1/notifications/:notificationId

### 3.3 Data Tier Components

#### 3.3.1 PostgreSQL Database
**Purpose**: Primary relational data storage

**Responsibilities**:
- User profile management
- Authentication data
- ZKP metadata
- Return requests
- Audit logs
- System configuration

#### 3.3.2 TimescaleDB
**Purpose**: Time-series behavioral data storage

**Responsibilities**:
- Real-time behavioral metrics
- Historical analytics data
- Time-based aggregations
- Efficient time-range queries

#### 3.3.3 Redis Cache
**Purpose**: High-performance caching layer

**Responsibilities**:
- Session storage
- Trust score caching
- API response caching
- Rate limiting counters
- Real-time data buffering


---

## 4. Module Breakdown

### 4.1 Frontend Modules

#### 4.1.1 Authentication Module
```
src/modules/authentication/
├── components/
│   ├── LoginForm.jsx
│   ├── LoginHeader.jsx
│   ├── SecurityBadges.jsx
│   └── LoadingOverlay.jsx
├── hooks/
│   ├── useAuth.js
│   └── useSession.js
├── services/
│   └── authService.js
├── store/
│   ├── authSlice.js
│   └── authSelectors.js
└── utils/
    ├── tokenManager.js
    └── validators.js
```

**Key Functions**:
- User authentication
- Session management
- Token handling
- Form validation

#### 4.1.2 Behavioral Monitoring Module
```
src/modules/behavioral-monitoring/
├── components/
│   ├── MetricCard.jsx
│   ├── TrustScoreCircle.jsx
│   ├── MonitoringControls.jsx
│   └── ActivityIndicator.jsx
├── hooks/
│   ├── useBehavioralTracking.js
│   ├── useMouseTracking.js
│   ├── useKeyboardTracking.js
│   └── useScrollTracking.js
├── services/
│   └── behavioralService.js
├── store/
│   ├── behavioralSlice.js
│   └── behavioralSelectors.js
└── utils/
    ├── metricsCalculator.js
    └── trustScoreAlgorithm.js
```

**Key Functions**:
- Real-time behavioral data collection
- Metric calculation
- Trust score computation
- Activity logging


#### 4.1.3 Zero-Knowledge Proof Module
```
src/modules/zkp/
├── components/
│   ├── VerificationSteps.jsx
│   ├── ProofStatusIndicator.jsx
│   ├── TechnicalDetailsPanel.jsx
│   └── VerificationLogs.jsx
├── hooks/
│   └── useZKPGeneration.js
├── services/
│   └── zkpService.js
├── store/
│   ├── zkpSlice.js
│   └── zkpSelectors.js
└── utils/
    ├── cryptoUtils.js
    └── proofGenerator.js
```

**Key Functions**:
- ZKP generation workflow
- Proof verification
- Cryptographic operations
- Status tracking

#### 4.1.4 Analytics Module
```
src/modules/analytics/
├── components/
│   ├── HistoricalTrendChart.jsx
│   ├── MouseActivityChart.jsx
│   ├── TypingPatternsChart.jsx
│   ├── ScrollBehaviorChart.jsx
│   └── DataRefreshControl.jsx
├── hooks/
│   └── useAnalytics.js
├── services/
│   └── analyticsService.js
├── store/
│   ├── analyticsSlice.js
│   └── analyticsSelectors.js
└── utils/
    └── chartDataTransformer.js
```

**Key Functions**:
- Historical data visualization
- Trend analysis
- Data aggregation
- Chart rendering

#### 4.1.5 Return Verification Module
```
src/modules/return-verification/
├── components/
│   ├── ReturnRequestForm.jsx
│   ├── TrustScoreDisplay.jsx
│   ├── DecisionActions.jsx
│   └── AuditTrail.jsx
├── hooks/
│   └── useReturnVerification.js
├── services/
│   └── returnService.js
├── store/
│   ├── returnSlice.js
│   └── returnSelectors.js
└── utils/
    └── eligibilityCalculator.js
```

**Key Functions**:
- Return request submission
- Eligibility determination
- Audit trail management
- Decision tracking


### 4.2 Backend Modules

#### 4.2.1 Authentication Service Module
```
services/authentication/
├── controllers/
│   └── authController.js
├── middleware/
│   ├── authMiddleware.js
│   ├── rateLimiter.js
│   └── validator.js
├── models/
│   ├── User.js
│   └── Session.js
├── routes/
│   └── authRoutes.js
├── services/
│   ├── tokenService.js
│   ├── passwordService.js
│   └── sessionService.js
└── utils/
    ├── jwtHelper.js
    └── cryptoHelper.js
```

#### 4.2.2 Behavioral Analytics Service Module
```
services/behavioral-analytics/
├── controllers/
│   └── behavioralController.js
├── middleware/
│   └── dataValidator.js
├── models/
│   ├── BehavioralMetric.js
│   └── TrustScore.js
├── routes/
│   └── behavioralRoutes.js
├── services/
│   ├── metricsProcessor.js
│   ├── trustScoreCalculator.js
│   └── analyticsAggregator.js
└── utils/
    ├── statisticsHelper.js
    └── normalizationHelper.js
```

#### 4.2.3 Zero-Knowledge Proof Service Module
```
services/zkp/
├── controllers/
│   └── zkpController.js
├── middleware/
│   └── proofValidator.js
├── models/
│   ├── Proof.js
│   └── ProofMetadata.js
├── routes/
│   └── zkpRoutes.js
├── services/
│   ├── proofGenerator.js
│   ├── proofVerifier.js
│   └── cryptoService.js
└── utils/
    ├── zkSnarkHelper.js
    └── hashingHelper.js
```

#### 4.2.4 Return Eligibility Service Module
```
services/return-eligibility/
├── controllers/
│   └── returnController.js
├── middleware/
│   └── requestValidator.js
├── models/
│   ├── ReturnRequest.js
│   └── AuditLog.js
├── routes/
│   └── returnRoutes.js
├── services/
│   ├── eligibilityEvaluator.js
│   ├── decisionEngine.js
│   └── auditService.js
└── utils/
    └── businessRulesEngine.js
```


---

## 5. Database Schema Design

### 5.1 PostgreSQL Schema

#### 5.1.1 Users Table
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    role VARCHAR(50) DEFAULT 'end_user',
    status VARCHAR(50) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    email_verified BOOLEAN DEFAULT FALSE,
    
    CONSTRAINT chk_role CHECK (role IN ('end_user', 'admin', 'security_analyst')),
    CONSTRAINT chk_status CHECK (status IN ('active', 'inactive', 'suspended'))
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_status ON users(status);
```

#### 5.1.2 Sessions Table
```sql
CREATE TABLE sessions (
    session_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    token_hash VARCHAR(255) NOT NULL,
    refresh_token_hash VARCHAR(255),
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    last_activity TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    
    CONSTRAINT fk_session_user FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_token_hash ON sessions(token_hash);
CREATE INDEX idx_sessions_expires_at ON sessions(expires_at);
```

#### 5.1.3 Trust Scores Table
```sql
CREATE TABLE trust_scores (
    score_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    score DECIMAL(5,2) NOT NULL CHECK (score >= 0 AND score <= 100),
    mouse_score DECIMAL(5,2),
    typing_score DECIMAL(5,2),
    scroll_score DECIMAL(5,2),
    calculation_method VARCHAR(100),
    calculated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    valid_until TIMESTAMP,
    
    CONSTRAINT fk_trust_score_user FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE INDEX idx_trust_scores_user_id ON trust_scores(user_id);
CREATE INDEX idx_trust_scores_calculated_at ON trust_scores(calculated_at);
```


#### 5.1.4 ZKP Proofs Table
```sql
CREATE TABLE zkp_proofs (
    proof_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    proof_data JSONB NOT NULL,
    proof_hash VARCHAR(255) NOT NULL,
    algorithm VARCHAR(100) DEFAULT 'zk-SNARKs-Groth16',
    key_size INTEGER DEFAULT 256,
    hash_function VARCHAR(50) DEFAULT 'SHA-256',
    signature_hash VARCHAR(255),
    proof_size_bytes INTEGER,
    generation_time_ms INTEGER,
    verification_status VARCHAR(50) DEFAULT 'pending',
    verified_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    metadata JSONB,
    
    CONSTRAINT fk_zkp_proof_user FOREIGN KEY (user_id) REFERENCES users(user_id),
    CONSTRAINT chk_verification_status CHECK (verification_status IN 
        ('pending', 'verified', 'failed', 'expired'))
);

CREATE INDEX idx_zkp_proofs_user_id ON zkp_proofs(user_id);
CREATE INDEX idx_zkp_proofs_proof_hash ON zkp_proofs(proof_hash);
CREATE INDEX idx_zkp_proofs_verification_status ON zkp_proofs(verification_status);
CREATE INDEX idx_zkp_proofs_created_at ON zkp_proofs(created_at);
```

#### 5.1.5 Return Requests Table
```sql
CREATE TABLE return_requests (
    request_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    order_id VARCHAR(100) NOT NULL,
    item_name VARCHAR(255),
    item_sku VARCHAR(100),
    reason TEXT,
    trust_score_at_request DECIMAL(5,2),
    eligibility_status VARCHAR(50) DEFAULT 'pending',
    decision VARCHAR(50),
    decision_rationale TEXT,
    decided_by UUID REFERENCES users(user_id),
    decided_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT fk_return_request_user FOREIGN KEY (user_id) REFERENCES users(user_id),
    CONSTRAINT chk_eligibility_status CHECK (eligibility_status IN 
        ('pending', 'approved', 'denied', 'manual_review')),
    CONSTRAINT chk_decision CHECK (decision IN 
        ('approved', 'denied', 'pending_review'))
);

CREATE INDEX idx_return_requests_user_id ON return_requests(user_id);
CREATE INDEX idx_return_requests_order_id ON return_requests(order_id);
CREATE INDEX idx_return_requests_status ON return_requests(eligibility_status);
CREATE INDEX idx_return_requests_created_at ON return_requests(created_at);
```


#### 5.1.6 Audit Logs Table
```sql
CREATE TABLE audit_logs (
    log_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id) ON DELETE SET NULL,
    action VARCHAR(100) NOT NULL,
    entity_type VARCHAR(100),
    entity_id UUID,
    old_values JSONB,
    new_values JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    severity VARCHAR(50) DEFAULT 'info',
    
    CONSTRAINT chk_severity CHECK (severity IN 
        ('info', 'warning', 'error', 'critical'))
);

CREATE INDEX idx_audit_logs_user_id ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_action ON audit_logs(action);
CREATE INDEX idx_audit_logs_entity_type ON audit_logs(entity_type);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at);
CREATE INDEX idx_audit_logs_severity ON audit_logs(severity);
```

#### 5.1.7 Attacker Profiles Table
```sql
CREATE TABLE attacker_profiles (
    profile_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    profile_name VARCHAR(255) NOT NULL,
    description TEXT,
    mouse_speed_avg DECIMAL(10,2),
    mouse_speed_variance DECIMAL(10,2),
    typing_speed_avg DECIMAL(10,2),
    typing_speed_variance DECIMAL(10,2),
    scroll_speed_avg DECIMAL(10,2),
    scroll_speed_variance DECIMAL(10,2),
    behavioral_patterns JSONB,
    threat_level VARCHAR(50) DEFAULT 'medium',
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT chk_threat_level CHECK (threat_level IN 
        ('low', 'medium', 'high', 'critical'))
);

CREATE INDEX idx_attacker_profiles_threat_level ON attacker_profiles(threat_level);
CREATE INDEX idx_attacker_profiles_is_active ON attacker_profiles(is_active);
```

#### 5.1.8 Anomaly Detections Table
```sql
CREATE TABLE anomaly_detections (
    detection_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    attacker_profile_id UUID REFERENCES attacker_profiles(profile_id),
    variance_score DECIMAL(5,2),
    risk_score DECIMAL(5,2),
    anomaly_type VARCHAR(100),
    details JSONB,
    detected_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(50) DEFAULT 'new',
    reviewed_by UUID REFERENCES users(user_id),
    reviewed_at TIMESTAMP,
    
    CONSTRAINT fk_anomaly_user FOREIGN KEY (user_id) REFERENCES users(user_id),
    CONSTRAINT chk_status CHECK (status IN 
        ('new', 'investigating', 'resolved', 'false_positive'))
);

CREATE INDEX idx_anomaly_detections_user_id ON anomaly_detections(user_id);
CREATE INDEX idx_anomaly_detections_risk_score ON anomaly_detections(risk_score);
CREATE INDEX idx_anomaly_detections_status ON anomaly_detections(status);
CREATE INDEX idx_anomaly_detections_detected_at ON anomaly_detections(detected_at);
```


### 5.2 TimescaleDB Schema (Time-Series Data)

#### 5.2.1 Behavioral Metrics Table
```sql
CREATE TABLE behavioral_metrics (
    metric_id UUID DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    session_id UUID,
    metric_type VARCHAR(50) NOT NULL,
    metric_value DECIMAL(10,2) NOT NULL,
    unit VARCHAR(20),
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB,
    
    CONSTRAINT chk_metric_type CHECK (metric_type IN 
        ('mouse_speed', 'typing_speed', 'scroll_speed', 
         'mouse_distance', 'key_press_count', 'scroll_distance'))
);

-- Convert to hypertable for time-series optimization
SELECT create_hypertable('behavioral_metrics', 'timestamp');

-- Create indexes
CREATE INDEX idx_behavioral_metrics_user_id ON behavioral_metrics(user_id, timestamp DESC);
CREATE INDEX idx_behavioral_metrics_session_id ON behavioral_metrics(session_id, timestamp DESC);
CREATE INDEX idx_behavioral_metrics_type ON behavioral_metrics(metric_type, timestamp DESC);

-- Create continuous aggregates for analytics
CREATE MATERIALIZED VIEW behavioral_metrics_hourly
WITH (timescaledb.continuous) AS
SELECT 
    user_id,
    metric_type,
    time_bucket('1 hour', timestamp) AS bucket,
    AVG(metric_value) AS avg_value,
    MAX(metric_value) AS max_value,
    MIN(metric_value) AS min_value,
    STDDEV(metric_value) AS stddev_value,
    COUNT(*) AS sample_count
FROM behavioral_metrics
GROUP BY user_id, metric_type, bucket;

CREATE MATERIALIZED VIEW behavioral_metrics_daily
WITH (timescaledb.continuous) AS
SELECT 
    user_id,
    metric_type,
    time_bucket('1 day', timestamp) AS bucket,
    AVG(metric_value) AS avg_value,
    MAX(metric_value) AS max_value,
    MIN(metric_value) AS min_value,
    STDDEV(metric_value) AS stddev_value,
    COUNT(*) AS sample_count
FROM behavioral_metrics
GROUP BY user_id, metric_type, bucket;
```

#### 5.2.2 Activity Events Table
```sql
CREATE TABLE activity_events (
    event_id UUID DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    session_id UUID,
    event_type VARCHAR(50) NOT NULL,
    event_description TEXT,
    event_value VARCHAR(100),
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    metadata JSONB,
    
    CONSTRAINT chk_event_type CHECK (event_type IN 
        ('mouse', 'keyboard', 'scroll', 'click', 'focus', 'blur'))
);

-- Convert to hypertable
SELECT create_hypertable('activity_events', 'timestamp');

-- Create indexes
CREATE INDEX idx_activity_events_user_id ON activity_events(user_id, timestamp DESC);
CREATE INDEX idx_activity_events_session_id ON activity_events(session_id, timestamp DESC);
CREATE INDEX idx_activity_events_type ON activity_events(event_type, timestamp DESC);
```


### 5.3 Redis Cache Schema

#### 5.3.1 Session Cache
```
Key Pattern: session:{session_id}
Value Type: Hash
TTL: 24 hours
Fields:
  - user_id
  - token_hash
  - created_at
  - last_activity
  - ip_address
  - user_agent
```

#### 5.3.2 Trust Score Cache
```
Key Pattern: trust_score:{user_id}
Value Type: Hash
TTL: 5 minutes
Fields:
  - score
  - mouse_score
  - typing_score
  - scroll_score
  - calculated_at
```

#### 5.3.3 Rate Limiting
```
Key Pattern: rate_limit:{user_id}:{endpoint}
Value Type: String (counter)
TTL: 1 minute
```

#### 5.3.4 API Response Cache
```
Key Pattern: api_cache:{endpoint}:{params_hash}
Value Type: String (JSON)
TTL: Varies by endpoint (30s - 5m)
```

### 5.4 Entity Relationship Diagram

```
┌─────────────┐         ┌──────────────┐         ┌─────────────────┐
│    Users    │────────<│   Sessions   │         │  Trust Scores   │
│             │         │              │         │                 │
│ - user_id   │         │ - session_id │         │ - score_id      │
│ - email     │         │ - user_id    │         │ - user_id       │
│ - username  │         │ - token_hash │         │ - score         │
│ - password  │         │ - expires_at │         │ - calculated_at │
└─────────────┘         └──────────────┘         └─────────────────┘
       │                                                   │
       │                                                   │
       │                ┌──────────────┐                  │
       └───────────────<│  ZKP Proofs  │                  │
       │                │              │                  │
       │                │ - proof_id   │                  │
       │                │ - user_id    │                  │
       │                │ - proof_data │                  │
       │                │ - verified   │                  │
       │                └──────────────┘                  │
       │                                                   │
       │                ┌──────────────────┐              │
       └───────────────<│ Return Requests  │              │
       │                │                  │              │
       │                │ - request_id     │              │
       │                │ - user_id        │              │
       │                │ - order_id       │              │
       │                │ - trust_score    │──────────────┘
       │                │ - status         │
       │                └──────────────────┘
       │
       │                ┌────────────────────┐
       └───────────────<│ Anomaly Detections │
       │                │                    │
       │                │ - detection_id     │
       │                │ - user_id          │
       │                │ - risk_score       │
       │                │ - detected_at      │
       │                └────────────────────┘
       │
       │                ┌──────────────┐
       └───────────────<│  Audit Logs  │
                        │              │
                        │ - log_id     │
                        │ - user_id    │
                        │ - action     │
                        │ - created_at │
                        └──────────────┘
```


---

## 6. API Design

### 6.1 API Architecture

**Base URL**: `https://api.zk-shield.com/api/v1`

**Authentication**: JWT Bearer Token in Authorization header

**Request/Response Format**: JSON

**API Versioning**: URL-based versioning (/api/v1, /api/v2)

### 6.2 Authentication Endpoints

#### 6.2.1 User Login
```
POST /api/v1/auth/login

Request Body:
{
  "email": "user@example.com",
  "password": "securePassword123"
}

Response (200 OK):
{
  "success": true,
  "data": {
    "user": {
      "userId": "uuid",
      "email": "user@example.com",
      "username": "johndoe",
      "role": "end_user"
    },
    "tokens": {
      "accessToken": "jwt_token",
      "refreshToken": "refresh_token",
      "expiresIn": 3600
    }
  }
}

Error Response (401 Unauthorized):
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Invalid email or password"
  }
}
```

#### 6.2.2 Token Refresh
```
POST /api/v1/auth/refresh

Request Body:
{
  "refreshToken": "refresh_token"
}

Response (200 OK):
{
  "success": true,
  "data": {
    "accessToken": "new_jwt_token",
    "expiresIn": 3600
  }
}
```

#### 6.2.3 Logout
```
POST /api/v1/auth/logout

Headers:
Authorization: Bearer {access_token}

Response (200 OK):
{
  "success": true,
  "message": "Logged out successfully"
}
```

#### 6.2.4 Verify Token
```
GET /api/v1/auth/verify

Headers:
Authorization: Bearer {access_token}

Response (200 OK):
{
  "success": true,
  "data": {
    "valid": true,
    "userId": "uuid",
    "expiresAt": "2026-02-14T12:00:00Z"
  }
}
```


### 6.3 Behavioral Analytics Endpoints

#### 6.3.1 Submit Behavioral Metrics
```
POST /api/v1/behavioral/metrics

Headers:
Authorization: Bearer {access_token}

Request Body:
{
  "sessionId": "uuid",
  "metrics": [
    {
      "type": "mouse_speed",
      "value": 45.5,
      "unit": "px/s",
      "timestamp": "2026-02-14T10:30:00Z"
    },
    {
      "type": "typing_speed",
      "value": 65,
      "unit": "wpm",
      "timestamp": "2026-02-14T10:30:05Z"
    }
  ]
}

Response (201 Created):
{
  "success": true,
  "data": {
    "metricsRecorded": 2,
    "sessionId": "uuid"
  }
}
```

#### 6.3.2 Get Trust Score
```
GET /api/v1/behavioral/trust-score/{userId}

Headers:
Authorization: Bearer {access_token}

Query Parameters:
- refresh: boolean (force recalculation)

Response (200 OK):
{
  "success": true,
  "data": {
    "userId": "uuid",
    "trustScore": 87.5,
    "breakdown": {
      "mouseScore": 85.0,
      "typingScore": 90.0,
      "scrollScore": 88.0
    },
    "calculatedAt": "2026-02-14T10:30:00Z",
    "validUntil": "2026-02-14T10:35:00Z"
  }
}
```

#### 6.3.3 Get Analytics Data
```
GET /api/v1/behavioral/analytics/{userId}

Headers:
Authorization: Bearer {access_token}

Query Parameters:
- timeRange: string (24h, 7d, 30d)
- metricType: string (mouse_speed, typing_speed, scroll_speed)

Response (200 OK):
{
  "success": true,
  "data": {
    "userId": "uuid",
    "timeRange": "24h",
    "metrics": [
      {
        "timestamp": "2026-02-14T09:00:00Z",
        "mouseSpeed": 45.5,
        "typingSpeed": 65.0,
        "scrollSpeed": 30.2
      }
    ],
    "aggregates": {
      "avgMouseSpeed": 48.3,
      "avgTypingSpeed": 67.5,
      "avgScrollSpeed": 32.1
    }
  }
}
```

#### 6.3.4 Get Historical Trends
```
GET /api/v1/behavioral/history/{userId}

Headers:
Authorization: Bearer {access_token}

Query Parameters:
- startDate: ISO 8601 date
- endDate: ISO 8601 date
- granularity: string (hourly, daily, weekly)

Response (200 OK):
{
  "success": true,
  "data": {
    "userId": "uuid",
    "period": {
      "start": "2026-02-07T00:00:00Z",
      "end": "2026-02-14T00:00:00Z"
    },
    "trends": [
      {
        "date": "2026-02-07",
        "avgTrustScore": 85.5,
        "sessionCount": 12,
        "totalInteractions": 4567
      }
    ]
  }
}
```


### 6.4 Zero-Knowledge Proof Endpoints

#### 6.4.1 Generate Proof
```
POST /api/v1/zkp/generate

Headers:
Authorization: Bearer {access_token}

Request Body:
{
  "userId": "uuid",
  "behavioralData": {
    "mouseMetrics": [...],
    "typingMetrics": [...],
    "scrollMetrics": [...]
  },
  "algorithm": "zk-SNARKs-Groth16"
}

Response (202 Accepted):
{
  "success": true,
  "data": {
    "proofId": "uuid",
    "status": "generating",
    "estimatedCompletionTime": 12000
  }
}
```

#### 6.4.2 Verify Proof
```
POST /api/v1/zkp/verify

Headers:
Authorization: Bearer {access_token}

Request Body:
{
  "proofId": "uuid",
  "proofData": {...}
}

Response (200 OK):
{
  "success": true,
  "data": {
    "proofId": "uuid",
    "verified": true,
    "trustScore": 87.3,
    "verificationSteps": [
      {
        "step": "Proof structure validation",
        "status": "passed",
        "timestamp": "2026-02-14T10:30:19.123Z"
      }
    ]
  }
}
```

#### 6.4.3 Get Proof Status
```
GET /api/v1/zkp/proof/{proofId}

Headers:
Authorization: Bearer {access_token}

Response (200 OK):
{
  "success": true,
  "data": {
    "proofId": "uuid",
    "userId": "uuid",
    "status": "verified",
    "algorithm": "zk-SNARKs-Groth16",
    "proofSize": 2457,
    "generationTime": 11234,
    "signatureHash": "a1b2c3d4...",
    "createdAt": "2026-02-14T10:30:00Z",
    "verifiedAt": "2026-02-14T10:30:12Z"
  }
}
```

### 6.5 Return Eligibility Endpoints

#### 6.5.1 Submit Return Request
```
POST /api/v1/returns/request

Headers:
Authorization: Bearer {access_token}

Request Body:
{
  "orderId": "ORD-12345",
  "itemName": "Product Name",
  "itemSku": "SKU-123",
  "reason": "Product defect"
}

Response (201 Created):
{
  "success": true,
  "data": {
    "requestId": "uuid",
    "orderId": "ORD-12345",
    "status": "pending",
    "trustScoreAtRequest": 87.5,
    "estimatedDecisionTime": "2026-02-14T11:00:00Z"
  }
}
```

#### 6.5.2 Get Eligibility Status
```
GET /api/v1/returns/eligibility/{requestId}

Headers:
Authorization: Bearer {access_token}

Response (200 OK):
{
  "success": true,
  "data": {
    "requestId": "uuid",
    "status": "approved",
    "decision": "approved",
    "rationale": "Trust score above threshold",
    "trustScore": 87.5,
    "decidedAt": "2026-02-14T10:45:00Z"
  }
}
```

#### 6.5.3 Get Audit Trail
```
GET /api/v1/returns/audit-trail/{userId}

Headers:
Authorization: Bearer {access_token}

Query Parameters:
- limit: integer (default: 50)
- offset: integer (default: 0)

Response (200 OK):
{
  "success": true,
  "data": {
    "userId": "uuid",
    "total": 15,
    "auditLogs": [
      {
        "requestId": "uuid",
        "orderId": "ORD-12345",
        "action": "return_requested",
        "timestamp": "2026-02-14T10:30:00Z",
        "trustScore": 87.5,
        "decision": "approved"
      }
    ]
  }
}
```


### 6.6 Anomaly Detection Endpoints

#### 6.6.1 Analyze Behavioral Patterns
```
POST /api/v1/anomaly/analyze

Headers:
Authorization: Bearer {access_token}

Request Body:
{
  "userId": "uuid",
  "sessionId": "uuid",
  "behavioralData": {...}
}

Response (200 OK):
{
  "success": true,
  "data": {
    "userId": "uuid",
    "riskScore": 15.5,
    "varianceScore": 12.3,
    "anomaliesDetected": 0,
    "comparisonProfiles": ["profile-1", "profile-2"]
  }
}
```

#### 6.6.2 Get Comparison Data
```
GET /api/v1/anomaly/comparison/{userId}

Headers:
Authorization: Bearer {access_token}

Response (200 OK):
{
  "success": true,
  "data": {
    "userId": "uuid",
    "userMetrics": {
      "mouseSpeed": 45.5,
      "typingSpeed": 65.0,
      "scrollSpeed": 30.2
    },
    "attackerProfiles": [
      {
        "profileId": "uuid",
        "profileName": "Bot Pattern A",
        "metrics": {
          "mouseSpeed": 120.5,
          "typingSpeed": 200.0,
          "scrollSpeed": 80.0
        },
        "variance": 85.5
      }
    ]
  }
}
```

#### 6.6.3 Get Risk Score
```
GET /api/v1/anomaly/risk-score/{userId}

Headers:
Authorization: Bearer {access_token}

Response (200 OK):
{
  "success": true,
  "data": {
    "userId": "uuid",
    "riskScore": 15.5,
    "riskLevel": "low",
    "factors": [
      {
        "factor": "mouse_speed_variance",
        "impact": 5.2
      }
    ],
    "calculatedAt": "2026-02-14T10:30:00Z"
  }
}
```

### 6.7 API Response Standards

#### 6.7.1 Success Response Format
```json
{
  "success": true,
  "data": {
    // Response data
  },
  "metadata": {
    "timestamp": "2026-02-14T10:30:00Z",
    "requestId": "uuid",
    "version": "v1"
  }
}
```

#### 6.7.2 Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      // Additional error details
    }
  },
  "metadata": {
    "timestamp": "2026-02-14T10:30:00Z",
    "requestId": "uuid",
    "version": "v1"
  }
}
```

#### 6.7.3 HTTP Status Codes
- 200 OK: Successful GET, PUT, PATCH
- 201 Created: Successful POST
- 204 No Content: Successful DELETE
- 400 Bad Request: Invalid request data
- 401 Unauthorized: Missing or invalid authentication
- 403 Forbidden: Insufficient permissions
- 404 Not Found: Resource not found
- 409 Conflict: Resource conflict
- 422 Unprocessable Entity: Validation error
- 429 Too Many Requests: Rate limit exceeded
- 500 Internal Server Error: Server error
- 503 Service Unavailable: Service temporarily unavailable


---

## 7. Data Flow

### 7.1 User Authentication Flow

```
┌──────────┐                ┌──────────┐                ┌──────────┐
│  Client  │                │   API    │                │ Database │
│  (React) │                │ Gateway  │                │(Postgres)│
└────┬─────┘                └────┬─────┘                └────┬─────┘
     │                           │                           │
     │ 1. POST /auth/login       │                           │
     │ {email, password}         │                           │
     ├──────────────────────────>│                           │
     │                           │                           │
     │                           │ 2. Validate credentials   │
     │                           ├──────────────────────────>│
     │                           │                           │
     │                           │ 3. User data              │
     │                           │<──────────────────────────┤
     │                           │                           │
     │                           │ 4. Generate JWT           │
     │                           │    Create session         │
     │                           ├──────────────────────────>│
     │                           │                           │
     │                           │ 5. Session created        │
     │                           │<──────────────────────────┤
     │                           │                           │
     │ 6. JWT tokens             │                           │
     │<──────────────────────────┤                           │
     │                           │                           │
     │ 7. Store in localStorage  │                           │
     │    & Redux store          │                           │
     │                           │                           │
```

### 7.2 Behavioral Monitoring Flow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Client  │     │   API    │     │Behavioral│     │TimescaleDB│
│  (React) │     │ Gateway  │     │ Service  │     │          │
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                 │                 │
     │ 1. User interactions             │                 │
     │    (mouse, keyboard, scroll)     │                 │
     │                │                 │                 │
     │ 2. Collect metrics               │                 │
     │    Calculate locally             │                 │
     │                │                 │                 │
     │ 3. Batch metrics                 │                 │
     │    POST /behavioral/metrics      │                 │
     ├───────────────>│                 │                 │
     │                │                 │                 │
     │                │ 4. Forward data │                 │
     │                ├────────────────>│                 │
     │                │                 │                 │
     │                │                 │ 5. Store metrics│
     │                │                 ├────────────────>│
     │                │                 │                 │
     │                │                 │ 6. Calculate    │
     │                │                 │    trust score  │
     │                │                 │                 │
     │                │ 7. Trust score  │                 │
     │                │<────────────────┤                 │
     │                │                 │                 │
     │ 8. Trust score │                 │                 │
     │<───────────────┤                 │                 │
     │                │                 │                 │
     │ 9. Update UI   │                 │                 │
     │                │                 │                 │
```


### 7.3 Zero-Knowledge Proof Generation Flow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Client  │     │   API    │     │   ZKP    │     │ Database │
│  (React) │     │ Gateway  │     │ Service  │     │(Postgres)│
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                 │                 │
     │ 1. Request ZKP generation        │                 │
     │    POST /zkp/generate            │                 │
     ├───────────────>│                 │                 │
     │                │                 │                 │
     │                │ 2. Forward req  │                 │
     │                ├────────────────>│                 │
     │                │                 │                 │
     │                │                 │ 3. Fetch user   │
     │                │                 │    behavioral   │
     │                │                 │    data         │
     │                │                 ├────────────────>│
     │                │                 │                 │
     │                │                 │ 4. Behavioral   │
     │                │                 │    data         │
     │                │                 │<────────────────┤
     │                │                 │                 │
     │                │                 │ 5. Generate ZKP │
     │                │                 │    (zk-SNARKs)  │
     │                │                 │    - Collect    │
     │                │                 │    - Process    │
     │                │                 │    - Generate   │
     │                │                 │    - Verify     │
     │                │                 │                 │
     │                │                 │ 6. Store proof  │
     │                │                 ├────────────────>│
     │                │                 │                 │
     │                │ 7. Proof ID     │                 │
     │                │<────────────────┤                 │
     │                │                 │                 │
     │ 8. Proof ID    │                 │                 │
     │<───────────────┤                 │                 │
     │                │                 │                 │
     │ 9. Poll status │                 │                 │
     │    GET /zkp/proof/{id}           │                 │
     ├───────────────>│                 │                 │
     │                │                 │                 │
     │                │ 10. Get status  │                 │
     │                ├────────────────>│                 │
     │                │                 │                 │
     │                │                 │ 11. Query proof │
     │                │                 ├────────────────>│
     │                │                 │                 │
     │                │                 │ 12. Proof data  │
     │                │                 │<────────────────┤
     │                │                 │                 │
     │                │ 13. Proof data  │                 │
     │                │<────────────────┤                 │
     │                │                 │                 │
     │ 14. Proof data │                 │                 │
     │<───────────────┤                 │                 │
     │                │                 │                 │
     │ 15. Display    │                 │                 │
     │     results    │                 │                 │
     │                │                 │                 │
```


### 7.4 Return Eligibility Verification Flow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Client  │     │   API    │     │  Return  │     │ Database │
│  (React) │     │ Gateway  │     │ Service  │     │(Postgres)│
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                 │                 │
     │ 1. Submit return request         │                 │
     │    POST /returns/request         │                 │
     ├───────────────>│                 │                 │
     │                │                 │                 │
     │                │ 2. Forward req  │                 │
     │                ├────────────────>│                 │
     │                │                 │                 │
     │                │                 │ 3. Get current  │
     │                │                 │    trust score  │
     │                │                 ├────────────────>│
     │                │                 │                 │
     │                │                 │ 4. Trust score  │
     │                │                 │<────────────────┤
     │                │                 │                 │
     │                │                 │ 5. Apply        │
     │                │                 │    business     │
     │                │                 │    rules        │
     │                │                 │                 │
     │                │                 │ 6. Make decision│
     │                │                 │    (approve/    │
     │                │                 │     deny/       │
     │                │                 │     review)     │
     │                │                 │                 │
     │                │                 │ 7. Store request│
     │                │                 │    & decision   │
     │                │                 ├────────────────>│
     │                │                 │                 │
     │                │                 │ 8. Log audit    │
     │                │                 │    trail        │
     │                │                 ├────────────────>│
     │                │                 │                 │
     │                │ 9. Decision     │                 │
     │                │<────────────────┤                 │
     │                │                 │                 │
     │ 10. Decision   │                 │                 │
     │<───────────────┤                 │                 │
     │                │                 │                 │
     │ 11. Display    │                 │                 │
     │     result     │                 │                 │
     │                │                 │                 │
```

### 7.5 Anomaly Detection Flow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Client  │     │   API    │     │ Anomaly  │     │ Database │
│  (React) │     │ Gateway  │     │ Service  │     │(Postgres)│
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                 │                 │
     │ 1. Request comparison            │                 │
     │    GET /anomaly/comparison       │                 │
     ├───────────────>│                 │                 │
     │                │                 │                 │
     │                │ 2. Forward req  │                 │
     │                ├────────────────>│                 │
     │                │                 │                 │
     │                │                 │ 3. Get user     │
     │                │                 │    metrics      │
     │                │                 ├────────────────>│
     │                │                 │                 │
     │                │                 │ 4. User metrics │
     │                │                 │<────────────────┤
     │                │                 │                 │
     │                │                 │ 5. Get attacker │
     │                │                 │    profiles     │
     │                │                 ├────────────────>│
     │                │                 │                 │
     │                │                 │ 6. Profiles     │
     │                │                 │<────────────────┤
     │                │                 │                 │
     │                │                 │ 7. Calculate    │
     │                │                 │    variance     │
     │                │                 │    & risk score │
     │                │                 │                 │
     │                │                 │ 8. Store if     │
     │                │                 │    anomaly      │
     │                │                 │    detected     │
     │                │                 ├────────────────>│
     │                │                 │                 │
     │                │ 9. Comparison   │                 │
     │                │    data         │                 │
     │                │<────────────────┤                 │
     │                │                 │                 │
     │ 10. Comparison │                 │                 │
     │     data       │                 │                 │
     │<───────────────┤                 │                 │
     │                │                 │                 │
     │ 11. Display    │                 │                 │
     │     charts     │                 │                 │
     │                │                 │                 │
```


---

## 8. Deployment Architecture

### 8.1 Cloud Infrastructure (AWS)

```
┌─────────────────────────────────────────────────────────────────┐
│                         AWS Cloud Infrastructure                 │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                    Route 53 (DNS)                           │ │
│  │              zk-shield.com / api.zk-shield.com              │ │
│  └──────────────────────────┬─────────────────────────────────┘ │
│                             │                                    │
│  ┌──────────────────────────┴─────────────────────────────────┐ │
│  │              CloudFront (CDN) + WAF                         │ │
│  │          - Static asset caching                             │ │
│  │          - DDoS protection                                  │ │
│  │          - SSL/TLS termination                              │ │
│  └──────────────┬───────────────────────┬────────────────────┘ │
│                 │                       │                       │
│  ┌──────────────┴──────────┐  ┌────────┴──────────────────┐   │
│  │   S3 Bucket (Frontend)  │  │  Application Load Balancer │   │
│  │   - React SPA           │  │  - Health checks           │   │
│  │   - Static assets       │  │  - SSL termination         │   │
│  └─────────────────────────┘  │  - Auto-scaling trigger    │   │
│                                └────────┬───────────────────┘   │
│                                         │                       │
│  ┌──────────────────────────────────────┴────────────────────┐ │
│  │              ECS Cluster (Fargate)                         │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │ │
│  │  │ Auth Service │  │  Behavioral  │  │  ZKP Service │    │ │
│  │  │  Container   │  │   Analytics  │  │  Container   │    │ │
│  │  │              │  │   Container  │  │              │    │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘    │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │ │
│  │  │    Return    │  │   Anomaly    │  │ Notification │    │ │
│  │  │ Verification │  │  Detection   │  │   Service    │    │ │
│  │  │  Container   │  │  Container   │  │  Container   │    │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘    │ │
│  └────────────────────────────┬───────────────────────────────┘ │
│                                │                                 │
│  ┌────────────────────────────┴───────────────────────────────┐ │
│  │                    Data Layer                               │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │ │
│  │  │     RDS      │  │  TimescaleDB │  │  ElastiCache │     │ │
│  │  │  PostgreSQL  │  │   (Time-     │  │    (Redis)   │     │ │
│  │  │  Multi-AZ    │  │   Series)    │  │   Cluster    │     │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘     │ │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Supporting Services                          │  │
│  │  - CloudWatch (Monitoring & Logging)                      │  │
│  │  - Secrets Manager (Credentials)                          │  │
│  │  - KMS (Encryption Keys)                                  │  │
│  │  - SNS (Notifications)                                    │  │
│  │  - SQS (Message Queue)                                    │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```


### 8.2 Container Architecture

#### 8.2.1 Docker Container Structure

**Authentication Service Container**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3001
CMD ["node", "services/authentication/index.js"]
```

**Behavioral Analytics Service Container**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3002
CMD ["node", "services/behavioral-analytics/index.js"]
```

**Zero-Knowledge Proof Service Container**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
# Install ZKP libraries
RUN npm install snarkjs circomlib
COPY . .
EXPOSE 3003
CMD ["node", "services/zkp/index.js"]
```

### 8.3 Environment Configuration

#### 8.3.1 Development Environment
```
Frontend: http://localhost:5173 (Vite dev server)
API Gateway: http://localhost:3000
Auth Service: http://localhost:3001
Behavioral Service: http://localhost:3002
ZKP Service: http://localhost:3003
PostgreSQL: localhost:5432
Redis: localhost:6379
```

#### 8.3.2 Staging Environment
```
Frontend: https://staging.zk-shield.com
API Gateway: https://api-staging.zk-shield.com
Services: Internal ECS cluster
Database: RDS PostgreSQL (staging instance)
Cache: ElastiCache Redis (staging cluster)
```

#### 8.3.3 Production Environment
```
Frontend: https://zk-shield.com
API Gateway: https://api.zk-shield.com
Services: ECS Fargate cluster (multi-AZ)
Database: RDS PostgreSQL (Multi-AZ, read replicas)
Cache: ElastiCache Redis (cluster mode)
CDN: CloudFront
```

### 8.4 Scaling Strategy

#### 8.4.1 Horizontal Scaling
- **Frontend**: CloudFront CDN for global distribution
- **API Gateway**: Application Load Balancer with auto-scaling
- **Microservices**: ECS auto-scaling based on CPU/memory
- **Database**: Read replicas for read-heavy operations
- **Cache**: Redis cluster with sharding

#### 8.4.2 Vertical Scaling
- **Database**: Upgrade RDS instance type as needed
- **Services**: Increase container CPU/memory allocation
- **Cache**: Upgrade ElastiCache node type

#### 8.4.3 Auto-Scaling Policies
```yaml
Service Auto-Scaling:
  Target CPU Utilization: 70%
  Target Memory Utilization: 80%
  Min Instances: 2
  Max Instances: 10
  Scale-up Cooldown: 60 seconds
  Scale-down Cooldown: 300 seconds
```


### 8.5 CI/CD Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                        CI/CD Pipeline                            │
│                                                                  │
│  ┌────────────┐      ┌────────────┐      ┌────────────┐        │
│  │   GitHub   │─────>│   GitHub   │─────>│   Build    │        │
│  │   Commit   │      │   Actions  │      │   & Test   │        │
│  └────────────┘      └────────────┘      └──────┬─────┘        │
│                                                  │              │
│                                         ┌────────┴─────┐        │
│                                         │  Unit Tests  │        │
│                                         │  Lint Check  │        │
│                                         │  Security    │        │
│                                         │  Scan        │        │
│                                         └────────┬─────┘        │
│                                                  │              │
│                                         ┌────────┴─────┐        │
│                                         │   Build      │        │
│                                         │   Docker     │        │
│                                         │   Images     │        │
│                                         └────────┬─────┘        │
│                                                  │              │
│                                         ┌────────┴─────┐        │
│                                         │    Push to   │        │
│                                         │     ECR      │        │
│                                         └────────┬─────┘        │
│                                                  │              │
│                      ┌───────────────────────────┴──────┐       │
│                      │                                  │       │
│              ┌───────┴────────┐              ┌──────────┴─────┐ │
│              │   Deploy to    │              │   Deploy to    │ │
│              │    Staging     │              │   Production   │ │
│              │   (Automatic)  │              │    (Manual     │ │
│              │                │              │    Approval)   │ │
│              └───────┬────────┘              └────────┬───────┘ │
│                      │                                │         │
│              ┌───────┴────────┐              ┌────────┴───────┐ │
│              │  Integration   │              │   Smoke Tests  │ │
│              │     Tests      │              │   Monitoring   │ │
│              └────────────────┘              └────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

#### 8.5.1 Pipeline Stages

**Stage 1: Code Quality**
- ESLint for JavaScript/React
- Prettier for code formatting
- SonarQube for code quality analysis

**Stage 2: Testing**
- Unit tests (Jest)
- Integration tests
- E2E tests (Cypress)
- Security scanning (Snyk)

**Stage 3: Build**
- Frontend: Vite build
- Backend: Docker image build
- Tag with commit SHA and version

**Stage 4: Deploy to Staging**
- Automatic deployment
- Database migrations
- Integration tests
- Performance tests

**Stage 5: Deploy to Production**
- Manual approval required
- Blue-green deployment
- Smoke tests
- Rollback capability


---

## 9. Technology Stack

### 9.1 Frontend Technologies

#### 9.1.1 Core Framework
| Technology | Version | Purpose |
|------------|---------|---------|
| React | 18.2.0 | UI framework |
| React DOM | 18.2.0 | DOM rendering |
| React Router | 6.0.2 | Client-side routing |
| Redux Toolkit | 2.6.1 | State management |
| Redux | 5.0.1 | State container |

#### 9.1.2 UI & Styling
| Technology | Version | Purpose |
|------------|---------|---------|
| TailwindCSS | 3.4.6 | Utility-first CSS framework |
| Framer Motion | 10.16.4 | Animation library |
| Lucide React | 0.484.0 | Icon library |
| TailwindCSS Forms | 0.5.7 | Form styling |
| TailwindCSS Typography | 0.5.16 | Typography plugin |

#### 9.1.3 Data Visualization
| Technology | Version | Purpose |
|------------|---------|---------|
| D3.js | 7.9.0 | Advanced data visualization |
| Recharts | 2.15.2 | React chart library |

#### 9.1.4 Form & Validation
| Technology | Version | Purpose |
|------------|---------|---------|
| React Hook Form | 7.55.0 | Form management |
| Yup | - | Schema validation |

#### 9.1.5 HTTP & API
| Technology | Version | Purpose |
|------------|---------|---------|
| Axios | 1.8.4 | HTTP client |

#### 9.1.6 Utilities
| Technology | Version | Purpose |
|------------|---------|---------|
| date-fns | 4.1.0 | Date manipulation |
| React Helmet | 6.1.0 | Document head management |

#### 9.1.7 Build Tools
| Technology | Version | Purpose |
|------------|---------|---------|
| Vite | 5.0.0 | Build tool & dev server |
| PostCSS | 8.4.8 | CSS processing |
| Autoprefixer | 10.4.2 | CSS vendor prefixing |


### 9.2 Backend Technologies

#### 9.2.1 Runtime & Framework
| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | 18.x LTS | JavaScript runtime |
| Express.js | 4.18.x | Web application framework |
| TypeScript | 5.x | Type-safe JavaScript |

#### 9.2.2 Authentication & Security
| Technology | Version | Purpose |
|------------|---------|---------|
| jsonwebtoken | 9.x | JWT token generation |
| bcrypt | 5.x | Password hashing |
| helmet | 7.x | Security headers |
| cors | 2.x | CORS middleware |
| express-rate-limit | 6.x | Rate limiting |

#### 9.2.3 Database & ORM
| Technology | Version | Purpose |
|------------|---------|---------|
| PostgreSQL | 15.x | Primary database |
| TimescaleDB | 2.x | Time-series extension |
| Prisma | 5.x | ORM & query builder |
| pg | 8.x | PostgreSQL client |

#### 9.2.4 Caching
| Technology | Version | Purpose |
|------------|---------|---------|
| Redis | 7.x | In-memory cache |
| ioredis | 5.x | Redis client |

#### 9.2.5 Zero-Knowledge Proofs
| Technology | Version | Purpose |
|------------|---------|---------|
| snarkjs | 0.7.x | zk-SNARKs library |
| circomlib | 2.x | Circuit library |
| crypto | Built-in | Cryptographic operations |

#### 9.2.6 Validation & Utilities
| Technology | Version | Purpose |
|------------|---------|---------|
| joi | 17.x | Request validation |
| winston | 3.x | Logging |
| dotenv | 16.x | Environment variables |
| uuid | 9.x | UUID generation |

#### 9.2.7 Testing
| Technology | Version | Purpose |
|------------|---------|---------|
| Jest | 29.x | Testing framework |
| Supertest | 6.x | HTTP testing |
| @faker-js/faker | 8.x | Test data generation |


### 9.3 Infrastructure & DevOps

#### 9.3.1 Cloud Platform (AWS)
| Service | Purpose |
|---------|---------|
| EC2 | Virtual servers |
| ECS Fargate | Container orchestration |
| RDS | Managed PostgreSQL |
| ElastiCache | Managed Redis |
| S3 | Static file storage |
| CloudFront | CDN |
| Route 53 | DNS management |
| ALB | Load balancing |
| WAF | Web application firewall |
| CloudWatch | Monitoring & logging |
| Secrets Manager | Credential management |
| KMS | Encryption key management |
| SNS | Notifications |
| SQS | Message queue |

#### 9.3.2 Containerization
| Technology | Version | Purpose |
|------------|---------|---------|
| Docker | 24.x | Container runtime |
| Docker Compose | 2.x | Local orchestration |

#### 9.3.3 CI/CD
| Technology | Purpose |
|------------|---------|
| GitHub Actions | CI/CD pipeline |
| GitHub Container Registry | Docker image registry |
| AWS ECR | Production image registry |

#### 9.3.4 Monitoring & Observability
| Technology | Purpose |
|------------|---------|
| CloudWatch | AWS monitoring |
| CloudWatch Logs | Log aggregation |
| X-Ray | Distributed tracing |
| Prometheus | Metrics collection (optional) |
| Grafana | Metrics visualization (optional) |

#### 9.3.5 Security Tools
| Technology | Purpose |
|------------|---------|
| Snyk | Dependency scanning |
| SonarQube | Code quality & security |
| AWS WAF | DDoS protection |
| AWS Shield | DDoS protection |

### 9.4 Development Tools

#### 9.4.1 Code Quality
| Technology | Purpose |
|------------|---------|
| ESLint | JavaScript linting |
| Prettier | Code formatting |
| Husky | Git hooks |
| lint-staged | Pre-commit linting |

#### 9.4.2 Testing Tools
| Technology | Purpose |
|------------|---------|
| Jest | Unit testing |
| React Testing Library | Component testing |
| Cypress | E2E testing |
| Postman | API testing |

#### 9.4.3 Documentation
| Technology | Purpose |
|------------|---------|
| JSDoc | Code documentation |
| Swagger/OpenAPI | API documentation |
| Storybook | Component documentation |


---

## 10. Security Architecture

### 10.1 Security Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                      Security Architecture                       │
│                                                                  │
│  Layer 1: Network Security                                      │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ - AWS WAF (Web Application Firewall)                     │  │
│  │ - DDoS Protection (AWS Shield)                           │  │
│  │ - VPC with private subnets                               │  │
│  │ - Security Groups & NACLs                                │  │
│  │ - SSL/TLS encryption (HTTPS only)                        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│  Layer 2: Application Security                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ - JWT authentication                                      │  │
│  │ - Rate limiting                                           │  │
│  │ - Input validation & sanitization                        │  │
│  │ - CORS policy enforcement                                │  │
│  │ - Security headers (Helmet.js)                           │  │
│  │ - XSS protection                                          │  │
│  │ - CSRF protection                                         │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│  Layer 3: Data Security                                         │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ - Encryption at rest (AWS KMS)                           │  │
│  │ - Encryption in transit (TLS 1.3)                        │  │
│  │ - Password hashing (bcrypt)                              │  │
│  │ - Zero-knowledge proofs                                  │  │
│  │ - Database encryption                                    │  │
│  │ - Secure credential storage (Secrets Manager)            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│  Layer 4: Monitoring & Audit                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ - Comprehensive audit logging                            │  │
│  │ - Security event monitoring                              │  │
│  │ - Anomaly detection                                      │  │
│  │ - Access logging                                         │  │
│  │ - Compliance reporting                                   │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 10.2 Authentication & Authorization

#### 10.2.1 JWT Token Structure
```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "userId": "uuid",
    "email": "user@example.com",
    "role": "end_user",
    "iat": 1707912000,
    "exp": 1707915600
  },
  "signature": "..."
}
```

#### 10.2.2 Token Lifecycle
- **Access Token**: 1 hour expiration
- **Refresh Token**: 7 days expiration
- **Token Rotation**: New tokens on refresh
- **Token Revocation**: Blacklist in Redis

#### 10.2.3 Role-Based Access Control (RBAC)
```
Roles:
  - end_user: Basic user access
  - admin: Full system access
  - security_analyst: Security features access

Permissions Matrix:
┌─────────────────────┬──────────┬───────┬──────────────────┐
│ Resource            │ End User │ Admin │ Security Analyst │
├─────────────────────┼──────────┼───────┼──────────────────┤
│ Own Profile         │ RW       │ RW    │ R                │
│ All Profiles        │ -        │ RW    │ R                │
│ Behavioral Data     │ R (own)  │ RW    │ R                │
│ ZKP Generation      │ RW (own) │ RW    │ R                │
│ Return Requests     │ RW (own) │ RW    │ R                │
│ Anomaly Detection   │ R (own)  │ RW    │ RW               │
│ Audit Logs          │ R (own)  │ RW    │ R                │
│ System Config       │ -        │ RW    │ -                │
└─────────────────────┴──────────┴───────┴──────────────────┘
```


### 10.3 Data Protection

#### 10.3.1 Encryption Standards
- **At Rest**: AES-256 encryption via AWS KMS
- **In Transit**: TLS 1.3
- **Database**: Transparent Data Encryption (TDE)
- **Backups**: Encrypted with separate keys

#### 10.3.2 Sensitive Data Handling
```
Data Classification:
┌──────────────────┬─────────────┬──────────────┬─────────────┐
│ Data Type        │ Sensitivity │ Encryption   │ Retention   │
├──────────────────┼─────────────┼──────────────┼─────────────┤
│ Passwords        │ Critical    │ bcrypt hash  │ Permanent   │
│ JWT Tokens       │ High        │ Signed       │ 7 days      │
│ Behavioral Data  │ High        │ At rest      │ 90 days     │
│ ZKP Proofs       │ Medium      │ At rest      │ 30 days     │
│ Audit Logs       │ Medium      │ At rest      │ 1 year      │
│ Session Data     │ Medium      │ Redis        │ 24 hours    │
└──────────────────┴─────────────┴──────────────┴─────────────┘
```

#### 10.3.3 Privacy Compliance
- **GDPR**: Right to access, rectification, erasure
- **CCPA**: Data disclosure and deletion
- **Data Minimization**: Collect only necessary data
- **Consent Management**: Explicit user consent
- **Anonymization**: Remove PII from analytics

### 10.4 Security Best Practices

#### 10.4.1 Input Validation
```javascript
// Example validation schema
const loginSchema = Joi.object({
  email: Joi.string().email().required(),
  password: Joi.string().min(8).max(128).required()
});

const behavioralMetricSchema = Joi.object({
  type: Joi.string().valid('mouse_speed', 'typing_speed', 'scroll_speed'),
  value: Joi.number().min(0).max(10000).required(),
  timestamp: Joi.date().iso().required()
});
```

#### 10.4.2 Rate Limiting
```javascript
// Rate limit configuration
const rateLimitConfig = {
  windowMs: 60 * 1000, // 1 minute
  max: 100, // 100 requests per minute
  message: 'Too many requests, please try again later',
  standardHeaders: true,
  legacyHeaders: false
};

// Endpoint-specific limits
const authRateLimit = {
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 login attempts
  skipSuccessfulRequests: true
};
```

#### 10.4.3 Security Headers
```javascript
// Helmet.js configuration
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https:"],
      connectSrc: ["'self'", "https://api.zk-shield.com"]
    }
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  }
}));
```

### 10.5 Vulnerability Management

#### 10.5.1 Security Scanning
- **Dependency Scanning**: Snyk (daily)
- **Code Analysis**: SonarQube (on commit)
- **Container Scanning**: AWS ECR scanning
- **Penetration Testing**: Quarterly

#### 10.5.2 Incident Response Plan
```
1. Detection
   - Automated alerts via CloudWatch
   - Anomaly detection triggers
   - User reports

2. Assessment
   - Severity classification
   - Impact analysis
   - Affected systems identification

3. Containment
   - Isolate affected systems
   - Revoke compromised credentials
   - Block malicious IPs

4. Eradication
   - Remove threat
   - Patch vulnerabilities
   - Update security rules

5. Recovery
   - Restore services
   - Verify system integrity
   - Monitor for recurrence

6. Post-Incident
   - Root cause analysis
   - Documentation
   - Process improvement
```


---

## 11. Performance Considerations

### 11.1 Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Page Load Time | < 3 seconds | First Contentful Paint |
| API Response Time | < 200ms | P95 latency |
| Trust Score Calculation | < 100ms | Server-side processing |
| ZKP Generation | < 15 seconds | End-to-end |
| Database Query Time | < 50ms | P95 latency |
| Cache Hit Rate | > 80% | Redis metrics |

### 11.2 Frontend Optimization

#### 11.2.1 Code Splitting
```javascript
// Lazy loading routes
const BehavioralMonitoring = lazy(() => 
  import('./pages/behavioral-monitoring-dashboard')
);
const ZKPVerification = lazy(() => 
  import('./pages/zero-knowledge-proof-verification')
);

// Route-based code splitting
<Suspense fallback={<LoadingSpinner />}>
  <Routes>
    <Route path="/behavioral-monitoring" element={<BehavioralMonitoring />} />
    <Route path="/zkp-verification" element={<ZKPVerification />} />
  </Routes>
</Suspense>
```

#### 11.2.2 Asset Optimization
- **Image Optimization**: WebP format, lazy loading
- **Bundle Size**: Target < 500KB initial bundle
- **Tree Shaking**: Remove unused code
- **Minification**: Terser for production builds
- **Compression**: Gzip/Brotli compression

#### 11.2.3 React Performance
```javascript
// Memoization
const MemoizedChart = React.memo(BehaviorChart, (prev, next) => {
  return prev.data === next.data;
});

// useMemo for expensive calculations
const trustScore = useMemo(() => {
  return calculateTrustScore(metrics);
}, [metrics]);

// useCallback for event handlers
const handleMetricUpdate = useCallback((metric) => {
  dispatch(updateMetric(metric));
}, [dispatch]);
```

### 11.3 Backend Optimization

#### 11.3.1 Database Optimization
```sql
-- Indexes for common queries
CREATE INDEX idx_behavioral_metrics_user_time 
  ON behavioral_metrics(user_id, timestamp DESC);

CREATE INDEX idx_trust_scores_user_calculated 
  ON trust_scores(user_id, calculated_at DESC);

-- Partitioning for time-series data
CREATE TABLE behavioral_metrics_2026_02 
  PARTITION OF behavioral_metrics
  FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

-- Materialized views for analytics
CREATE MATERIALIZED VIEW user_daily_stats AS
SELECT 
  user_id,
  DATE(timestamp) as date,
  AVG(metric_value) as avg_value,
  COUNT(*) as sample_count
FROM behavioral_metrics
GROUP BY user_id, DATE(timestamp);
```

#### 11.3.2 Caching Strategy
```javascript
// Cache-aside pattern
async function getTrustScore(userId) {
  // Check cache first
  const cached = await redis.get(`trust_score:${userId}`);
  if (cached) {
    return JSON.parse(cached);
  }
  
  // Calculate if not cached
  const score = await calculateTrustScore(userId);
  
  // Store in cache with TTL
  await redis.setex(
    `trust_score:${userId}`,
    300, // 5 minutes
    JSON.stringify(score)
  );
  
  return score;
}
```

#### 11.3.3 Query Optimization
```javascript
// Batch database operations
async function saveBehavioralMetrics(metrics) {
  // Use bulk insert instead of individual inserts
  await prisma.behavioralMetric.createMany({
    data: metrics,
    skipDuplicates: true
  });
}

// Use connection pooling
const pool = new Pool({
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});
```


### 11.4 Network Optimization

#### 11.4.1 CDN Configuration
```
CloudFront Distribution:
  - Origin: S3 bucket (frontend)
  - Cache Behavior:
    - Static assets: 1 year TTL
    - HTML files: 5 minutes TTL
    - API calls: No cache
  - Compression: Gzip, Brotli
  - HTTP/2: Enabled
  - Edge Locations: Global
```

#### 11.4.2 API Optimization
```javascript
// Response compression
app.use(compression({
  level: 6,
  threshold: 1024,
  filter: (req, res) => {
    if (req.headers['x-no-compression']) {
      return false;
    }
    return compression.filter(req, res);
  }
}));

// Request batching
app.post('/api/v1/behavioral/metrics/batch', async (req, res) => {
  const { metrics } = req.body;
  await saveBehavioralMetrics(metrics);
  res.status(201).json({ success: true });
});
```

### 11.5 Monitoring & Profiling

#### 11.5.1 Performance Metrics
```javascript
// Custom CloudWatch metrics
const cloudwatch = new CloudWatch();

async function recordMetric(metricName, value, unit) {
  await cloudwatch.putMetricData({
    Namespace: 'ZKShield/Performance',
    MetricData: [{
      MetricName: metricName,
      Value: value,
      Unit: unit,
      Timestamp: new Date()
    }]
  });
}

// Track API response times
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    recordMetric('APIResponseTime', duration, 'Milliseconds');
  });
  next();
});
```

#### 11.5.2 Performance Alerts
```yaml
CloudWatch Alarms:
  - API Response Time > 500ms (P95)
  - Database Query Time > 100ms (P95)
  - Error Rate > 1%
  - CPU Utilization > 80%
  - Memory Utilization > 85%
  - Cache Hit Rate < 70%
```

---

## 12. Scalability Strategy

### 12.1 Horizontal Scaling

#### 12.1.1 Stateless Services
```
All application services are stateless:
  - No local session storage
  - No in-memory caching (use Redis)
  - No file system dependencies
  - Enables easy horizontal scaling
```

#### 12.1.2 Load Balancing
```
Application Load Balancer Configuration:
  - Algorithm: Round Robin
  - Health Check: /health endpoint
  - Interval: 30 seconds
  - Timeout: 5 seconds
  - Unhealthy Threshold: 2
  - Healthy Threshold: 2
  - Deregistration Delay: 30 seconds
```

#### 12.1.3 Auto-Scaling Rules
```yaml
ECS Service Auto-Scaling:
  Metrics:
    - CPU Utilization:
        Target: 70%
        Scale Out: +2 tasks
        Scale In: -1 task
    - Memory Utilization:
        Target: 80%
        Scale Out: +2 tasks
        Scale In: -1 task
    - Request Count:
        Target: 1000 requests/minute per task
        Scale Out: +3 tasks
        Scale In: -1 task
  
  Constraints:
    Min Tasks: 2
    Max Tasks: 20
    Cooldown Period: 300 seconds
```


### 12.2 Vertical Scaling

#### 12.2.1 Database Scaling
```
RDS PostgreSQL Scaling Path:
  Current: db.t3.medium (2 vCPU, 4 GB RAM)
  Stage 1: db.t3.large (2 vCPU, 8 GB RAM)
  Stage 2: db.r5.large (2 vCPU, 16 GB RAM)
  Stage 3: db.r5.xlarge (4 vCPU, 32 GB RAM)
  Stage 4: db.r5.2xlarge (8 vCPU, 64 GB RAM)

Read Replicas:
  - Add read replicas for read-heavy workloads
  - Route analytics queries to replicas
  - Automatic failover with Multi-AZ
```

#### 12.2.2 Cache Scaling
```
ElastiCache Redis Scaling:
  Current: cache.t3.medium (2 vCPU, 3.09 GB)
  Stage 1: cache.r5.large (2 vCPU, 13.07 GB)
  Stage 2: cache.r5.xlarge (4 vCPU, 26.32 GB)
  
  Cluster Mode:
  - Enable cluster mode for sharding
  - 3-6 shards for horizontal distribution
  - 2-3 replicas per shard for HA
```

### 12.3 Data Partitioning

#### 12.3.1 Database Sharding Strategy
```sql
-- Shard by user_id hash
CREATE TABLE behavioral_metrics_shard_0 (
  LIKE behavioral_metrics INCLUDING ALL
) PARTITION OF behavioral_metrics
FOR VALUES WITH (MODULUS 4, REMAINDER 0);

CREATE TABLE behavioral_metrics_shard_1 (
  LIKE behavioral_metrics INCLUDING ALL
) PARTITION OF behavioral_metrics
FOR VALUES WITH (MODULUS 4, REMAINDER 1);

-- Time-based partitioning
CREATE TABLE behavioral_metrics_2026_02 
  PARTITION OF behavioral_metrics
  FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
```

#### 12.3.2 Cache Partitioning
```javascript
// Consistent hashing for Redis cluster
const Redis = require('ioredis');

const cluster = new Redis.Cluster([
  { host: 'redis-node-1', port: 6379 },
  { host: 'redis-node-2', port: 6379 },
  { host: 'redis-node-3', port: 6379 }
], {
  redisOptions: {
    password: process.env.REDIS_PASSWORD
  }
});

// Keys automatically distributed across nodes
await cluster.set(`trust_score:${userId}`, score);
```

### 12.4 Capacity Planning

#### 12.4.1 Growth Projections
```
Year 1:
  - Users: 10,000
  - Daily Active Users: 3,000
  - API Requests/day: 500,000
  - Database Size: 50 GB
  - Bandwidth: 100 GB/day

Year 2:
  - Users: 50,000
  - Daily Active Users: 15,000
  - API Requests/day: 2,500,000
  - Database Size: 250 GB
  - Bandwidth: 500 GB/day

Year 3:
  - Users: 200,000
  - Daily Active Users: 60,000
  - API Requests/day: 10,000,000
  - Database Size: 1 TB
  - Bandwidth: 2 TB/day
```

#### 12.4.2 Resource Requirements
```
Year 1 Infrastructure:
  - Frontend: CloudFront + S3
  - API: 4 ECS tasks (2 vCPU, 4 GB each)
  - Database: db.t3.large (2 vCPU, 8 GB)
  - Cache: cache.t3.medium (2 vCPU, 3 GB)
  - Estimated Cost: $800/month

Year 2 Infrastructure:
  - Frontend: CloudFront + S3
  - API: 10 ECS tasks (2 vCPU, 4 GB each)
  - Database: db.r5.xlarge + 2 read replicas
  - Cache: cache.r5.large cluster (3 nodes)
  - Estimated Cost: $2,500/month

Year 3 Infrastructure:
  - Frontend: CloudFront + S3
  - API: 30 ECS tasks (4 vCPU, 8 GB each)
  - Database: db.r5.2xlarge + 4 read replicas
  - Cache: cache.r5.xlarge cluster (6 nodes)
  - Estimated Cost: $8,000/month
```


### 12.5 Disaster Recovery

#### 12.5.1 Backup Strategy
```
Database Backups:
  - Automated daily snapshots (RDS)
  - Retention: 30 days
  - Point-in-time recovery: 5 minutes
  - Cross-region replication: Enabled
  - Backup window: 02:00-04:00 UTC

Application Backups:
  - Docker images: Stored in ECR
  - Configuration: Version controlled in Git
  - Secrets: AWS Secrets Manager with replication
```

#### 12.5.2 High Availability
```
Multi-AZ Deployment:
  - Database: Multi-AZ with automatic failover
  - Cache: Redis cluster with replicas
  - Application: Distributed across 3 AZs
  - Load Balancer: Cross-zone enabled

Failover Times:
  - Database: < 2 minutes (automatic)
  - Cache: < 30 seconds (automatic)
  - Application: < 1 minute (health check)
```

#### 12.5.3 Recovery Objectives
```
RTO (Recovery Time Objective):
  - Critical Services: 15 minutes
  - Non-Critical Services: 1 hour
  - Full System: 4 hours

RPO (Recovery Point Objective):
  - Database: 5 minutes
  - Behavioral Data: 15 minutes
  - Configuration: 0 (version controlled)
```

---

## Appendix A: API Endpoint Summary

### Authentication Endpoints
- POST /api/v1/auth/login
- POST /api/v1/auth/logout
- POST /api/v1/auth/refresh
- GET /api/v1/auth/verify

### Behavioral Analytics Endpoints
- POST /api/v1/behavioral/metrics
- GET /api/v1/behavioral/trust-score/:userId
- GET /api/v1/behavioral/analytics/:userId
- GET /api/v1/behavioral/history/:userId

### Zero-Knowledge Proof Endpoints
- POST /api/v1/zkp/generate
- POST /api/v1/zkp/verify
- GET /api/v1/zkp/proof/:proofId
- GET /api/v1/zkp/status/:proofId

### Return Eligibility Endpoints
- POST /api/v1/returns/request
- GET /api/v1/returns/eligibility/:requestId
- GET /api/v1/returns/audit-trail/:userId
- PUT /api/v1/returns/decision/:requestId

### Anomaly Detection Endpoints
- POST /api/v1/anomaly/analyze
- GET /api/v1/anomaly/comparison/:userId
- GET /api/v1/anomaly/risk-score/:userId
- GET /api/v1/anomaly/alerts/:userId

---

## Appendix B: Database Tables Summary

### PostgreSQL Tables
1. users - User profiles and authentication
2. sessions - Active user sessions
3. trust_scores - Calculated trust scores
4. zkp_proofs - Zero-knowledge proofs
5. return_requests - Return eligibility requests
6. audit_logs - System audit trail
7. attacker_profiles - Known attacker patterns
8. anomaly_detections - Detected anomalies

### TimescaleDB Tables
1. behavioral_metrics - Time-series behavioral data
2. activity_events - User activity events

### Redis Keys
1. session:{session_id} - Session data
2. trust_score:{user_id} - Cached trust scores
3. rate_limit:{user_id}:{endpoint} - Rate limiting
4. api_cache:{endpoint}:{params} - API responses

---

## Appendix C: Environment Variables

### Frontend (.env)
```
VITE_API_BASE_URL=https://api.zk-shield.com/api/v1
VITE_APP_NAME=ZK-Shield
VITE_APP_VERSION=1.0.0
VITE_ENABLE_ANALYTICS=true
```

### Backend (.env)
```
# Server
NODE_ENV=production
PORT=3000
API_VERSION=v1

# Database
DATABASE_URL=postgresql://user:pass@host:5432/zkshield
TIMESCALE_URL=postgresql://user:pass@host:5432/zkshield_timeseries
DATABASE_POOL_SIZE=20

# Redis
REDIS_URL=redis://host:6379
REDIS_PASSWORD=secret
REDIS_TLS=true

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRATION=3600
REFRESH_TOKEN_EXPIRATION=604800

# AWS
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
S3_BUCKET=zk-shield-assets

# ZKP
ZKP_CIRCUIT_PATH=/app/circuits
ZKP_PROVING_KEY_PATH=/app/keys/proving_key.json
ZKP_VERIFICATION_KEY_PATH=/app/keys/verification_key.json

# Monitoring
CLOUDWATCH_LOG_GROUP=/aws/ecs/zk-shield
CLOUDWATCH_LOG_STREAM=api-service
```

---

## Appendix D: Glossary

**3-Tier Architecture**: Software architecture pattern with presentation, application, and data layers

**Auto-Scaling**: Automatic adjustment of computing resources based on demand

**Behavioral Analytics**: Analysis of user interaction patterns

**CDN (Content Delivery Network)**: Distributed network of servers for content delivery

**ECS (Elastic Container Service)**: AWS container orchestration service

**JWT (JSON Web Token)**: Compact token format for authentication

**Multi-AZ**: Deployment across multiple availability zones for high availability

**ORM (Object-Relational Mapping)**: Database abstraction layer

**RBAC (Role-Based Access Control)**: Access control based on user roles

**RTO (Recovery Time Objective)**: Maximum acceptable downtime

**RPO (Recovery Point Objective)**: Maximum acceptable data loss

**SPA (Single Page Application)**: Web application that loads a single HTML page

**TimescaleDB**: PostgreSQL extension for time-series data

**Trust Score**: Numerical value representing user authenticity confidence

**Zero-Knowledge Proof**: Cryptographic method for proving knowledge without revealing information

**zk-SNARKs**: Zero-Knowledge Succinct Non-Interactive Argument of Knowledge

---

## Appendix E: Revision History

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | February 14, 2026 | Architecture Team | Initial system design document |

---

## Appendix F: Approval

This System Design Document has been reviewed and approved by:

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Lead Architect | _______________ | _______________ | ________ |
| Backend Lead | _______________ | _______________ | ________ |
| Frontend Lead | _______________ | _______________ | ________ |
| DevOps Lead | _______________ | _______________ | ________ |
| Security Lead | _______________ | _______________ | ________ |
| Project Manager | _______________ | _______________ | ________ |

---

**End of Document**

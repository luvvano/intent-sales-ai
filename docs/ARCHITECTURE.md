# Architecture & System Design

Technical architecture for Intent Sales AI.

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENTS                                         │
├─────────────────┬─────────────────┬─────────────────┬───────────────────────┤
│   React SPA     │ Chrome Extension│   Mobile App    │    Public API         │
│   (Dashboard)   │ (LinkedIn/Email)│   (Future)      │    (Integrations)     │
└────────┬────────┴────────┬────────┴────────┬────────┴──────────┬────────────┘
         │                 │                 │                   │
         └─────────────────┴─────────────────┴───────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY                                        │
│                    (Authentication, Rate Limiting, Routing)                  │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         ▼                          ▼                          ▼
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│   Core API      │      │  Signal Service │      │  AI Service     │
│   (Go)          │      │  (Go)           │      │  (Go + Python)  │
│                 │      │                 │      │                 │
│ • Prospects     │      │ • Signal Ingest │      │ • Message Gen   │
│ • Sequences     │      │ • Processing    │      │ • Scoring ML    │
│ • Campaigns     │      │ • Enrichment    │      │ • Embeddings    │
│ • Users/Teams   │      │ • Scoring       │      │ • Fine-tuning   │
└────────┬────────┘      └────────┬────────┘      └────────┬────────┘
         │                        │                        │
         └────────────────────────┼────────────────────────┘
                                  │
         ┌────────────────────────┼────────────────────────┐
         ▼                        ▼                        ▼
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│   PostgreSQL    │      │   ClickHouse    │      │     Redis       │
│                 │      │                 │      │                 │
│ • Users         │      │ • Events        │      │ • Cache         │
│ • Prospects     │      │ • Analytics     │      │ • Sessions      │
│ • Sequences     │      │ • Time-series   │      │ • Rate limits   │
│ • Signals       │      │ • A/B tests     │      │ • Job queues    │
└─────────────────┘      └─────────────────┘      └─────────────────┘
```

---

## Tech Stack

### Backend: Go

**Why Go:**
- Excellent concurrency for high-throughput signal processing
- Fast compile times and deployment
- Strong typing with good developer experience
- Great standard library for HTTP services
- Easy to deploy (single binary)

**Key Libraries:**
- `chi` - HTTP router
- `sqlx` - Database access
- `go-redis` - Redis client
- `ClickHouse/clickhouse-go` - ClickHouse client
- `golang-jwt/jwt` - JWT authentication
- `go-playground/validator` - Request validation

### Frontend: React + TypeScript

**Why React:**
- Component-based architecture
- Large ecosystem and community
- TypeScript for type safety
- Excellent tooling (Vite, ESLint, Prettier)

**Key Libraries:**
- `React 18` - UI framework
- `TypeScript` - Type safety
- `TanStack Query` - Data fetching
- `Zustand` - State management
- `Tailwind CSS` - Styling
- `Radix UI` - Accessible components
- `React Hook Form` - Forms
- `Recharts` - Analytics charts

### Databases

#### PostgreSQL (Primary Database)
- ACID compliance for transactional data
- Rich querying capabilities
- JSON support for flexible schemas
- Proven reliability and performance

**Tables:**
- `users`, `organizations`, `teams`
- `prospects`, `companies`
- `signals`, `signal_types`
- `sequences`, `sequence_steps`, `sequence_enrollments`
- `messages`, `message_templates`
- `integrations`, `crm_mappings`

#### ClickHouse (Analytics Database)
- Column-oriented for analytical queries
- Extremely fast aggregations
- Efficient time-series storage
- Real-time analytics capability

**Tables:**
- `events` - All user/system events
- `email_events` - Opens, clicks, replies
- `signal_events` - Signal detections
- `ab_test_results` - A/B test data

#### Redis (Cache & Queue)
- Session storage
- API response caching
- Rate limiting
- Background job queues (using Redis Streams)
- Real-time features (pub/sub)

---

## Service Architecture

### Core API Service

The main application service handling:

```
/api/v1/
├── /auth
│   ├── POST /login
│   ├── POST /register
│   ├── POST /refresh
│   └── POST /logout
├── /users
│   ├── GET /me
│   └── PATCH /me
├── /organizations
│   ├── GET /:id
│   ├── GET /:id/members
│   └── POST /:id/invite
├── /prospects
│   ├── GET /
│   ├── POST /
│   ├── GET /:id
│   ├── PATCH /:id
│   ├── DELETE /:id
│   └── GET /:id/signals
├── /companies
│   ├── GET /
│   ├── GET /:id
│   └── GET /:id/prospects
├── /sequences
│   ├── GET /
│   ├── POST /
│   ├── GET /:id
│   ├── PATCH /:id
│   ├── POST /:id/enroll
│   └── POST /:id/pause
├── /messages
│   ├── POST /generate
│   ├── POST /send
│   └── GET /templates
├── /integrations
│   ├── GET /
│   ├── POST /hubspot/connect
│   ├── POST /salesforce/connect
│   └── POST /sync
└── /analytics
    ├── GET /dashboard
    ├── GET /sequences/:id/performance
    └── GET /ab-tests
```

### Signal Service

Dedicated service for signal processing:

```go
// Signal processing pipeline
type SignalPipeline struct {
    Ingester    SignalIngester      // Fetch from sources
    Processor   SignalProcessor     // Normalize & enrich
    Scorer      SignalScorer        // Calculate signal strength
    Matcher     ProspectMatcher     // Match to prospects
    Notifier    SignalNotifier      // Alert users
}

// Signal sources
type SignalSource interface {
    Name() string
    Fetch(ctx context.Context, params FetchParams) ([]RawSignal, error)
    Schedule() string // Cron schedule
}

// Implemented sources:
// - JobPostingSource (LinkedIn, Indeed, Greenhouse)
// - FundingSource (Crunchbase, press releases)
// - TechStackSource (BuiltWith, Wappalyzer)
// - LeadershipSource (LinkedIn, news)
```

### AI Service

Handles all AI/ML operations:

```go
// Message generation
type MessageGenerator struct {
    Provider    LLMProvider         // OpenAI, Anthropic
    Templates   TemplateStore       // Prompt templates
    Personalizer Personalizer       // Signal-based personalization
}

// Scoring models
type ScoringEngine struct {
    FitScorer       FitScorer       // ICP matching
    IntentScorer    IntentScorer    // Signal-based intent
    EngagementScorer EngagementScorer // Activity-based
    MLScorer        MLScorer        // Trained model (Python sidecar)
}
```

---

## Data Models

### Core Entities

```sql
-- Organizations and Users
CREATE TABLE organizations (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    plan TEXT DEFAULT 'free',
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE users (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    email TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    role TEXT DEFAULT 'member', -- admin, manager, member
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Prospects and Companies
CREATE TABLE companies (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    name TEXT NOT NULL,
    domain TEXT,
    industry TEXT,
    size_range TEXT,
    linkedin_url TEXT,
    enrichment_data JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE prospects (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    company_id UUID REFERENCES companies(id),
    email TEXT,
    first_name TEXT,
    last_name TEXT,
    title TEXT,
    linkedin_url TEXT,
    score INTEGER DEFAULT 0,
    score_breakdown JSONB DEFAULT '{}',
    status TEXT DEFAULT 'new', -- new, contacted, engaged, qualified, converted
    owner_id UUID REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Signals
CREATE TABLE signal_types (
    id TEXT PRIMARY KEY, -- e.g., 'funding_round', 'job_posting'
    name TEXT NOT NULL,
    category TEXT NOT NULL, -- financial, hiring, tech, leadership
    default_weight INTEGER DEFAULT 50
);

CREATE TABLE signals (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    company_id UUID REFERENCES companies(id),
    signal_type_id TEXT REFERENCES signal_types(id),
    title TEXT NOT NULL,
    description TEXT,
    source_url TEXT,
    strength INTEGER DEFAULT 50, -- 0-100
    metadata JSONB DEFAULT '{}',
    detected_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ
);

-- Sequences
CREATE TABLE sequences (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    name TEXT NOT NULL,
    status TEXT DEFAULT 'draft', -- draft, active, paused, archived
    settings JSONB DEFAULT '{}',
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE sequence_steps (
    id UUID PRIMARY KEY,
    sequence_id UUID REFERENCES sequences(id),
    step_number INTEGER NOT NULL,
    channel TEXT NOT NULL, -- email, linkedin, twitter
    delay_days INTEGER DEFAULT 0,
    template_id UUID,
    settings JSONB DEFAULT '{}',
    UNIQUE(sequence_id, step_number)
);

CREATE TABLE sequence_enrollments (
    id UUID PRIMARY KEY,
    sequence_id UUID REFERENCES sequences(id),
    prospect_id UUID REFERENCES prospects(id),
    current_step INTEGER DEFAULT 1,
    status TEXT DEFAULT 'active', -- active, paused, completed, stopped
    enrolled_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ
);
```

### ClickHouse Analytics Schema

```sql
-- Event tracking
CREATE TABLE events (
    event_id UUID,
    organization_id UUID,
    user_id UUID,
    event_type String,
    event_properties String, -- JSON
    timestamp DateTime64(3),
    date Date MATERIALIZED toDate(timestamp)
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (organization_id, date, event_type, timestamp);

-- Email events
CREATE TABLE email_events (
    event_id UUID,
    organization_id UUID,
    message_id UUID,
    prospect_id UUID,
    event_type String, -- sent, delivered, opened, clicked, replied, bounced
    metadata String, -- JSON
    timestamp DateTime64(3),
    date Date MATERIALIZED toDate(timestamp)
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (organization_id, date, event_type, timestamp);

-- A/B test results
CREATE TABLE ab_test_events (
    test_id UUID,
    variant String,
    organization_id UUID,
    prospect_id UUID,
    event_type String, -- impression, conversion
    timestamp DateTime64(3),
    date Date MATERIALIZED toDate(timestamp)
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (test_id, variant, date, timestamp);
```

---

## Infrastructure

### Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLOUDFLARE                               │
│                    (CDN, DDoS, WAF)                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      KUBERNETES CLUSTER                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │   Ingress   │  │   Ingress   │  │   Ingress   │             │
│  │   (API)     │  │   (App)     │  │  (Webhooks) │             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘             │
│         │                │                │                      │
│  ┌──────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐             │
│  │  Core API   │  │  Frontend   │  │   Signal    │             │
│  │  (3 pods)   │  │  (2 pods)   │  │  Service    │             │
│  └─────────────┘  └─────────────┘  │  (3 pods)   │             │
│                                     └─────────────┘             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ AI Service  │  │   Worker    │  │   Cron      │             │
│  │  (2 pods)   │  │  (5 pods)   │  │  (1 pod)    │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   PostgreSQL    │  │   ClickHouse    │  │     Redis       │
│   (Managed)     │  │   (Managed)     │  │   (Managed)     │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

### Environment Configuration

```yaml
# Production environment
DATABASE_URL: postgres://...
CLICKHOUSE_URL: clickhouse://...
REDIS_URL: redis://...
OPENAI_API_KEY: sk-...
ANTHROPIC_API_KEY: sk-ant-...

# Rate limits
RATE_LIMIT_REQUESTS_PER_MINUTE: 100
RATE_LIMIT_AI_REQUESTS_PER_MINUTE: 20

# Feature flags
FEATURE_LINKEDIN_INTEGRATION: true
FEATURE_TWITTER_INTEGRATION: false
FEATURE_ML_SCORING: true
```

---

## Security

### Authentication & Authorization

- **JWT tokens** with short expiry (15 min access, 7 day refresh)
- **Role-based access control** (RBAC) at organization level
- **Row-level security** in PostgreSQL for multi-tenancy
- **API key authentication** for integrations

### Data Protection

- **Encryption at rest** (AES-256)
- **Encryption in transit** (TLS 1.3)
- **PII handling** with field-level encryption for emails
- **GDPR compliance** with data export and deletion

### Security Practices

- Dependency scanning (Dependabot, Snyk)
- SAST/DAST in CI pipeline
- Regular penetration testing
- SOC 2 Type II compliance (roadmap)

---

## Scalability Considerations

### Horizontal Scaling

- Stateless services allow easy horizontal scaling
- Database read replicas for query distribution
- Redis Cluster for cache scaling
- ClickHouse sharding for analytics scale

### Performance Targets

| Metric | Target |
|--------|--------|
| API Response Time (p95) | <200ms |
| Signal Processing Latency | <5 min |
| Message Generation Time | <3 sec |
| Dashboard Load Time | <2 sec |
| Concurrent Users | 10,000+ |

### Caching Strategy

```
Request → Redis Cache → Database
              ↓
         Cache Hit? → Return cached
              ↓
         Cache Miss → Query DB → Cache result → Return
```

**Cache TTLs:**
- User sessions: 24 hours
- Prospect data: 5 minutes
- Company data: 1 hour
- Analytics aggregates: 15 minutes

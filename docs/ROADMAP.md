# Product Roadmap

Development milestones from MVP to full product.

---

## 🎯 MVP (Month 1-2)

**Goal:** Validate core value proposition with design partners

### Core Features

#### Signal Detection
- [ ] Job posting signal source (LinkedIn Jobs API)
- [ ] Funding signal source (Crunchbase API)
- [ ] Basic signal processing pipeline
- [ ] Signal-to-prospect matching

#### Message Generation
- [ ] OpenAI GPT-4 integration
- [ ] Basic email generation with signal context
- [ ] 3 email templates (intro, follow-up, break-up)
- [ ] Subject line generation

#### Prospect Management
- [ ] Manual prospect import (CSV)
- [ ] Basic prospect list view
- [ ] Prospect detail page with signals
- [ ] Simple scoring (signal count based)

#### Email Sequences
- [ ] Create basic sequences (3-5 steps)
- [ ] Manual enrollment
- [ ] Email sending via SMTP
- [ ] Basic open/click tracking

#### User Experience
- [ ] Email/password authentication
- [ ] Single-user dashboard
- [ ] Basic analytics (sent/opened/replied)

### Technical Milestones

- [ ] Go backend with core API endpoints
- [ ] React frontend with basic UI
- [ ] PostgreSQL schema and migrations
- [ ] Redis for caching and job queues
- [ ] Basic deployment to single server
- [ ] Email delivery infrastructure

### Success Criteria

- 5 design partners actively using the product
- Positive feedback on signal relevance
- >10% reply rate improvement vs baseline
- Core user flow completion <5 minutes

---

## 🚀 v1.0 (Month 3-4)

**Goal:** Launch-ready product with core integrations

### Signal Detection

- [ ] Tech stack change detection
- [ ] Leadership change signals
- [ ] Company growth signals (hiring velocity)
- [ ] Signal strength scoring algorithm
- [ ] Signal expiration and decay

### Message Generation

- [ ] LinkedIn message generation
- [ ] Multiple AI providers (add Claude)
- [ ] Message variant generation (3-5 per prospect)
- [ ] Tone and style customization
- [ ] Template library (10+ templates)

### Prospect Management

- [ ] Advanced prospect scoring (fit + intent)
- [ ] Prospect filtering and search
- [ ] Bulk actions (tag, assign, delete)
- [ ] Company profiles with enrichment
- [ ] Duplicate detection and merging

### Multi-Channel Sequences

- [ ] LinkedIn message steps
- [ ] Cross-channel sequence logic
- [ ] Conditional branching (if no reply → LinkedIn)
- [ ] Sequence templates library
- [ ] A/B testing for sequences

### CRM Integration

- [ ] HubSpot OAuth integration
- [ ] Bi-directional contact sync
- [ ] Activity logging to HubSpot
- [ ] Field mapping configuration

### Analytics

- [ ] Comprehensive dashboard
- [ ] Sequence performance analytics
- [ ] Rep performance leaderboard
- [ ] A/B test results with significance
- [ ] ClickHouse analytics backend

### Chrome Extension

- [ ] LinkedIn profile capture
- [ ] Signal overlay on LinkedIn
- [ ] One-click add to sequence
- [ ] Gmail tracking pixel injection

### Team Features

- [ ] Multi-user organizations
- [ ] Role-based permissions
- [ ] Team-level templates
- [ ] Prospect assignment

### Technical Milestones

- [ ] Kubernetes deployment
- [ ] ClickHouse analytics integration
- [ ] Background job processing at scale
- [ ] Rate limiting and abuse prevention
- [ ] Monitoring and alerting (Prometheus/Grafana)

### Success Criteria

- 50+ paying customers
- <3% churn rate
- NPS > 40
- 99.9% uptime

---

## 🌟 v2.0 (Month 5-8)

**Goal:** Enterprise-ready with advanced AI features

### Advanced Signal Detection

- [ ] Social signal monitoring (Twitter mentions)
- [ ] Review/sentiment signals (G2, Capterra)
- [ ] Custom signal sources via webhooks
- [ ] Industry-specific signal packs
- [ ] Signal clustering and trend detection

### AI Enhancements

- [ ] ML-based prospect scoring
- [ ] Model training on customer data
- [ ] Predictive reply likelihood
- [ ] Optimal send time prediction
- [ ] Voice/style learning per user

### Multi-Channel Expansion

- [ ] Twitter/X integration
- [ ] Phone/SMS step support
- [ ] Calendar integration for meeting booking
- [ ] Video message support (Loom-like)

### CRM Integrations

- [ ] Salesforce integration
- [ ] Pipedrive integration
- [ ] Bi-directional workflow triggers
- [ ] Custom object mapping
- [ ] Native CRM embedded views

### Enterprise Features

- [ ] SAML SSO
- [ ] SCIM provisioning
- [ ] Audit logging
- [ ] IP allowlisting
- [ ] Custom data retention policies
- [ ] Dedicated support

### Team & Workflow

- [ ] Territory management
- [ ] Lead routing rules
- [ ] Approval workflows
- [ ] Team analytics and coaching
- [ ] Manager dashboards

### API & Platform

- [ ] Public REST API
- [ ] Webhooks for all events
- [ ] Developer documentation
- [ ] API rate limit tiers
- [ ] White-label options

### Technical Milestones

- [ ] ML model serving infrastructure
- [ ] Real-time event streaming
- [ ] Multi-region deployment
- [ ] SOC 2 Type II certification
- [ ] 99.99% uptime SLA

### Success Criteria

- 500+ customers
- 10+ enterprise customers
- $1M ARR
- Net Revenue Retention > 120%

---

## 🔮 Future (v3.0+)

### Vision Features

- **AI Sales Co-Pilot** — Real-time suggestions during calls/meetings
- **Autonomous Sequences** — AI-managed campaigns with minimal oversight
- **Revenue Intelligence** — Predictive forecasting and deal insights
- **Conversation Intelligence** — Call recording and analysis
- **Partner Ecosystem** — Marketplace for integrations

### Market Expansion

- International markets (localization)
- Vertical-specific solutions (SaaS, Finance, Healthcare)
- SMB self-serve tier
- Agency/consultant partner program

### Platform Evolution

- Mobile app (iOS/Android)
- Slack/Teams native integration
- Custom AI model training per customer
- On-premise deployment option

---

## 📅 Timeline Summary

```
         Month 1-2          Month 3-4          Month 5-8         Month 9+
            │                  │                  │                 │
    ┌───────▼───────┐  ┌───────▼───────┐  ┌───────▼───────┐  ┌─────▼─────┐
    │     MVP       │  │    v1.0       │  │    v2.0       │  │   v3.0+   │
    │               │  │               │  │               │  │           │
    │ • Core signals│  │ • Multi-chan  │  │ • Enterprise  │  │ • AI      │
    │ • Basic AI    │  │ • HubSpot     │  │ • ML scoring  │  │   Co-Pilot│
    │ • Email seq   │  │ • Chrome ext  │  │ • All CRMs    │  │ • Revenue │
    │ • 5 partners  │  │ • Teams       │  │ • SSO/SCIM    │  │   Intel   │
    │               │  │ • 50 customers│  │ • 500 cust    │  │           │
    └───────────────┘  └───────────────┘  └───────────────┘  └───────────┘
```

---

## 🎯 Key Metrics to Track

| Metric | MVP | v1.0 | v2.0 |
|--------|-----|------|------|
| Customers | 5 | 50 | 500 |
| MRR | $0 | $25K | $100K |
| Reply Rate Lift | >10% | >20% | >30% |
| NPS | — | >40 | >50 |
| Uptime | 99% | 99.9% | 99.99% |

---

## 🚧 Current Sprint

**Sprint Goal:** Project setup and foundation

- [x] Repository structure
- [x] Documentation (README, FEATURES, ARCHITECTURE, ROADMAP)
- [ ] Backend project initialization
- [ ] Frontend project initialization
- [ ] Database schema design
- [ ] CI/CD pipeline setup

# Features & Priorities

Feature specifications organized by priority level.

## Priority Definitions

| Priority | Definition | Timeline |
|----------|------------|----------|
| **P0** | Must-have for MVP launch | MVP |
| **P1** | Critical for v1.0 release | v1.0 |
| **P2** | Important for growth/scale | v2.0+ |

---

## 🔍 Intent Signal Detection

### P0 - MVP Signals

#### Job Posting Analysis
- Monitor job boards (LinkedIn, Indeed, Greenhouse, Lever)
- Detect hiring for roles that indicate buying intent:
  - New VP/Director of Sales → Sales tools needed
  - DevOps/Platform engineers → Infrastructure tools
  - Data engineers → Data/analytics tools
- Extract tech stack requirements from job descriptions
- Track hiring velocity (surge detection)

#### Funding & Financial Signals
- Track funding announcements (Crunchbase, press releases)
- Series A/B/C triggers (budget unlocked)
- Revenue milestones and growth indicators
- M&A activity signals

### P1 - Enhanced Signals

#### Tech Stack Detection
- Analyze company websites for technology indicators
- Track technology additions/removals via BuiltWith, Wappalyzer data
- Detect when competitors' tools are adopted/removed
- GitHub organization activity monitoring

#### Leadership Changes
- New C-level/VP appointments
- Role changes that indicate strategic shifts
- LinkedIn profile change monitoring

#### Company Growth Signals
- Office expansions
- New location openings
- Team size changes
- LinkedIn company page updates

### P2 - Advanced Signals

#### Social Signals
- LinkedIn engagement patterns
- Twitter/X mentions and discussions
- Industry event attendance
- Content consumption patterns

#### Review & Sentiment Signals
- G2/Capterra review activity
- Competitor mentions in reviews
- NPS/satisfaction indicators

#### Custom Signal Sources
- Webhook integrations for custom data
- API connections to proprietary databases
- Industry-specific signal sources

---

## 🤖 AI Message Generation

### P0 - Core Generation

#### Email Composition
- Generate personalized cold emails based on intent signals
- Reference specific signals (e.g., "Saw you're hiring 3 DevOps engineers...")
- Multiple tone options (formal, casual, direct)
- Subject line generation with A/B variants
- Automatic personalization tokens

#### LinkedIn Messages
- InMail-optimized messaging (character limits)
- Connection request messages
- Follow-up message sequences
- Profile-aware personalization

### P1 - Enhanced AI Features

#### Message Variants
- Generate 3-5 variants per message
- A/B testing integration
- Performance-based learning
- Style matching to successful messages

#### Sequence Generation
- Multi-touch sequence creation
- Channel-appropriate messaging (email vs LinkedIn vs Twitter)
- Timing recommendations
- Break-up email generation

#### Objection Handling
- Generate responses to common objections
- Context-aware follow-ups
- Re-engagement messages for cold prospects

### P2 - Advanced AI

#### Voice Cloning
- Learn user's writing style
- Maintain brand voice consistency
- Team-wide style guidelines

#### Predictive Messaging
- Optimal send time prediction
- Message length optimization
- Subject line performance prediction

---

## 📊 Prospect Scoring

### P0 - Basic Scoring

#### Signal-Based Scoring
- Weighted scoring based on signal type
- Recency decay (recent signals worth more)
- Signal combination multipliers
- Score thresholds for prioritization

#### Fit Scoring
- ICP (Ideal Customer Profile) matching
- Company size fit
- Industry fit
- Technology fit

### P1 - Advanced Scoring

#### Engagement Scoring
- Email open/click tracking
- LinkedIn profile view tracking
- Website visit attribution
- Content engagement scoring

#### Composite Scoring
- Combined fit + intent + engagement score
- Dynamic score updates
- Score trending (improving/declining)
- Benchmark against won deals

### P2 - Predictive Scoring

#### ML-Based Scoring
- Train on historical win/loss data
- Feature importance visibility
- Score explanations
- Continuous model improvement

---

## 📬 Multi-Channel Sequences

### P0 - Basic Sequences

#### Email Sequences
- Multi-step email campaigns
- Delay configuration (days between emails)
- Stop conditions (reply, bounce, unsubscribe)
- Manual vs automatic sending

#### Sequence Templates
- Pre-built sequence templates
- Custom sequence builder
- Clone and modify sequences

### P1 - Multi-Channel

#### LinkedIn Integration
- LinkedIn message steps in sequences
- Connection request + message flows
- InMail fallback options
- LinkedIn activity triggers

#### Twitter/X Integration
- Follow + engage sequences
- DM automation (where allowed)
- Social warming before cold outreach

#### Channel Orchestration
- Cross-channel sequence logic
- "If no email reply, try LinkedIn" rules
- Channel preference learning

### P2 - Advanced Orchestration

#### AI-Driven Sequencing
- Dynamic next-step selection
- Response-based branching
- Optimal channel selection per prospect
- Auto-pause for negative signals

---

## 🔗 CRM Integrations

### P0 - Core CRM

#### HubSpot Integration
- Bi-directional contact sync
- Activity logging (emails, calls, meetings)
- Deal stage updates
- Custom field mapping

### P1 - Extended CRM

#### Salesforce Integration
- Full SFDC object support
- Workflow triggers
- Custom object mapping
- Multi-org support

#### Pipedrive Integration
- Contact and deal sync
- Activity timeline
- Pipeline stage mapping

### P2 - Additional Integrations

#### Other CRMs
- Zoho CRM
- Close.io
- Copper
- Microsoft Dynamics

#### Sales Tools
- Outreach.io
- Salesloft
- Apollo
- ZoomInfo enrichment

---

## 📈 Analytics & Optimization

### P0 - Basic Analytics

#### Activity Metrics
- Emails sent/opened/clicked/replied
- LinkedIn messages sent/accepted/replied
- Sequences active/completed/stopped
- Daily/weekly/monthly rollups

#### Pipeline Metrics
- Prospects contacted
- Meetings booked
- Opportunities created
- Pipeline value influenced

### P1 - Advanced Analytics

#### A/B Testing
- Subject line testing
- Message body testing
- Send time testing
- Statistical significance calculation
- Auto-winner selection

#### Performance Dashboards
- Rep performance comparison
- Sequence performance
- Channel performance
- Signal type performance

### P2 - Predictive Analytics

#### Revenue Attribution
- Multi-touch attribution
- Signal-to-revenue correlation
- ROI by signal type
- Forecasting based on pipeline

#### Optimization Recommendations
- AI-suggested improvements
- Benchmark vs top performers
- Automated optimization actions

---

## 🧩 Chrome Extension

### P0 - Core Extension

#### LinkedIn Helper
- One-click prospect capture
- Signal overlay on profiles
- Quick message generation
- Add to sequence button

#### Email Helper
- Gmail/Outlook integration
- Template insertion
- Tracking pixel injection
- CRM logging

### P1 - Enhanced Extension

#### Research Assistant
- Company info sidebar
- Recent signals display
- Similar prospects suggestions
- Talking points generation

#### Activity Capture
- Auto-log LinkedIn activity
- Email send tracking
- Call logging prompts

### P2 - Advanced Extension

#### AI Co-Pilot
- Real-time message suggestions
- Response drafting
- Objection handling in-context
- Meeting prep summaries

---

## 🔐 Platform & Infrastructure

### P0 - Core Platform

#### User Management
- Email/password authentication
- Google OAuth
- Team/organization structure
- Role-based permissions (Admin, Manager, Rep)

#### Data Management
- Prospect import (CSV, CRM)
- Data deduplication
- GDPR compliance tools
- Data export

### P1 - Enterprise Features

#### SSO & Security
- SAML SSO
- SCIM provisioning
- Audit logging
- IP allowlisting

#### Team Features
- Territory management
- Lead routing rules
- Team templates and sequences
- Manager dashboards

### P2 - Scale Features

#### API & Extensibility
- Public REST API
- Webhooks for events
- Custom integrations
- White-label options

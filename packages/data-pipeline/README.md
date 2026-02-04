# Data Pipeline

Signal ingestion and processing pipeline.

## Overview

The data pipeline is responsible for:
1. **Ingesting** signals from various sources
2. **Processing** and normalizing signal data
3. **Enriching** signals with additional context
4. **Scoring** signal strength and relevance
5. **Matching** signals to prospects and companies

## Architecture

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Sources   │ →  │  Ingester   │ →  │  Processor  │
│             │    │             │    │             │
│ • LinkedIn  │    │ • Fetch     │    │ • Normalize │
│ • Crunchbase│    │ • Validate  │    │ • Enrich    │
│ • BuiltWith │    │ • Queue     │    │ • Score     │
└─────────────┘    └─────────────┘    └─────────────┘
                                            │
                                            ▼
                   ┌─────────────┐    ┌─────────────┐
                   │   Storage   │ ←  │   Matcher   │
                   │             │    │             │
                   │ • PostgreSQL│    │ • Company   │
                   │ • ClickHouse│    │ • Prospect  │
                   └─────────────┘    └─────────────┘
```

## Signal Sources

| Source | Signals | Update Frequency |
|--------|---------|------------------|
| LinkedIn Jobs | Job postings, hiring signals | Hourly |
| Crunchbase | Funding, acquisitions | Daily |
| BuiltWith | Tech stack changes | Weekly |
| LinkedIn Profiles | Role changes | Daily |
| News APIs | Company mentions | Real-time |

## Getting Started

```bash
# Run signal worker
go run cmd/signal-worker/main.go

# Run specific source
go run cmd/signal-worker/main.go --source=linkedin-jobs

# Backfill historical data
go run cmd/signal-worker/main.go --backfill --days=30
```

## Configuration

```yaml
sources:
  linkedin_jobs:
    enabled: true
    schedule: "0 * * * *"  # Every hour
    rate_limit: 100/minute
  
  crunchbase:
    enabled: true
    schedule: "0 6 * * *"  # Daily at 6 AM
    api_key: ${CRUNCHBASE_API_KEY}
  
  builtwith:
    enabled: true
    schedule: "0 0 * * 0"  # Weekly on Sunday
    api_key: ${BUILTWITH_API_KEY}
```

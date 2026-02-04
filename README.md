# Intent Sales AI

**AI-powered intent-based sales outreach platform**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 🎯 Vision

Intent Sales AI transforms how sales teams identify and engage prospects by detecting **buying intent signals** before competitors do. We combine real-time signal detection with AI-powered personalization to help SDRs and sales teams reach the right prospects with the right message at the right time.

## 🚀 The Problem

Sales teams waste 70% of their time on prospects who aren't ready to buy:
- Cold outreach has <2% response rates
- Manual research takes 30+ minutes per prospect
- Intent signals are scattered across dozens of sources
- Generic messaging fails to resonate

## 💡 Our Solution

Intent Sales AI automatically:
1. **Detects buying signals** — Job postings, tech stack changes, funding rounds, hiring surges
2. **Scores prospects** — AI-powered scoring based on signal strength and fit
3. **Generates personalized outreach** — Context-aware emails and LinkedIn messages
4. **Orchestrates multi-channel sequences** — Email, LinkedIn, Twitter in coordinated campaigns
5. **Learns and optimizes** — A/B testing and analytics to improve over time

## 👥 Target Audience

- **SDRs** — Spend less time researching, more time selling
- **Account Executives** — Engage warm prospects with perfect timing
- **Sales Leaders** — Scale personalized outreach without scaling headcount
- **Revenue Operations** — Unified analytics and CRM integration

## ✨ Value Proposition

| Before Intent Sales AI | After Intent Sales AI |
|------------------------|----------------------|
| 2% cold email response rate | 15-25% warm response rate |
| 30 min research per prospect | Instant signal-based context |
| Generic "checking in" emails | Hyper-personalized messaging |
| Guessing who's ready to buy | Data-driven prospect scoring |

## 📦 Repository Structure

```
intent-sales-ai/
├── packages/
│   ├── frontend/          # React dashboard & UI
│   ├── backend/           # Go API & core services
│   ├── data-pipeline/     # Signal ingestion & processing
│   └── chrome-extension/  # LinkedIn/email helper
├── docs/
│   ├── FEATURES.md        # Detailed feature specifications
│   ├── ARCHITECTURE.md    # System design & tech stack
│   └── ROADMAP.md         # Development milestones
└── README.md
```

## 🛠 Tech Stack

- **Backend:** Go (high performance, concurrency)
- **Frontend:** React + TypeScript
- **Database:** PostgreSQL (transactional), ClickHouse (analytics)
- **Cache:** Redis
- **AI:** OpenAI GPT-4 / Claude for message generation

## 📚 Documentation

- [Features & Priorities](docs/FEATURES.md)
- [Architecture & Design](docs/ARCHITECTURE.md)
- [Product Roadmap](docs/ROADMAP.md)

## 🚦 Getting Started

```bash
# Clone the repository
git clone https://github.com/luvvano/intent-sales-ai.git
cd intent-sales-ai

# See individual package READMEs for setup instructions
```

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

**Built with ❤️ for sales teams who believe in selling smarter, not harder.**

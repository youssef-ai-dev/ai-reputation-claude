<p align="center">
  <img src="assets/banner.svg" alt="AI Reputation Manager for Claude Code" width="900"/>
</p>

<p align="center">
  <strong>AI Reputation Manager for Claude Code.</strong> Analyze online reviews, score brand sentiment, benchmark against competitors,<br/>
  generate review responses, create crisis playbooks, and produce PDF reputation reports — 14 skills, 5 parallel agents.
</p>

<p align="center">
  Your online reputation is your most valuable asset. This tool audits it in 60 seconds.
</p>

---

## Why This Matters

| Metric | Value |
|--------|-------|
| Consumers who read online reviews | 98% |
| Revenue increase per 1-star improvement | 5–9% |
| Businesses that never respond to reviews | 75% |
| Customers lost from a single bad review | 22% |
| Cost of professional reputation management | $1,000–$10,000/month |
| Time to audit with this tool | Under 60 seconds |

---

## Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/zubair-trabzada/ai-reputation-claude/main/install.sh | bash
```

That's it. One command installs all 14 skills, 5 agents, and the PDF generation scripts.

---

## Manual Install

```bash
git clone https://github.com/zubair-trabzada/ai-reputation-claude.git
cd ai-reputation-claude
chmod +x install.sh
./install.sh
```

---

## All 14 Commands

### Reputation Audit
| Command | What It Does |
|---------|-------------|
| `/reputation <business>` | **Flagship** — Full reputation audit with 5 parallel agents. Returns a Reputation Score (0-100), sentiment breakdown, competitor benchmarking, and prioritized action plan. |
| `/reputation reviews <business>` | Deep review analysis across Google, Yelp, Trustpilot, BBB, and other platforms. Categorizes themes and patterns. |
| `/reputation sentiment <business>` | Sentiment scoring with emotional breakdown — trust, frustration, satisfaction, loyalty. Tracks trends over time. |
| `/reputation competitors <business>` | Benchmarks reputation against top 3-5 competitors. Compares ratings, review volume, sentiment, and response rates. |
| `/reputation response <business>` | Analyzes current response patterns and generates an optimal response strategy framework. |
| `/reputation recommendations <business>` | Synthesizes all data into a prioritized action plan — quick wins, 30-day goals, and 90-day strategy. |

### Review Management
| Command | What It Does |
|---------|-------------|
| `/reputation respond <review>` | Generates a professional, empathetic response to a specific customer review. |
| `/reputation templates <type>` | Library of review response templates — positive, negative, neutral, complaint resolution, and thank-you responses. |
| `/reputation crisis <situation>` | Crisis response playbook generator — viral complaints, PR incidents, review bombing, and social media blowups. |
| `/reputation monitor <business>` | Monitoring checklist and alert setup guide for ongoing reputation tracking across all platforms. |

### Reporting & Analysis
| Command | What It Does |
|---------|-------------|
| `/reputation trends <business>` | Review trend analysis — tracks rating changes, review volume, and sentiment shifts over time. |
| `/reputation platforms <business>` | Platform-by-platform breakdown — where the business is strongest and weakest. |
| `/reputation keywords <business>` | Keyword and theme extraction from reviews — what customers mention most. |
| `/reputation report-pdf` | Professional PDF reputation report with score gauges, sentiment charts, and prioritized actions. |

---

## The Flagship: `/reputation <business>`

The most powerful command. Run it on any business and get:

1. **Reputation Score** (0-100) with letter grade (A+ through F)
2. **Review Analysis** — ratings and themes across all platforms
3. **Sentiment Breakdown** — positive/negative/neutral ratios with emotional drivers
4. **Competitor Benchmarking** — side-by-side comparison with top competitors
5. **Response Assessment** — current response rate and quality evaluation
6. **Action Plan** — quick wins, 30-day improvements, and 90-day strategy
7. **Crisis Prevention** — proactive checklist to protect reputation
8. **Next Steps** — actionable checklist with priorities

### How It Works

```
/reputation Acme Corp
```

5 AI agents launch in parallel:

| Agent | Role | Weight |
|-------|------|--------|
| Review Analyst | Collects and analyzes reviews across all platforms | 25% |
| Sentiment Scorer | Calculates sentiment scores and emotional drivers | 20% |
| Competitor Benchmarker | Compares reputation against top competitors | 20% |
| Response Strategist | Generates optimal response strategies | 15% |
| Action Recommender | Produces prioritized improvement plan | 20% |

Results are aggregated into a unified report with a single Reputation Score.

---

## Command Reference

| Command | Description |
|---------|-------------|
| `/reputation <business>` | Full reputation audit (5 parallel agents) |
| `/reputation reviews <business>` | Deep review analysis across platforms |
| `/reputation sentiment <business>` | Sentiment scoring with trend analysis |
| `/reputation competitors <business>` | Competitor reputation benchmarking |
| `/reputation response <business>` | Review response strategy generator |
| `/reputation recommendations <business>` | Prioritized action plan |
| `/reputation respond <review>` | Reply to a specific review |
| `/reputation templates <type>` | Response templates library |
| `/reputation crisis <situation>` | Crisis response playbook |
| `/reputation monitor <business>` | Monitoring & alert setup |
| `/reputation trends <business>` | Review trend analysis |
| `/reputation platforms <business>` | Platform-by-platform breakdown |
| `/reputation keywords <business>` | Keyword & theme extraction |
| `/reputation report-pdf` | Professional PDF report |

---

## Use Cases

### For Local Businesses
- Audit your online reputation across Google, Yelp, and industry platforms
- Identify what customers love and what needs fixing
- Generate professional responses to every review
- Benchmark against local competitors

### For Agencies & Consultants
- Offer reputation audits as a paid service ($500-$2,000 per audit)
- Generate professional PDF reports for clients
- Create ongoing monitoring and response retainers
- Scale review management across multiple clients

### For E-Commerce Brands
- Track product review sentiment across marketplaces
- Identify recurring product issues from review themes
- Generate responses to negative product reviews
- Monitor competitor product ratings

### For AI Automation Agencies
- Add reputation management to your service offering
- Pair with the AI Marketing Suite and AI Sales Team
- Deliver monthly reputation reports to clients
- Build reputation monitoring dashboards

---

## Project Structure

```
ai-reputation-claude/
├── reputation/
│   └── SKILL.md                         # Main orchestrator (command router)
├── skills/
│   ├── reputation-audit/SKILL.md        # Full reputation audit (5 agents)
│   ├── reputation-reviews/SKILL.md      # Deep review analysis
│   ├── reputation-sentiment/SKILL.md    # Sentiment scoring
│   ├── reputation-competitors/SKILL.md  # Competitor benchmarking
│   ├── reputation-response/SKILL.md     # Response strategy generator
│   ├── reputation-recommendations/SKILL.md # Action plan generator
│   ├── reputation-respond/SKILL.md      # Single review response
│   ├── reputation-templates/SKILL.md    # Response templates library
│   ├── reputation-crisis/SKILL.md       # Crisis playbook generator
│   ├── reputation-monitor/SKILL.md      # Monitoring setup guide
│   ├── reputation-trends/SKILL.md       # Trend analysis
│   ├── reputation-platforms/SKILL.md    # Platform breakdown
│   ├── reputation-keywords/SKILL.md     # Keyword extraction
│   └── reputation-report-pdf/SKILL.md   # PDF report generator
├── agents/
│   ├── reputation-reviews.md            # Review analysis agent
│   ├── reputation-sentiment.md          # Sentiment scoring agent
│   ├── reputation-competitors.md        # Competitor benchmarking agent
│   ├── reputation-response.md           # Response strategy agent
│   └── reputation-recommendations.md    # Action recommendations agent
├── scripts/
│   └── generate_reputation_pdf.py       # PDF generation (ReportLab)
├── install.sh                           # One-line installer
├── uninstall.sh                         # Clean uninstaller
└── README.md
```

---

## Requirements

- **Claude Code** (with an active Anthropic API key)
- **Python 3.8+** (for PDF generation only)
- **reportlab** — `pip3 install reportlab` (for PDF generation only)

---

## Uninstall

```bash
curl -fsSL https://raw.githubusercontent.com/zubair-trabzada/ai-reputation-claude/main/uninstall.sh | bash
```

Or run locally:

```bash
./uninstall.sh
```

---

## Disclaimer

This tool is for educational and informational purposes only. Reputation analysis is based on publicly available data which may be incomplete or outdated. Always verify findings independently. This is **not** a substitute for professional reputation management services.

---

<p align="center">
  <strong>Part of the Claude Code Skills Series</strong><br>
  <a href="https://github.com/zubair-trabzada/ai-marketing-claude">AI Marketing Suite</a> ·
  <a href="https://github.com/zubair-trabzada/ai-sales-team-claude">AI Sales Team</a> ·
  <a href="https://github.com/zubair-trabzada/ai-legal-claude">AI Legal Assistant</a> ·
  <strong>AI Reputation Manager</strong>
</p>

<p align="center">
  <a href="https://www.skool.com/aiworkshop">Learn How to Sell Claude Code Services to Real Businesses</a>
</p>

<p align="center">
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"/></a>
</p>

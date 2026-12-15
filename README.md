![Banner](assets/banner.png)

# Hélio Gil

**Marketing Analytics · Data Analytics · Growth & CRO · Lifecycle/CRM** — 15+ years building businesses, now building the data & AI systems behind the decision.

B.A. in Advertising · MBA in Data Science & AI (TripleTen, 2026) · Brasília, Brazil (UTC−3, overlaps with US hours) · English: fluent

![Python](https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=38BDF8)
![SQL](https://img.shields.io/badge/SQL-0F172A?style=flat-square&logo=sqlite&logoColor=38BDF8)
![FastAPI](https://img.shields.io/badge/FastAPI-0F172A?style=flat-square&logo=fastapi&logoColor=38BDF8)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0F172A?style=flat-square&logo=scikitlearn&logoColor=38BDF8)
![Streamlit](https://img.shields.io/badge/Streamlit-0F172A?style=flat-square&logo=streamlit&logoColor=38BDF8)
![AI Agents & MCP](https://img.shields.io/badge/AI%20Agents%20%26%20MCP-0F172A?style=flat-square&logoColor=38BDF8)

I've run the business side (founded and managed companies for over a decade) and now I work where marketing meets data:
which leads to call first, which test to run next, and what a conversion point is worth in money.

```mermaid
flowchart LR
    Core["Business Decision & ROI"] --> ML["Predictive Modeling · risco-incendio-municipio"]
    Core --> Infra["Growth, CRO, Publishing & MCP · venture-saas-core"]
    Core --> Prod["Live Data & SEO Product · Rei do FPS"]
    Core --> SDR["AI Lead Scoring · demand-scanner-showcase"]

    click ML "https://github.com/heliogil/risco-incendio-municipio"
    click Infra "https://github.com/heliogil/venture-saas-core"
    click Prod "https://reidofps.com.br"
    click SDR "https://github.com/heliogil/demand-scanner-showcase"
```

---

## Featured work

### 🔥 Wildfire risk by municipality and day — [repo](https://github.com/heliogil/risco-incendio-municipio)
*MBA final project, approved · Python, scikit-learn, SHAP · data from INPE, MapBiomas and INMET*

Predicts fire risk (Low / Medium / High) for each municipality and day, using only information available the day before.

- Logistic regression on 8.2M fire hotspots plus land cover and weather.
- **Beats the "today = yesterday" baseline:** macro F1 0.571 vs 0.549, and High-alert precision 57.6 vs 49.2 per 100 alerts. Estimated cost in the test period: R$420.1M vs R$434.8M.
- Delivered explainability (SHAP), bias tests, hyperparameter tuning and an A/B test plan.
- Declared the goal it did not reach: High-risk days warned, 51.2 vs the 60 target per 100.

### ⚙️ Domain-neutral SaaS, Content & Agent Ops infrastructure — [repo](https://github.com/heliogil/venture-saas-core)
*Python 3.12, SQLite WAL, httpx · 100% offline test suite (`pytest` + `MockTransport`)*

Reusable, domain-agnostic backend building blocks extracted from production systems:

- **Server-side CRO engine:** deterministic UTM message-match priority combined with a Thompson Sampling multi-armed bandit, bot filtering, and atomic SQLite counters.
- **Idempotent Conversions API client:** pre-flight `event_id` reservation in SQLite before HTTP dispatch (preventing duplicate conversion events on concurrent webhooks), SHA-256 PII normalization, and persisted retry queue.
- **Automated content & publishing pipeline:** deterministic copy/compliance linting, human-in-the-loop approval gate, and idempotent scheduled publishing.
- **MCP-style agent operations:** tool registry for operational AI agents with boolean-only integration health checks (zero raw secret exposure), approval-gated writes, and audit logging.
- **Transactional state machine:** explicit lifecycle transitions backed by SQLite `SAVEPOINT`s and an append-only audit log.

### 🖥️ Rei do FPS — [reidofps.com.br](https://reidofps.com.br)
*Product I designed and launched · SEO + affiliate model · [repo](https://github.com/heliogil/fpsreal)*

Brazil's PC-build comparator ranked by **cost per FPS** instead of specs.

- Positioning and brand (name, mascot, "we estimate FPS, we never fake it" as a trust promise).
- Data product: catalog of real parts, 600+ FPS estimates with confidence bands, compatibility rules, affiliate click tracking.
- Built so content comes from the data (price anomalies → posts), which is the growth loop.

### 🔎 Intent-signal lead scoring — [showcase](https://github.com/heliogil/demand-scanner-showcase)
Scans 8 public sources for buying signals, scores each lead 1–10 on fit, budget and urgency, and drafts the first message for a human to approve.
The SDR workflow, automated up to the point where judgment matters.

### 📊 Marketing data projects (MBA)
Business questions, each answered in money or a decision:

| Question | Method |
|---|---|
| Which games should a store push in next year's campaign? | Market & platform analysis, hypothesis tests |
| Which bank clients are about to churn? | Imbalanced classification, F1/AUC |
| Which phone plan should we recommend to each user? | Classification on usage behavior |
| Which region gives the best return with the lowest loss risk? | Bootstrap profit & risk |
| Do weather and day of week change taxi demand? | SQL + hypothesis testing |
| Live dashboard of used-car listings | Streamlit · [app](https://tripleten-4evz.onrender.com/) · [repo](https://github.com/heliogil/used-car-listings-dashboard) |

---

## How I work

- **Money, not metrics.** Every model ends in "what this saves or earns", not just AUC.
- **Test before you scale.** Kill criteria written before the first experiment ([how I run experiments](https://github.com/heliogil/venture-studio-os)).
- **AI as the team.** I direct AI agents to build, analyze and produce content — I read, review and decide.

**Toolkit:** SQL · Python (pandas, scikit-learn, SHAP, FastAPI) · A/B testing & Thompson Sampling · Plotly/Streamlit · funnel & cohort analysis · automated content pipelines · MCP tooling for AI agents

---

📫 heliogil@gmail.com

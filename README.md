# Hi, I'm Yin Shan Low 👋

Data & AI engineering with a Power Platform delivery background, exploring where classical
analytics, GenAI and quantitative research meet. Every project below runs locally, every claim
is tested, and every number is honest about where it came from.

> 🎯 **The theme that connects my work:** don't just build the demo. Show the validation, the
> limitations, and the path to something real.

---

## 🎓 Final-year project

### 🏠 [RuMampu](https://github.com/yinshanlow/RuMampu) · [live app](https://rumampu-frontend.vercel.app/)

Housing-affordability app for Malaysians with irregular income, built by a team of five for
FIT5120 at Monash University (2026). It records real monthly income and spending, stress-tests a
home purchase, and shows where a price sits against NAPIC sales data.

I was **frontend lead** and owned four epics: the Ask Ruma AI assistant and receipt scanning,
voice quick entry, the saving plan with its village game, and the house-price map with an ML
price-range model. The [fork's README](https://github.com/yinshanlow/RuMampu#readme) opens with
my full role.

`Expo React Native` `TypeScript` `Django` `PostgreSQL` `Groq LLM` `Playwright`

---

## 📦 Projects

| Project | What it is | Stack |
|---|---|---|
| 🛒 [**sg-data-ai-demo**](https://github.com/yinshanlow/sg-data-ai-demo) | Customer-intelligence PoC for a fictional e-commerce retailer: synthetic data → PySpark ETL → churn-risk ML model → live Streamlit dashboard | Python, PySpark, scikit-learn, Streamlit |
| 🤖 [**genai-power-platform-agent**](https://github.com/yinshanlow/genai-power-platform-agent) | RAG assistant that answers HR/IT policy questions from company documents, with citations, honest "I don't know" fallbacks, an eval harness, and a documented Power Automate / Copilot Studio integration path | Python, Claude API, FAISS, Power Platform |
| 🧭 [**ops-copilot-agent**](https://github.com/yinshanlow/ops-copilot-agent) | Multi-agent orchestrator that routes live questions between the two projects above using real Claude tool-use: one front door, many backends | Python, Claude tool-use API |
| 📈 [**quant-finance-toolkit**](https://github.com/yinshanlow/quant-finance-toolkit) | Six-part quant library: options pricing (closed-form, trees, MC, PDE), stochastic vol & jumps, fixed income, portfolio risk & VaR, AI-augmented research, and a C++ pricing kernel via pybind11 | Python, NumPy, XGBoost, SHAP, C++ |
| 🧪 [**quant-research-lab**](https://github.com/yinshanlow/quant-research-lab) | Falsification-first strategy research: pre-registration, walk-forward validation, block bootstrap, permutation tests. **Verdict: the ML signal was not promoted**, and that honest negative result is the point · [live dashboard](https://yinshanlow-quant-research-lab.streamlit.app) | Python, XGBoost, Streamlit |
| 🔬 [**model-validation-framework**](https://github.com/yinshanlow/model-validation-framework) | Validates quantitative models against pinned, vendored reference implementations | Python |
| 🚆 [**sampai-rail**](https://github.com/yinshanlow/sampai-rail) | Klang Valley public-transport app for commuters: group-based carpooling, multimodal journey planner, live bus tracking, community rail status. Every number carries a provenance badge | Next.js, TypeScript, GTFS open data |

---

## 🗺️ How they connect

```mermaid
flowchart LR
    subgraph "Enterprise Data & AI"
        SG[sg-data-ai-demo<br/>analytics + churn ML] --> OPS[ops-copilot-agent<br/>orchestrator]
        GEN[genai-power-platform-agent<br/>policy RAG] --> OPS
    end
    subgraph "Quantitative finance"
        QFT[quant-finance-toolkit<br/>pricing · risk · AI research] <-->|cross-validated| QRL[quant-research-lab<br/>pre-registered hypothesis test]
        QFT -.->|models validated by| MVF[model-validation-framework]
    end
    subgraph "Product"
        RUM[RuMampu<br/>final-year team product]
        SAM[sampai-rail<br/>transport prototype]
    end
```

- **ops-copilot-agent** routes a churn question to sg-data-ai-demo's scored data and a
  leave-policy question to genai-power-platform-agent's RAG service, decided live by Claude
  tool-use. Clone the three side by side to run it.
- **quant-research-lab** tests whether an ML signal beats a momentum baseline from
  quant-finance-toolkit, and **model-validation-framework** validates that toolkit at a pinned
  commit.
- **RuMampu** and **sampai-rail** are product work: real open data, real UX decisions, and
  acceptance tests.

---

## 🧭 Where to start

- **A real team product:** [RuMampu](https://github.com/yinshanlow/RuMampu), live on Vercel, in
  three languages, acceptance-tested epic by epic.
- **Enterprise AI:** [genai-power-platform-agent](https://github.com/yinshanlow/genai-power-platform-agent),
  covering RAG design, evaluation, and the path from prototype to a Teams/Copilot rollout.
- **Quant:** [quant-finance-toolkit](https://github.com/yinshanlow/quant-finance-toolkit), six
  modules that each state their assumptions and show where they break.
- **Research rigor:** the [quant-research-lab dashboard](https://yinshanlow-quant-research-lab.streamlit.app),
  a pre-registered experiment whose honest answer was *no*.

---

## 📜 Earlier work

- [options-pricing-toolkit](https://github.com/yinshanlow/options-pricing-toolkit): Black-Scholes,
  Greeks, Monte Carlo validation and a real SPY volatility smile. Grew into quant-finance-toolkit.
- [quant-momentum-backtester](https://github.com/yinshanlow/quant-momentum-backtester): a
  from-scratch backtester focused on honest walk-forward evaluation. Grew into quant-research-lab.

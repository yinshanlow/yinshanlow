# Hi, I'm Yin Shan Low 👋

### AI & Data Engineer · LLM applications · RAG & agents · Machine learning · Data pipelines

I build AI systems that are honest about what they know: RAG assistants that cite their sources
and refuse to guess, agents that use Claude tool-use to route questions across real backends, ML
models benchmarked against simple baselines, and the data pipelines underneath them. My
background in Power Platform delivery means I always ask how an AI feature actually reaches
people in a real organisation, not just whether the demo works.

`Python` `Claude API` `RAG` `Agents & tool-use` `LLM evaluation` `scikit-learn` `XGBoost`
`PySpark` `FastAPI` `Streamlit` `TypeScript` `React Native` `Django` `Power Platform`

> 🎯 **How I work:** don't just build the demo. Show the evaluation, the limitations, and the path
> to something real.

---

## 🎓 Final-year project

### 🏠 [RuMampu](https://github.com/yinshanlow/RuMampu) · [▶ live app](https://rumampu-frontend.vercel.app/)

An AI-assisted housing-affordability app for Malaysians with irregular income, built by a team of
five for FIT5120 at Monash University (2026). It learns from a user's real monthly income and
spending, stress-tests a home purchase, and shows where a price sits against real sales data.
**I was frontend lead and owned the AI assistant, voice entry, saving-plan and house-price epics.**

`Expo React Native` `TypeScript` `Django` `PostgreSQL` `Groq LLM` `ML price model` `Playwright`

<p>
<img src="https://raw.githubusercontent.com/yinshanlow/RuMampu/main/docs/showcase/stress-test-result.png" width="200" alt="Stress test result">
<img src="https://raw.githubusercontent.com/yinshanlow/RuMampu/main/docs/showcase/ask-ruma.png" width="200" alt="Ask Ruma AI assistant">
<img src="https://raw.githubusercontent.com/yinshanlow/RuMampu/main/docs/showcase/where-my-price-fits.png" width="200" alt="Where my price fits">
</p>

<details>
<summary><b>More about RuMampu and my role</b></summary>

<br>

- **Ask Ruma, the AI assistant:** an LLM chat (Groq) that answers questions about the user's own
  finances. The app sends its on-screen labels with every message, so replies use the user's
  language and the app's own terms.
- **Receipt scanning:** photograph a receipt, the AI reads it, the user reviews before saving.
- **Voice quick entry:** say a sentence like "spent 12 ringgit on lunch" and it becomes income,
  expense or bill entries that the user confirms before anything is saved.
- **"Where my price fits":** an ML price-range model served through three Django endpoints, on a
  street map with district outlines for all 16 Malaysian states built from DOSM boundaries.
- **Saving plan and village game:** a target spread over a chosen horizon, with a village that
  grows as the user saves.
- **Also:** the full UI rebuild in English, Malay and Chinese, a guided tour, and Playwright
  acceptance tests with a screenshot for every acceptance criterion.

99 of the project's 334 commits. The [repo README](https://github.com/yinshanlow/RuMampu#readme)
opens with my full role, and every teammate's work stays credited in the history.

</details>

---

## 🤖 AI & LLM projects

### 🧪 [text2sql-post-training](https://github.com/yinshanlow/text2sql-post-training) · *in progress*

LLM post-training on a 1.5B open model for text-to-SQL: LoRA supervised fine-tuning, then DPO on
the model's own right and wrong queries, scored by running every query on real databases.

`Python` `Hugging Face TRL` `PEFT / LoRA` `DPO` `MLX` `SQLite`

<details>
<summary><b>More details</b></summary>

<br>

- **Starting point:** the base model gets **56.9%** of Spider dev questions right.
- **Where it fails:** most queries that crash reference a column that does not exist, and
  most of those are table-alias mix-ups, a pattern error fine-tuning should fix.
- **Evaluation fixed in advance:** every decision is made on dev, and the test set is opened
  once at the end, with paired bootstrap confidence intervals between models.
- **Scorer you can trust:** read-only, time-limited execution; gold queries score 100% against
  themselves; Spider's official difficulty labels reproduced exactly; 21 tests.

</details>

### 🧭 [ops-copilot-agent](https://github.com/yinshanlow/ops-copilot-agent)

A multi-agent "ops copilot": one front door where Claude tool-use decides, live, whether a
question goes to the analytics tools or the HR/IT policy assistant.

`Python` `Claude tool-use` `FastAPI` `Streamlit` `Power Automate`

<details>
<summary><b>More details</b></summary>

<br>

- **Four typed tools, not open text-to-SQL:** churn risk per customer, country KPIs, churn
  drivers, and policy questions. Fixed functions avoid letting an LLM write arbitrary queries.
- **Full tool-call trace** shown with every answer, so you can see why it routed where it did.
- **Honest fallback** when no tool fits: "outside what this copilot covers".
- **Runs without an API key** through a rule-based router, and calls the policy assistant over
  HTTP, the same way a production service would.
- Orchestrates the two projects below: sg-data-ai-demo and genai-power-platform-agent.

</details>

### 🤖 [genai-power-platform-agent](https://github.com/yinshanlow/genai-power-platform-agent)

A RAG assistant that answers HR/IT policy questions from company documents, with citations and a
grounding gate that says "I don't know" instead of guessing.

`Python` `Claude API` `RAG` `Chroma` `sentence-transformers` `FastAPI` `Power Platform`

<details>
<summary><b>More details</b></summary>

<br>

- **Pipeline:** section-aware chunking, local embeddings (all-MiniLM-L6-v2), Chroma vector
  store, top-k retrieval, then Claude with a grounded system prompt.
- **Grounding gate** between retrieval and generation: if the match is not confident, it
  refuses instead of hallucinating.
- **Evaluation harness** with 20 hand-written questions:

  | Metric | Result |
  |---|---|
  | Retrieval accuracy | 100% (18/18) |
  | Grounding accuracy | 100% (18/18) |
  | Correct refusals (out of scope) | 100% (2/2) |
  | Hallucination flags | 0 |

- **Enterprise path:** a FastAPI `/ask` service and a documented Power Automate / Copilot Studio
  flow for reaching employees through Teams.

</details>

---

## 📊 Data & machine learning

### 🛒 [sg-data-ai-demo](https://github.com/yinshanlow/sg-data-ai-demo)

A customer-intelligence proof of concept: synthetic e-commerce data, a PySpark ETL, a churn-risk
model and a live dashboard.

`Python` `PySpark` `pandas` `scikit-learn` `Streamlit`

<details>
<summary><b>More details</b></summary>

<br>

- **Scenario:** a fictional retailer across Singapore, Malaysia, Indonesia and Thailand wants
  to know which customers are about to churn and where revenue is concentrated.
- **Two ETL paths with the same output:** a pandas quick start that runs in seconds, and a
  PySpark job written the way a Databricks team would expect it.
- **Churn model:** Random Forest on RFM features, **74.5% accuracy, 0.78 ROC-AUC**.
- **Dashboard:** Streamlit, built to present live to business and technical audiences.

</details>

### 🧪 [quant-research-lab](https://github.com/yinshanlow/quant-research-lab) · [▶ live dashboard](https://yinshanlow-quant-research-lab.streamlit.app)

Does an XGBoost signal beat a simple momentum rule? A pre-registered test whose honest answer was
**no**.

`Python` `XGBoost` `Statistics` `Streamlit`

<details>
<summary><b>More details</b></summary>

<br>

- **Pre-registered:** universe, factors, hyperparameter grid and pass/fail gates were frozen in
  git before any real price data entered the repo.
- **30 US large-caps, 2008 to 2026**, with a locked out-of-sample window of 66 months.
- **Result:** ML Sharpe −0.09 vs. baseline +0.03. The signal failed 3 of 4 gates, so it was not
  promoted.
- **Why the "no" is trustworthy:** a label-permutation test shows the pipeline isn't leaking
  information, so this is a real negative result, not a broken backtest.
- Block-bootstrap confidence intervals and multiple-testing correction throughout.

</details>

### 🔬 [model-validation-framework](https://github.com/yinshanlow/model-validation-framework)

Independent validation of three models, including an ML return signal, written up as the
reports a bank's model-risk team would produce.

`Python` `Model risk` `ML validation`

<details>
<summary><b>More details</b></summary>

<br>

- **Three validations:** a Value-at-Risk suite, a Black-Scholes-Merton pricer, and a machine
  learning return signal.
- **Verdicts:** two approved with conditions; the ML signal **not approved**.
- **23 findings, none of them coding errors:** every one is in an assumption, a design or an
  inference, and the reports say so plainly.
- Models are pinned to exact commits and the framework checks that what it validated is what
  it claims.

</details>

### 📈 [quant-finance-toolkit](https://github.com/yinshanlow/quant-finance-toolkit)

A six-part quant library: options pricing, stochastic volatility, fixed income, portfolio risk,
AI-augmented research, and a C++ pricing kernel.

`Python` `NumPy` `XGBoost` `SHAP` `LLM/RAG` `C++` `pybind11`

<details>
<summary><b>More details</b></summary>

<br>

- **AI-augmented research:** an ML signal honestly benchmarked against a baseline, SHAP
  interpretability, and an LLM research assistant reusing the RAG pattern.
- **Pricing:** closed-form, binomial trees, Monte Carlo with variance reduction, PDE, exotics.
- **Advanced models:** Heston stochastic volatility and Merton jump-diffusion.
- **Risk:** Markowitz optimisation, VaR (three methods) with backtesting, CVaR, stress tests.
- **Fixed income:** bond pricing, yield curve bootstrapping, Vasicek model.
- **Performance:** a multi-threaded C++ Monte Carlo kernel, benchmarked against NumPy.

</details>

---

## 🚆 Product prototype

### 🚆 [sampai-rail](https://github.com/yinshanlow/sampai-rail)

A Klang Valley public-transport app for working adults: group carpooling, a journey planner, live
bus tracking and community rail status, with every number labelled by where it came from.

`Next.js` `TypeScript` `GTFS open data` `DBSCAN` `LLM triage`

<details>
<summary><b>More details</b></summary>

<br>

- **AI features:** DBSCAN clustering of commuter reports to detect disruptions, LLM triage of
  free-text reports in Malay, English and Manglish (with an offline fallback), and a network
  graph that estimates which trips a disruption strands.
- **Carpool matching:** constrained optimisation, deliberately not ML, compared against a
  simple first-come baseline.
- **Provenance badges** on every number: `OFFICIAL`, `COMMUNITY`, `DERIVED` or `SEEDED`.
- **Real open data** from data.gov.my; no API keys needed to run it.

</details>

---

<details>
<summary><b>🗺️ How the projects connect</b></summary>

<br>

```mermaid
flowchart LR
    subgraph "AI & LLM"
        GEN[genai-power-platform-agent<br/>policy RAG] --> OPS[ops-copilot-agent<br/>agent orchestrator]
        SG[sg-data-ai-demo<br/>churn ML] --> OPS
    end
    subgraph "ML research & validation"
        QFT[quant-finance-toolkit] <-->|retested properly| QRL[quant-research-lab]
        QFT -.->|validated by| MVF[model-validation-framework]
    end
    subgraph "Products"
        RUM[RuMampu<br/>final-year project]
        SAM[sampai-rail]
    end
```

</details>

<details>
<summary><b>📜 Earlier work</b></summary>

<br>

- [options-pricing-toolkit](https://github.com/yinshanlow/options-pricing-toolkit): Black-Scholes,
  Greeks, Monte Carlo validation and a real SPY volatility smile. Grew into quant-finance-toolkit.
- [quant-momentum-backtester](https://github.com/yinshanlow/quant-momentum-backtester): a
  from-scratch backtester focused on honest walk-forward evaluation. Grew into quant-research-lab.

</details>

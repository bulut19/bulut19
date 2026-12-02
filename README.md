# Hey there, I'm Melisa 👋

I'm a **Business Analytics & AI** graduate student at UT Austin's McCombs School of Business, with a B.S. in Business Analytics and Information Management from Purdue University.

💡 I enjoy finding practical ways to use data, whether that means building a model, creating a dashboard, or **turning an idea into a practical solution**.

📂 This portfolio includes **13 projects** spanning AI agents, cloud pipelines, dashboards, regression and classification models, NLP, deep learning, and optimization.

🌱 Right now, I'm building **AI agents**. My latest one works like a business analyst, from stakeholder interview to finished dashboard, and a supplier risk monitor built on a knowledge graph is next.

🔗 Let's connect on [LinkedIn](https://www.linkedin.com/in/mbulut19).

## Projects

| Project | Description | Tech Stack |
|---|---|---|
| [Analyst Agent](https://github.com/bulut19/analyst-agent) | AI agent that turns a plain-English request into an audited dashboard: it interviews the stakeholder, audits the data, agrees on metric definitions, and writes checked SQL. Caught 40/40 planted data errors and answered 25/25 test questions correctly. Includes a [live app](https://analyst-agent-melisa.streamlit.app/). | Python, Claude API, BigQuery, Streamlit |
| [Hidden Demand: Stockout-Aware Forecasting](https://github.com/bulut19/stockout-aware-forecasting) | Recovers the grocery demand that empty shelves hide across 50,000 products, then tests what it is worth. Correcting for missed demand cut forecast error 14 to 20% and the cost of lost sales plus spoilage by 14%, with zero-shot foundation models beating every trained model. Includes a [project blog](https://bulut19.github.io/stockout-aware-forecasting/). | Python, PyTorch, LightGBM, Chronos-2, TimesFM |
| [Wildfire Alert System](https://github.com/bulut19/wildfire-alert-system) | Lambda-architecture cloud pipeline combining 24 years of historical wildfire records with live weather data to predict fire severity and acreage. | Google Cloud (BigQuery ML, Pub/Sub, Cloud Functions), Looker Studio |
| [Airbnb Revenue Estimator](https://github.com/bulut19/airbnb-revenue-estimator) | Gradient boosting model predicting Austin Airbnb listing revenue from property specs, location, and price. Includes a [live interactive demo](https://austin-airbnb-revenue-estimator.melisa-data.workers.dev/#try). | Python (HistGradientBoostingRegressor) |
| [Super Bowl Ad Scorecard](https://github.com/bulut19/super-bowl-ad-scorecard) | Scores 2025 Super Bowl ads on likability, brand recall, and message fit from 10,547 YouTube comments, revealing ads that were liked but forgotten. | Python, NLP, Hugging Face Transformers |
| [Edmunds Car Forum Competitive Analysis](https://github.com/bulut19/edmunds-car-forum-analysis) | Hybrid NLP and LLM competitive intelligence study of the entry-level luxury car market, built from 6,000 unstructured forum posts. | Python, NLP, LLM (gpt-4o-mini) |
| [Deep Learning Asset Pricing](https://github.com/bulut19/deep-learning-asset-pricing) | Deep learning investigation into which stocks' returns are most reliably predictable, and how that changes with loss function and feature choices. | Python, Deep Learning |
| [CVaR Portfolio Optimization](https://github.com/bulut19/cvar-portfolio-optimization) | Linear programming model that builds a minimum tail-risk S&P 500 portfolio and tests it out of sample against the index. | Python, Gurobi, yfinance |
| [Supply Chain Network Analysis](https://github.com/bulut19/supply-chain-network-analysis) | Models multi-echelon inventory systems as graphs, optimizing replenishment flow and stress-testing network resilience, plus an original sneaker-brand case study. | Python, NetworkX |
| [AB Celebrity Talent Pricing Model](https://github.com/bulut19/ab_celebrity_talent_pricing_model) | Regression-based fair market value model for celebrity endorsement deals, delivered as a negotiation-ready Excel calculator. 1st place case competition. | Excel, Python (stepwise OLS) |
| [Cadillac F1: Strategic Benchmarks](https://github.com/bulut19/cadillac-f1-strategic-benchmarks) | Tableau analysis of 68 years of F1 data benchmarking a realistic debut season for a new constructor, using Cadillac's 2026 entry as the case study. | Tableau, Python |
| [Real-Time Flight Tracking Pipeline](https://github.com/bulut19/real-time-flight-tracking) | End-to-end GCP pipeline progressing from historical batch analysis to true real-time streaming flight delay predictions. | Google Cloud (BigQuery ML, Pub/Sub), OpenSky API |
| [Flight Diversion Prediction](https://github.com/bulut19/flight-diversion-prediction) | BigQuery ML classifier for flight diversions, built around a cost-optimized decision threshold rather than default accuracy. | BigQuery ML |
| [Citi Bike NYC Analysis](https://github.com/bulut19/citibike-nyc-analysis) | Exploratory analysis of 58.9M Citi Bike trips using BigQuery, SQL, and Python to surface operational recommendations. | BigQuery, SQL, Python |
| [Ballroom Comp App](https://github.com/bulut19/ballroom_comp_app) | Companion app for college ballroom competitors: registration, cross-school partner matching, live heat schedules with delay prediction, round-by-round results, and multi-season progress tracking. Includes a [live app](https://mbballroomcomp.streamlit.app/). | Python, Streamlit, SQLite, Plotly |

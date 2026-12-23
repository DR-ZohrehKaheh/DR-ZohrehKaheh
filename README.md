# Dr. Zohreh Kaheh

**Machine learning · Bayesian computation · Operations research**  
Helsinki, Finland

[Research website](https://dr-zohrehkaheh.github.io/) · [Projects](https://dr-zohrehkaheh.github.io/research.html) · [Research software](https://dr-zohrehkaheh.github.io/software.html) · [Publications](https://dr-zohrehkaheh.github.io/publications.html) · [Teaching](https://dr-zohrehkaheh.github.io/teaching.html) · [ORCID](https://orcid.org/0000-0002-8518-8545)

I study how uncertainty affects decisions in supply chains and energy systems. My work combines forecasting, statistical modelling and optimisation. I hold a PhD in Industrial Engineering and have taught university courses and supervised student research.

## Applied data science and optimisation

### [Supply Chain Decision Lab](https://github.com/DR-ZohrehKaheh/supply-chain-decision-lab)

How much should a manufacturer order when demand and deliveries are uncertain? This Python and Streamlit project compares four purchasing policies using stochastic optimisation and Monte Carlo simulation. The dashboard shows how the budget and risk preference affect cost and shortages.

Across 5,000 independent, simulated stress scenarios, the policy that accounts for tail risk met **93.4%** of weekly demand on average. The policy that minimised expected cost met **91.5%**. Each scenario represents one week at a fictional manufacturer. The checks include 56 automated tests and 120 comparisons with a second mathematical formulation.

[Results](https://github.com/DR-ZohrehKaheh/supply-chain-decision-lab/blob/main/results/RESULTS.md) · [Methods](https://github.com/DR-ZohrehKaheh/supply-chain-decision-lab/blob/main/docs/METHODS.md) · [Verification](https://github.com/DR-ZohrehKaheh/supply-chain-decision-lab/blob/main/docs/VALIDATION.md) · [DOI](https://doi.org/10.5281/zenodo.25575270) · [Citation](https://github.com/DR-ZohrehKaheh/supply-chain-decision-lab/blob/main/CITATION.cff)

### [Marketplace SQL Analytics](https://github.com/DR-ZohrehKaheh/marketplace-sql-analytics)

Nine SQLite queries measure customer segments, category sales and seller concentration in historical Olist data. A separate Python implementation checks each query against the underlying tables. The test suite runs 36 tests on both Ubuntu and Windows.

[Verification](https://github.com/DR-ZohrehKaheh/marketplace-sql-analytics/blob/main/docs/VALIDATION.md) · [DOI](https://doi.org/10.5281/zenodo.23435889) · [Citation](https://github.com/DR-ZohrehKaheh/marketplace-sql-analytics/blob/main/CITATION.cff)

### [E-commerce Delivery Risk Ranking](https://github.com/DR-ZohrehKaheh/ai-delivery-risk-intelligence)

I used XGBoost to rank orders by the risk of late delivery. The Streamlit dashboard scores individual orders and batches. On 12,507 historical Olist orders with confirmed delivery, 8.71% of orders in the highest-scoring tenth arrived late, compared with 4.81% overall. Calibration varied over time, so the scores are useful for comparing orders within this sample and cannot establish the probability of delay for a new order.

[Release v0.1.0](https://github.com/DR-ZohrehKaheh/ai-delivery-risk-intelligence/releases/tag/v0.1.0) · [DOI](https://doi.org/10.5281/zenodo.23324488) · [Citation](https://github.com/DR-ZohrehKaheh/ai-delivery-risk-intelligence/blob/main/CITATION.cff)

## Research with student collaborators

I taught the methods, supervised the initial implementations and contributed to further software development and validation. Each repository documents the contributions.

| Project | Student collaborator | Research focus | Archive |
| --- | --- | --- | --- |
| [Short-term load forecasting](https://github.com/DR-ZohrehKaheh/load-forecasting-benchmark) | Lei Xing | Benchmarking tree and neural models with chronological validation | [DOI](https://doi.org/10.5281/zenodo.23335492) · [Citation](https://github.com/DR-ZohrehKaheh/load-forecasting-benchmark/blob/main/CITATION.cff) |
| [Supply-chain anomaly ranking](https://github.com/DR-ZohrehKaheh/supply-chain-risk-modelling) | Yuyang Zhang | Comparing temporal, graph and hypergraph models in PyTorch | [DOI](https://doi.org/10.5281/zenodo.23312621) · [Citation](https://github.com/DR-ZohrehKaheh/supply-chain-risk-modelling/blob/main/CITATION.cff) |
| [Classification validation and scoring](https://github.com/DR-ZohrehKaheh/classification-validation) | Ruihan Sun | Comparing spatial and temporal holdouts for wildfire labels and testing calibrated batch scores | [DOI](https://doi.org/10.5281/zenodo.23312435) · [Citation](https://github.com/DR-ZohrehKaheh/classification-validation/blob/main/CITATION.cff) |
| [Bayesian spatial modelling](https://github.com/DR-ZohrehKaheh/bayesian-spatial-modelling) | Jingxuan Hu | Checking birth–death MCMC traces across six simulated spatial datasets | [DOI](https://doi.org/10.5281/zenodo.23312496) · [Citation](https://github.com/DR-ZohrehKaheh/bayesian-spatial-modelling/blob/main/CITATION.cff) |

## Citation and reuse

Use the repository’s citation metadata for the archived software version. For later revisions, include the commit identifier. Related research papers have separate citations. Each repository explains its reuse terms. For technical questions, open an issue in the relevant repository.

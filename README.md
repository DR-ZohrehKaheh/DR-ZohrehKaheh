# Dr Zohreh Kaheh

**Applied Data Science & Operations Research** · Helsinki, Finland

[Applied projects](https://dr-zohrehkaheh.github.io/software.html) · [Download CV (PDF)](https://dr-zohrehkaheh.github.io/assets/Zohreh-Kaheh-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/dr-zohreh-kaheh/) · [Website](https://dr-zohrehkaheh.github.io/)

I build forecasting and optimisation models for supply chains and energy systems. I hold a PhD in Industrial Engineering and have conducted postdoctoral research in Edinburgh and Vaasa.

**Tools** · Python, SQL, SciPy, scikit-learn, XGBoost, PyTorch and Streamlit

## Selected applied projects

### [Supply Chain Decision Lab](https://github.com/DR-ZohrehKaheh/supply-chain-decision-lab)

I built a Python and Streamlit tool to compare four procurement policies. In 5,000 simulated stress scenarios, the risk-aware plan met **93.36% of demand** on average versus **91.51%** for the plan minimising expected cost. It cost 1.94% more on average in the baseline simulation and 4.30% less under stress.

[![Weekly costs for two purchasing plans under baseline and stress conditions](https://raw.githubusercontent.com/DR-ZohrehKaheh/supply-chain-decision-lab/main/results/procurement-comparison.svg)](https://dr-zohrehkaheh.github.io/procurement.html)

[Compare four plans](https://dr-zohrehkaheh.github.io/procurement.html) · [Results](https://github.com/DR-ZohrehKaheh/supply-chain-decision-lab/blob/main/results/RESULTS.md) · [Methods](https://github.com/DR-ZohrehKaheh/supply-chain-decision-lab/blob/main/docs/METHODS.md) · [Verification](https://github.com/DR-ZohrehKaheh/supply-chain-decision-lab/blob/main/docs/VALIDATION.md) · [DOI](https://doi.org/10.5281/zenodo.25575270) · [Citation](https://github.com/DR-ZohrehKaheh/supply-chain-decision-lab/blob/main/CITATION.cff)

### [E-commerce Delivery Risk Ranking](https://github.com/DR-ZohrehKaheh/ai-delivery-risk-intelligence)

I built an XGBoost and Streamlit workflow to prioritise delivery reviews. In a historical test of 12,507 orders with confirmed delivery dates, the top 10% by model score contained **18.1% of all late deliveries**. Calibration varied over time, so I use the scores for ranking.

[Dashboard example](https://github.com/DR-ZohrehKaheh/ai-delivery-risk-intelligence/blob/main/docs/README.md) · [Release v0.1.0](https://github.com/DR-ZohrehKaheh/ai-delivery-risk-intelligence/releases/tag/v0.1.0) · [DOI](https://doi.org/10.5281/zenodo.23324488) · [Citation](https://github.com/DR-ZohrehKaheh/ai-delivery-risk-intelligence/blob/main/CITATION.cff)

### [Marketplace SQL Analytics](https://github.com/DR-ZohrehKaheh/marketplace-sql-analytics)

I developed nine SQLite reports on customer segments, category sales and seller concentration. I independently checked their outputs in Python against **99,441 historical orders** and 112,650 order items. The linked report uses separate synthetic data.

[Explore seller concentration](https://dr-zohrehkaheh.github.io/sellers.html) · [Seller report](https://github.com/DR-ZohrehKaheh/marketplace-sql-analytics/blob/main/docs/SELLER_REPORT.md) · [Verification](https://github.com/DR-ZohrehKaheh/marketplace-sql-analytics/blob/main/docs/VALIDATION.md) · [DOI](https://doi.org/10.5281/zenodo.23435889) · [Citation](https://github.com/DR-ZohrehKaheh/marketplace-sql-analytics/blob/main/CITATION.cff)

## Research with student collaborators

I supervised eight undergraduate projects across two academic years and led quantitative modules for cohorts of over 100 students. For the four projects below, I taught the methods, supervised the initial implementations and contributed to further software development and validation. Each repository documents the contributions.

| Project | Student collaborator | Research focus | Archive |
| --- | --- | --- | --- |
| [Short-term load forecasting](https://github.com/DR-ZohrehKaheh/load-forecasting-benchmark) | Lei Xing | Benchmarking tree and neural models with chronological validation | [DOI](https://doi.org/10.5281/zenodo.23335492) · [Citation](https://github.com/DR-ZohrehKaheh/load-forecasting-benchmark/blob/main/CITATION.cff) |
| [Supply-chain anomaly ranking](https://github.com/DR-ZohrehKaheh/supply-chain-risk-modelling) | Yuyang Zhang | Comparing temporal, graph and hypergraph models in PyTorch | [DOI](https://doi.org/10.5281/zenodo.23312621) · [Citation](https://github.com/DR-ZohrehKaheh/supply-chain-risk-modelling/blob/main/CITATION.cff) |
| [Classification validation and scoring](https://github.com/DR-ZohrehKaheh/classification-validation) | Ruihan Sun | Comparing spatial and temporal holdouts for wildfire labels and testing calibrated batch scores | [DOI](https://doi.org/10.5281/zenodo.23312435) · [Citation](https://github.com/DR-ZohrehKaheh/classification-validation/blob/main/CITATION.cff) |
| [Bayesian spatial modelling](https://github.com/DR-ZohrehKaheh/bayesian-spatial-modelling) | Jingxuan Hu | Checking birth–death MCMC traces across six simulated spatial datasets | [DOI](https://doi.org/10.5281/zenodo.23312496) · [Citation](https://github.com/DR-ZohrehKaheh/bayesian-spatial-modelling/blob/main/CITATION.cff) |

[Research & grants](https://dr-zohrehkaheh.github.io/research.html) · [Teaching](https://dr-zohrehkaheh.github.io/teaching.html) · [Publications](https://dr-zohrehkaheh.github.io/publications.html) · [ORCID](https://orcid.org/0000-0002-8518-8545)

## Citation and reuse

Use the repository’s citation metadata for the archived software version. For later revisions, include the commit identifier. Related research papers have separate citations. Each repository explains its reuse terms. For technical questions, open an issue in the relevant repository.

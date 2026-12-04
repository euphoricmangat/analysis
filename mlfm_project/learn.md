# Learn.md — Machine Learning Crash Path for These Projects

**Audience:** You are new (or nearly new) to ML and need enough understanding to pick, build, demo, and explain one of the five Machine Learning for Marketers projects.

**How to use this file:** It runs **in parallel** with the project briefs. Read the matching section here while you work through a sub-domain file.

| If you are building… | Project brief | Learn section below |
|----------------------|---------------|---------------------|
| Index / choose one | [sub-domain.md](sub-domain.md) | Foundations first |
| Churn | [customer-churn-prediction.md](customer-churn-prediction.md) | §3 Churn |
| Segmentation | [customer-segmentation.md](customer-segmentation.md) | §4 Segmentation |
| Recommendations | [recommendation-system.md](recommendation-system.md) | §5 Recommendations |
| Market basket | [market-basket-analysis.md](market-basket-analysis.md) | §6 Market basket |
| ROI | [roi-prediction.md](roi-prediction.md) | §7 ROI |

---

## 0. Suggested 10-day learning path

```mermaid
flowchart LR
  d1[Days1to2_Foundations] --> d2[Days3to4_PythonPandas]
  d2 --> d3[Days5to6_CoreMLForYourPick]
  d3 --> d4[Days7to8_EvaluateExplain]
  d4 --> d5[Days9to10_DemoAndReport]
```

| Days | Focus | Outcome |
|------|--------|---------|
| 1–2 | What ML is; supervised vs unsupervised; train/test | You can explain your project type in one minute |
| 3–4 | Python basics + Pandas + simple charts | You can load a CSV and describe columns |
| 5–6 | The algorithm family for **your** chosen project | You can train a first model / mine first rules |
| 7–8 | Metrics + explainability / pitfalls | You can say if the model is “good enough” and why |
| 9–10 | Website story + written report language | You can demo without drowning in jargon |

Do **not** try to master all five projects deeply. Learn foundations once, then go deep on **one**.

---

## 1. Absolute foundations (do this first)

### Concepts you must understand

| Term | Plain meaning | Why it matters here |
|------|---------------|---------------------|
| **Dataset** | Table of rows (examples) and columns (features) | Every project starts with a CSV-like table |
| **Feature** | Input column the model uses | Tenure, spend, channel, etc. |
| **Label / target** | The answer column for supervised learning | Churn Yes/No; campaign revenue |
| **Supervised learning** | Learn from examples that already have answers | Churn, ROI |
| **Unsupervised learning** | Find structure without answer labels | Segmentation, market basket (pattern mining) |
| **Train / test split** | Learn on one part; check honesty on unseen part | Stops you from fooling yourself |
| **Overfitting** | Model memorizes training data; fails on new data | Common beginner trap |
| **Baseline** | Simple comparison model | Proves your fancy model is worth it |

### Mental model

```mermaid
flowchart TB
  question[MarketingQuestion] --> data[GetCleanData]
  data --> type{DoWeHaveLabels}
  type -->|Yes| supervised[SupervisedModel]
  type -->|No| unsupervised[UnsupervisedOrRules]
  supervised --> check[EvaluateOnHoldout]
  unsupervised --> check2[ValidateWithBusinessSensePlusMetrics]
  check --> action[MarketingAction]
  check2 --> action
```

### Beginner-friendly courses / playlists

| Resource | Type | Why use it |
|----------|------|------------|
| [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) | Free course | Short, visual, industry vocabulary |
| [Kaggle Learn — Intro to ML](https://www.kaggle.com/learn/intro-to-machine-learning) | Free micro-course | Hands-on notebooks; decision trees early |
| [Kaggle Learn — Pandas](https://www.kaggle.com/learn/pandas) | Free micro-course | You will live in tables |
| [Kaggle Learn — Data Visualization](https://www.kaggle.com/learn/data-visualization) | Free micro-course | Charts for demos and reports |
| [statquest.org](https://statquest.org/) / StatQuest YouTube | Videos | Best plain-English ML intuition |
| [Machine Learning for Marketers (Coursera)](https://www.coursera.org/learn/machine-learning-marketing) | Course (your annexure) | Aligns with assignment language |

### Tools stack (keep it simple)

| Tool | Role |
|------|------|
| **Python 3** | Language |
| **Jupyter / VS Code notebooks** | Experiment + explain |
| **Pandas** | Tables |
| **scikit-learn** | CART, K-Means, PCA, regression, metrics |
| **matplotlib / seaborn / plotly** | Charts for website/report |
| **mlxtend** (optional) | Apriori / association rules |
| **Streamlit or Gradio** (optional) | Fast demo website without heavy frontend |

Install starter (when ready):

```bash
pip install pandas scikit-learn matplotlib seaborn jupyter
# optional later:
pip install mlxtend streamlit plotly
```

---

## 2. Shared skills across all five projects

### A. Data hygiene (everyone)

Learn: missing values, data types, duplicates, categorical encoding, scaling.

| Resource | Link |
|----------|------|
| Kaggle — Data Cleaning | https://www.kaggle.com/learn/data-cleaning |
| scikit-learn preprocessing guide | https://scikit-learn.org/stable/modules/preprocessing.html |

### B. “Don’t leak the future”

If you use information that would not be known at prediction time, your score looks amazing and your project is wrong. Example: using “total lifetime cancellations after today” to predict churn.

### C. How to talk like a marketer + analyst

Practice these sentences:
- “Here is the business question.”
- “Here is the data we used and its limits.”
- “Here is what the model predicts.”
- “Here is how accurate it is, and what that means for budget.”
- “Here is the marketing action we recommend.”

### D. Ethics / privacy basics

Do not put real personal data on a public GitHub repo. Prefer public Kaggle/UCI sets or anonymized synthetic data. Say this explicitly in your report.

---

## 3. Learn track — Customer Churn Prediction

**Pair with:** [customer-churn-prediction.md](customer-churn-prediction.md)

### Mini glossary

| Term | Meaning |
|------|---------|
| **Classification** | Predict a category (Churn / Not churn) |
| **CART / decision tree** | Flowchart of if–then rules |
| **Probability score** | Chance of churn, e.g. 0.82 |
| **Precision** | Of customers we flagged as churners, how many really were |
| **Recall** | Of real churners, how many we caught |
| **F1** | Balance of precision and recall |
| **ROC-AUC** | Overall ranking quality of scores (1.0 perfect, 0.5 random) |
| **Class imbalance** | Far fewer churners than non-churners |

### What to study (order)

1. Classification intuition (StatQuest: decision trees, ROC)  
2. Train/test + confusion matrix  
3. scikit-learn `DecisionTreeClassifier`  
4. Feature importance + reading a shallow tree  
5. Marketing: cost of false positives vs false negatives  

### Resources

| Resource | Link | Use for |
|----------|------|---------|
| StatQuest — Decision Trees | https://www.youtube.com/watch?v=_L9gyaFAVHc | Intuition |
| StatQuest — ROC and AUC | https://www.youtube.com/watch?v=4jRBRDbJemM | Metrics |
| scikit-learn Decision Trees | https://scikit-learn.org/stable/modules/tree.html | Implementation |
| IBM Telco Churn (Kaggle search) | Search “Telco Customer Churn” on Kaggle | Dataset + notebooks |
| Google ML Crash Course — Classification | https://developers.google.com/machine-learning/crash-course/classification | Foundations |

### Practice checkpoint

You are ready for the project when you can:
- Train a shallow tree on Telco churn  
- Report Precision/Recall/AUC on a test set  
- Explain **one** customer’s risk using a tree path in plain English  

---

## 4. Learn track — Customer Segmentation

**Pair with:** [customer-segmentation.md](customer-segmentation.md)

### Mini glossary

| Term | Meaning |
|------|---------|
| **Clustering** | Group similar rows without labels |
| **K-Means** | Creates K groups by closeness to centers |
| **Hierarchical clustering** | Builds a tree of merges (dendrogram) |
| **PCA** | Compresses many numeric features into fewer axes for viz/noise reduction |
| **RFM** | Recency, Frequency, Monetary — classic marketing features |
| **Silhouette score** | Rough quality of cluster separation |
| **Elbow method** | Plot of error vs K to pick a sensible K |

### What to study (order)

1. Why scaling matters before K-Means  
2. K-Means + choosing K  
3. PCA as a visualization aid (not magic)  
4. Turning clusters into personas marketers can use  

### Resources

| Resource | Link | Use for |
|----------|------|---------|
| StatQuest — K-Means | https://www.youtube.com/watch?v=4b5d3muPQmA | Intuition |
| StatQuest — PCA | https://www.youtube.com/watch?v=FgakZw6K1QQ | Intuition |
| scikit-learn Clustering | https://scikit-learn.org/stable/modules/clustering.html | Docs |
| Kaggle — Mall Customer Segmentation | Search on Kaggle | Tiny starter dataset |
| Google Analytics / RFM explainers | Search “RFM analysis marketing” | Business framing |

### Practice checkpoint

You can:
- Build RFM features  
- Run K-Means for K=3..6 and justify your K  
- Name each cluster with a persona + one offer  

---

## 5. Learn track — Recommendation System

**Pair with:** [recommendation-system.md](recommendation-system.md)

### Mini glossary

| Term | Meaning |
|------|---------|
| **User–item matrix** | Rows = users, columns = items, cells = rating/purchase |
| **Collaborative filtering** | “People like you liked X” |
| **Content-based** | Recommend using item attributes (optional later) |
| **Cold start** | New user/item with almost no history |
| **Sparsity** | Most user–item pairs are empty |
| **Precision@K** | In top K suggestions, how many were relevant |
| **Popularity bias** | System keeps recommending bestsellers |

### What to study (order)

1. Explicit vs implicit feedback  
2. Item-based collaborative filtering intuition  
3. Offline metrics @K  
4. Business rules after the model (stock, margin)  

### Resources

| Resource | Link | Use for |
|----------|------|---------|
| Google Developers — Recommendations | https://developers.google.com/machine-learning/recommendation | Clear overview |
| Surprise library docs (optional) | https://surpriselib.com/ | Classic CF experiments |
| MovieLens datasets | https://grouplens.org/datasets/movielens/ | Standard practice data |
| Kaggle Learn notebooks on recommenders | Search Kaggle “collaborative filtering” | Worked examples |

### Practice checkpoint

You can:
- Build a tiny user–item matrix  
- Produce Top-5 for one user  
- Explain cold start and one metric@K in your report  

---

## 6. Learn track — Market Basket Analysis

**Pair with:** [market-basket-analysis.md](market-basket-analysis.md)

### Mini glossary

| Term | Meaning |
|------|---------|
| **Transaction / basket** | One receipt / order’s set of items |
| **Support** | How often the itemset appears |
| **Confidence** | How often B appears when A appears |
| **Lift** | Whether A and B appear together more than by chance (>1 is interesting) |
| **Apriori / FP-Growth** | Algorithms that find frequent itemsets efficiently |
| **Association rule** | If A → then B |

### Critical beginner warning

**Association ≠ causation.** Diapers and beer may co-occur; that does not prove diapers cause beer buying. Say this in every report/demo.

### What to study (order)

1. Support / confidence / lift with a tiny handmade example  
2. Apriori intuition  
3. Filter rules marketers can act on  
4. Bundle / layout storytelling  

### Resources

| Resource | Link | Use for |
|----------|------|---------|
| mlxtend association rules docs | https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/association_rules/ | Hands-on Python |
| UCI Online Retail dataset | Search “Online Retail UCI” | Real baskets |
| Any short “Market Basket Analysis explained” article/video | Prefer ones that define lift carefully | Intuition |

### Practice checkpoint

You can:
- Compute support/confidence/lift on a 5-basket toy example by hand  
- Run Apriori on Online Retail sample  
- Propose 3 bundles with marketing rationale  

---

## 7. Learn track — ROI Prediction

**Pair with:** [roi-prediction.md](roi-prediction.md)

### Mini glossary

| Term | Meaning |
|------|---------|
| **Regression** | Predict a number (revenue, ROI) |
| **Linear regression** | Straight-line relationship baseline |
| **MAE / RMSE** | Average prediction error sizes |
| **R²** | How much variance your model explains (handle with care) |
| **Calibration** | Do predicted 2.0x ROI campaigns really average ~2.0x? |
| **Attribution** | Which touchpoints get credit for a conversion (messy in real life) |

### What to study (order)

1. Regression intuition + residual plots  
2. Train/test for numeric targets  
3. CART/regressor as non-linear alternative  
4. Marketing reality: delayed conversions, multi-channel noise  

### Resources

| Resource | Link | Use for |
|----------|------|---------|
| StatQuest — Linear Regression | https://www.youtube.com/watch?v=nk2CQITeP7I | Intuition |
| scikit-learn Linear Models | https://scikit-learn.org/stable/modules/linear_model.html | Docs |
| Google ML Crash Course — Linear regression | https://developers.google.com/machine-learning/crash-course/linear-regression | Foundations |
| Kaggle marketing campaign datasets | Search “marketing campaign” / “advertising” | Practice tables |

### Practice checkpoint

You can:
- Fit a simple regression predicting revenue from spend + channel  
- Report MAE on a holdout set  
- Explain why attribution makes ROI labels noisy  

---

## 8. Demo website learning (all projects)

You do **not** need a full React app for a strong assignment demo.

| Path | When to choose | Resource |
|------|----------------|----------|
| **Streamlit** | Fastest Python dashboard | https://docs.streamlit.io/ |
| **Gradio** | Quick model UI | https://www.gradio.app/ |
| **Static HTML + Chart.js** | If you already know web basics | Chart.js docs |
| **Notebook → screenshots** | Minimum viable if time-boxed | Export key plots into report |

Minimum demo quality bar:
1. Business question on home  
2. One interactive exploration view  
3. One “so what for marketing?” view  
4. Methods + limitations visible  

---

## 9. Written report learning

| Skill | Resource |
|-------|----------|
| Structure a methods section | IMRAD / “Introduction–Methods–Results–Discussion” pattern |
| Honest limitations | Read any good Kaggle “solution write-up” and copy the humility tone |
| Figures that teach | One chart = one message; label axes; avoid chart junk |

Report sentence templates:
- “We define churn as …”  
- “We split data chronologically / randomly stratified because …”  
- “On the test set, recall was X, which means …”  
- “A key limitation is …”  
- “Therefore marketing should …”  

---

## 10. Pick-your-project learning load (honest)

| Project | Beginner friendliness | Hardest new idea | Best if you like… |
|---------|----------------------|------------------|-------------------|
| Churn | High | Metrics + imbalance | Clear yes/no stories |
| Segmentation | High | Choosing K + personas | Visual strategy |
| Market basket | Medium–High | Support/confidence/lift | Retail / bundling |
| ROI | Medium | Noisy labels + regression error | Leadership / finance angle |
| Recommendations | Medium–Lower for beginners | Sparsity + @K metrics | Product UX demos |

---

## 11. Weekly self-check questions

1. Can I explain my project to a non-ML friend in 90 seconds?  
2. Can I point to the exact dataset columns I used?  
3. Can I show one metric and interpret it in marketing money/effort terms?  
4. Can I list two limitations without being prompted?  
5. Does my website answer “so what should we do Monday morning?”  

If any answer is no, return to the matching section above before polishing visuals.

---

## 12. Official course anchor

Keep returning to the assignment course so vocabulary matches evaluators’ expectations:

- [Machine Learning for Marketers (Coursera)](https://www.coursera.org/learn/machine-learning-marketing)

Then deepen with Google ML Crash Course + Kaggle Learn + StatQuest as needed for **your one** sub-domain.

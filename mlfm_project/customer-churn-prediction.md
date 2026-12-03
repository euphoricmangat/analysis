# Sub-domain: Customer Churn Prediction Model

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing)  
**Parent index:** [sub-domain.md](sub-domain.md)  
**One-line goal:** Predict who is likely to leave, **explain why** in plain language, and trigger the right retention action.

---

## Problem statement

Predict which customers are most likely to stop using your product/service.

| Field | Detail |
|-------|--------|
| **Skills used** | CART, supervised learning, predictive modeling |
| **Marketing value** | Retention campaigns; reduce customer loss |

---

## What this project is (plain English)

Customers leave. Retention teams often guess who to call and why. This project builds a **supervised classification model** that:

1. Scores each customer’s **chance of churning**.
2. Shows the **reasons** (tree rules / feature drivers) in marketer-friendly language.
3. Maps risk tiers to **retention actions**.
4. Presents everything on a **demo website** plus a **written report**.

**Why explainable?** Marketers will not trust a black box. **CART** gives if–then rules, for example:

> *If tenure &lt; 6 months AND monthly charges &gt; ₹70 AND no tech support → High churn risk.*

```mermaid
flowchart LR
  business[BusinessQuestion] --> data[CustomerData]
  data --> model[ExplainableCART]
  model --> why[PlainLanguageReasons]
  model --> score[ChurnRiskScore]
  score --> action[RetentionCampaign]
  why --> action
  action --> kpi[SavedCustomersAndROI]
```

---

## Pipeline diagram

```mermaid
flowchart LR
  raw[CustomerData] --> clean[CleanAndFeatureEngineer]
  clean --> train[TrainCARTOrClassifier]
  train --> score[ChurnProbabilityScores]
  score --> tiers[RiskTiers]
  tiers --> act[RetentionActions]
  act --> measure[RetentionKPILift]
```

### Risk-to-action map

```mermaid
flowchart TB
  high[HighRiskCustomers] --> a1[PersonalOutreachPlusOffer]
  mid[MediumRiskCustomers] --> a2[EmailNudgePlusLoyaltyPoints]
  low[LowRiskCustomers] --> a3[StandardEngagement]
```

---

## Project objectives

| # | Objective | Success looks like |
|---|-----------|--------------------|
| 1 | Predict churn risk per customer | ROC-AUC and F1 on a held-out test set |
| 2 | Explain each prediction | Top drivers + human-readable CART path |
| 3 | Support marketing decisions | High / Medium / Low tiers with actions |
| 4 | Demo on a website | Dashboard, explorer, campaign simulator |
| 5 | Document thoroughly | Report with methods, results, pros/cons, limits |

### In scope
- Public telco churn dataset (or e-commerce schema)
- Cleaning, features, train/test split
- CART as primary explainable model; optional baselines
- Risk tiers, playbook, KPIs, website + report

### Out of scope
- Real-time production scoring, live CRM, full causal uplift modeling

---

## Dataset

### Primary
**Telco Customer Churn** (IBM / Kaggle) — demographics, tenure, services, charges, churn flag.

### Alternate e-commerce schema
| Column | Meaning |
|--------|---------|
| `customer_id` | Unique customer |
| `tenure_months` | How long they have been a customer |
| `last_order_days` | Recency |
| `order_count_90d` | Frequency |
| `avg_order_value` | Monetary |
| `support_tickets` | Friction signal |
| `discount_usage` | Promo dependence |
| `email_open_rate` | Engagement |
| `churned` | 0 / 1 label |

**Churn definition:** For telco, label is given. For custom data, state clearly (e.g. no purchase/login for 90 days = churned).

---

## Explainable approach

```mermaid
flowchart TB
  subgraph prep [Prepare]
    raw[LoadRawData] --> clean[CleanMissingAndTypes]
    clean --> feats[EngineerFeatures]
    feats --> split[TrainValidTestSplit]
  end

  subgraph model [Model]
    split --> cart[TrainCART]
    split --> base[OptionalBaselines]
    cart --> eval[EvaluateMetrics]
    cart --> explain[ExtractRulesAndImportances]
  end

  subgraph market [MarketingLayer]
    explain --> tiers[AssignRiskTiers]
    eval --> tiers
    tiers --> playbook[RetentionPlaybook]
    playbook --> demo[WebsiteDemo]
    playbook --> report[WrittenReport]
  end
```

1. Clean types and missing values; encode categoricals.
2. Keep interpretable features; optional simple ratios.
3. Stratified train / validation / test split.
4. Handle imbalance with class weights (keeps explainability clearer).
5. Train **depth-limited CART** (e.g. 4–6) so rules stay readable.
6. Evaluate with Precision, Recall, F1, ROC-AUC (not accuracy alone).
7. Explain: tree paths, feature importance, per-customer “why”.
8. Tier scores (e.g. High ≥ 0.70) and attach retention actions.

| Need | How CART helps |
|------|----------------|
| Marketer trust | Readable rules, not only probabilities |
| Campaign design | Drivers become offer triggers |
| Assignment fit | Matches course skill: CART / supervised learning |
| Demo clarity | “Why this customer?” panel is easy to build |

---

## Marketing outcomes and playbook

| Risk tier | Marketing action | KPI to watch |
|-----------|------------------|--------------|
| High | Personal outreach + save offer / contract flexibility | % retained; cost per save |
| Medium | Email / app nudge + loyalty trial | Open/click; churn among nudged |
| Low | Standard nurture; avoid wasteful discounts | Churn stays low; margin protected |

**KPIs:** churn reduction in contacted High-risk cohort; revenue retained vs campaign cost; precision of High-risk list.

---

## Website demo

| Page | Purpose | Explainability hook |
|------|---------|---------------------|
| Home | Problem + achievement cards | One-sentence model promise |
| Dashboard | Risk distribution, top drivers | Feature importance |
| Customer explorer | Score + tier per customer | **Why panel:** CART path |
| Campaign simulator | Tier / budget → expected saves | Ties model to marketing ROI |
| Methods | Non-jargon pipeline | Trust for evaluators |
| Report | Embed / link written report | Completes the umbrella |

```mermaid
flowchart LR
  home[Home] --> dash[Dashboard]
  dash --> explorer[CustomerExplorer]
  explorer --> why[WhyThisScore]
  explorer --> sim[CampaignSimulator]
  home --> methods[Methods]
  home --> report[WrittenReport]
```

**2-minute demo:** Home → Dashboard → one High-risk customer “why” → simulator → report highlights.

---

## Written report outline

1. Introduction — cost of churn; need for prediction + explanation  
2. Problem statement and objectives  
3. Data — source, fields, churn definition, privacy  
4. Methodology — features, CART, baselines, metrics  
5. Explainability — rules and importances  
6. Results — performance and top drivers  
7. Marketing recommendations — tiered playbook  
8. Website demo — screenshots and flow  
9. Advantages and disadvantages  
10. Limitations and future work  
11. Conclusion  

---

## Advantages

- Clear supervised target; public dataset; fast to execute  
- CART rules understandable to non-technical marketers  
- Strong website story: score + reason + action  
- Aligns with course skills (CART, supervised learning)  
- Easy link to retention KPIs  

## Disadvantages

- Deep trees get unreadable (limit max depth)  
- CART may lag ensembles on raw accuracy  
- False positives waste retention budget  
- Telco features may not transfer to every business  
- Explainability ≠ causality  

## Why pick this

Strongest default for **website + written report**: clear problem, public data, interpretable model, measurable retention outcomes.

---

## Deliverables checklist

- [ ] Cleaned dataset + feature dictionary  
- [ ] Trained depth-limited CART + test metrics  
- [ ] Top drivers + sample if–then rules  
- [ ] Risk-tier retention playbook  
- [ ] Website demo (dashboard + Why panel + simulator)  
- [ ] Written report  
- [ ] Short verbal demo script  

## Elevator pitch

> We predict which customers are about to leave using an explainable CART model, show marketers *why* each customer is risky in plain language, and turn those insights into tiered retention campaigns — demonstrated on a website and documented in a full project report.

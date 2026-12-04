# Sub-domain: Customer Churn Prediction Model

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing)  
**Parent index:** [sub-domain.md](sub-domain.md)  
**Learn in parallel:** [learn.md §3](learn.md#3-learn-track--customer-churn-prediction)  
**One-line goal:** Predict who is likely to leave, **explain why** in plain language, and trigger the right retention action.

---

## 1. Problem statement (official)

Predict which customers are most likely to stop using your product/service.

| Field | Detail |
|-------|--------|
| **Skills used** | CART, supervised learning, predictive modeling |
| **Marketing value** | Retention campaigns; reduce customer loss |
| **ML family** | Supervised **classification** (predict a category: churn / stay) |

---

## 2. Beginner briefing — what is going on?

### The business pain
Acquiring a new customer usually costs more than keeping an existing one. If you wait until someone cancels, you are late. Marketers want an early warning list: *who looks restless, and why?*

### The ML idea (no jargon wall)
You already have past customers labeled **Churned** or **Stayed**. That label is the **target**. Other columns (tenure, plan, charges, support tickets) are **features**.

A **decision tree (CART)** learns rules like:

> IF tenure is short AND monthly bill is high AND tech support = No → higher chance of churn.

Those rules are gold for marketers because they are readable campaigns, not mysterious scores.

```mermaid
flowchart LR
  past[PastLabeledCustomers] --> learn[LearnPatterns]
  learn --> score[ScoreCurrentCustomers]
  score --> why[ExplainReasons]
  why --> campaign[RetentionCampaign]
```

### Tiny toy example
Imagine 6 customers:

| Customer | Tenure months | Monthly charges | Tech support | Churned? |
|----------|---------------|-----------------|--------------|----------|
| A | 2 | 85 | No | Yes |
| B | 24 | 40 | Yes | No |
| C | 3 | 90 | No | Yes |
| D | 18 | 70 | Yes | No |
| E | 4 | 80 | No | Yes |
| F | 30 | 55 | Yes | No |

Even by eye: short tenure + high bill + no tech support → churn. CART formalizes that pattern and applies it to thousands of rows.

---

## 3. Concepts you will use (mini glossary)

| Term | Plain English | In this project |
|------|---------------|-----------------|
| Supervised learning | Learn from answers you already know | Churn Yes/No is known historically |
| Classification | Predict a class, not a price | Churn vs Stay |
| Probability | Soft score 0–1 | 0.81 = high risk |
| Confusion matrix | Table of correct/wrong guesses | True churners caught vs missed |
| Precision | When we say “will churn,” how often right | Protects retention budget |
| Recall | Of real churners, how many we catch | Protects against silent loss |
| Class imbalance | Few churners vs many stayers | Accuracy alone can lie |
| Feature importance | Which inputs the tree used most | Campaign design clues |

**Beginner trap:** 95% accuracy sounds great if only 5% churn and the model always predicts “Stay.” Always report Precision/Recall/AUC too.

---

## 4. End-to-end project design

### Objectives

| # | Objective | Success looks like |
|---|-----------|--------------------|
| 1 | Predict churn risk | Test-set ROC-AUC and F1 documented |
| 2 | Explain predictions | Tree path + top drivers in English |
| 3 | Drive marketing action | High/Med/Low tiers with playbook |
| 4 | Demo | Website with Why panel + simulator |
| 5 | Prove understanding | Report that a non-ML reader can follow |

### Scope

**In:** public telco (or similar) data, cleaning, shallow CART (+ simple baseline), tiers, website, report.  
**Out:** live CRM wiring, real-time APIs, full causal uplift modeling.

```mermaid
flowchart TB
  subgraph prep [Prepare]
    raw[LoadRawData] --> clean[CleanMissingAndTypes]
    clean --> feats[EngineerFeatures]
    feats --> split[StratifiedTrainTest]
  end
  subgraph model [Model]
    split --> cart[TrainShallowCART]
    split --> base[LogisticOrDummyBaseline]
    cart --> eval[PrecisionRecallF1AUC]
    cart --> explain[RulesAndImportances]
  end
  subgraph market [Marketing]
    explain --> tiers[RiskTiers]
    eval --> tiers
    tiers --> playbook[RetentionPlaybook]
    playbook --> demo[Website]
    playbook --> report[WrittenReport]
  end
```

---

## 5. Dataset (practical)

### Primary recommendation
**Telco Customer Churn** (IBM / Kaggle)

Typical columns:
- Demographics: gender, senior citizen, partner, dependents  
- Account: tenure, contract, payment method  
- Services: internet, security, tech support, streaming  
- Money: monthly charges, total charges  
- **Target:** `Churn`

### Alternate e-commerce schema
| Column | Meaning | Marketing intuition |
|--------|---------|---------------------|
| `tenure_months` | Relationship length | New customers churn more |
| `last_order_days` | Recency | Silence is a warning |
| `order_count_90d` | Frequency | Dropping activity |
| `avg_order_value` | Monetary | Value at risk |
| `support_tickets` | Friction | Frustration signal |
| `email_open_rate` | Engagement | Ignoring you |
| `churned` | Label | Must define the window |

**Write this sentence in your report:**  
“We define churn as &lt;exact rule&gt;.” Example: *no login and no purchase for 90 days*.

### Where to download / explore
Search Kaggle: **“Telco Customer Churn”**. Also see [learn.md §3](learn.md#3-learn-track--customer-churn-prediction).

---

## 6. Step-by-step approach (assignment-ready)

1. **Explore** — churn rate, missing values, surprising correlations.  
2. **Clean** — fix types (e.g. TotalCharges), encode categoricals.  
3. **Split** — stratified train/test so both sets have similar churn %.  
4. **Baseline** — predict majority class or use logistic regression.  
5. **Train CART** — `max_depth` 4–6 so rules stay human-readable.  
6. **Handle imbalance** — class weights preferred over opaque tricks for explainability.  
7. **Evaluate** — Precision, Recall, F1, ROC-AUC; show confusion matrix.  
8. **Explain** — export tree rules; list top features; pick 3 sample customers.  
9. **Tier** — e.g. High ≥ 0.70, Medium 0.40–0.70, Low &lt; 0.40 (tune with business cost).  
10. **Act** — map tiers to retention actions and estimate cost vs saved revenue.

### Why CART fits marketers

| Need | CART help |
|------|-----------|
| Trust | Readable if–then paths |
| Campaigns | Drivers become offer triggers |
| Course fit | Explicitly listed skill |
| Demo | “Why this customer?” panel |

---

## 7. Marketing outcomes and playbook

```mermaid
flowchart TB
  high[HighRisk] --> h1[PersonalOutreach]
  high --> h2[SaveOfferOrFlexContract]
  mid[MediumRisk] --> m1[EmailNudge]
  mid --> m2[LoyaltyTrial]
  low[LowRisk] --> l1[StandardNurture]
  low --> l2[NoPanicDiscount]
```

| Tier | Action | KPI |
|------|--------|-----|
| High | Call/chat + save offer | % retained; cost per save |
| Medium | Email/app + loyalty trial | CTR; churn among nudged |
| Low | Normal nurture only | Avoid wasting discounts |

**Story KPIs for the report:** churn reduction in contacted High-risk group; revenue retained vs campaign cost; precision of the High-risk list.

---

## 8. Website demo (what “good” looks like)

| Page | What user sees | Teaching moment |
|------|----------------|-----------------|
| Home | Problem + 3 result cards (AUC, recall, est. saves) | Business framing |
| Dashboard | Risk histogram + top drivers | Model summary |
| Customer explorer | One customer score + tier | **Why panel** with rule path |
| Campaign simulator | Budget → expected contacts/saves | Connects ML to money |
| Methods | 6-step pipeline in plain English | Examiner confidence |
| Report | Download/embed write-up | Completes umbrella |

**2-minute live script:** Home → Dashboard → one High-risk “why” → simulator → limitations slide.

---

## 9. Written report outline (expand each with evidence)

1. Introduction — cost of churn  
2. Problem & objectives  
3. Data dictionary, churn definition, ethics  
4. EDA highlights (2–4 charts max)  
5. Methodology — split, CART settings, baseline  
6. Explainability approach  
7. Results — metrics table + confusion matrix + drivers  
8. Marketing recommendations  
9. Website walkthrough screenshots  
10. Advantages / disadvantages  
11. Limitations & future work (A/B test offers, uplift models)  
12. Conclusion  

---

## 10. Advantages / disadvantages / pitfalls

### Advantages
- Clear supervised target + public data  
- Explainable rules for non-technical stakeholders  
- Strong demo narrative  
- Perfect course skill match  

### Disadvantages
- Deep trees become unreadable  
- Shallow CART may lose some accuracy vs ensembles  
- Wrong churn definition wrecks the project  
- False positives burn retention budget  

### Beginner pitfalls
- Reporting only accuracy  
- Leaking future information into features  
- Showing a tree with depth 20 in the demo  
- Promising “we will stop all churn”  

---

## 11. Deliverables checklist

- [ ] Clean dataset + feature dictionary  
- [ ] Baseline + shallow CART  
- [ ] Test metrics + confusion matrix  
- [ ] 5–10 plain-English rules / drivers  
- [ ] Tiered playbook  
- [ ] Website with Why panel  
- [ ] Full written report  
- [ ] Parallel study done via [learn.md §3](learn.md#3-learn-track--customer-churn-prediction)  

## Elevator pitch

> We predict who will leave with an explainable CART model, show marketers *why* in plain language, and turn risk tiers into retention campaigns — on a demo site and in a full report.

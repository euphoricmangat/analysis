# Sub-domain: Recommendation System

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing)  
**Parent index:** [sub-domain.md](sub-domain.md)  
**One-line goal:** Suggest the next best products for each customer to drive upsell, cross-sell, and engagement.

---

## Problem statement

Recommend products to customers based on past behavior and similarity to other customers.

| Field | Detail |
|-------|--------|
| **Skills used** | Collaborative filtering, predictive modeling, regression analysis |
| **Marketing value** | Upselling, cross-selling, customer engagement |

---

## What this project is (plain English)

Shoppers cannot browse everything. This project learns from **who bought / liked what**, finds similar users or items, and surfaces a **Top-N list** on site, app, or email — with a demo website that feels like a real storefront plus a written report on method and lift.

```mermaid
flowchart LR
  interact[PastBehavior] --> cf[CollaborativeFiltering]
  cf --> topn[TopNList]
  topn --> surface[WebEmailApp]
  surface --> kpi[CTRCrossSellRevenue]
```

---

## Pipeline diagram

```mermaid
flowchart LR
  interact[UserItemInteractions] --> matrix[UserItemMatrix]
  matrix --> cf[CollaborativeFiltering]
  cf --> score[PredictedAffinity]
  score --> topn[TopNRecommendations]
  topn --> surface[SiteEmailAppSurfaces]
  surface --> kpi[CTRAddToCartRevenue]
```

### User–item similarity view

```mermaid
flowchart TB
  u1[UserA] --> i1[ProductX]
  u1 --> i2[ProductY]
  u2[UserB] --> i1
  u2 --> i3[ProductZ]
  u3[UserC] --> i2
  u3 --> i3
  i2 --> rec[RecommendProductZToUserA]
```

---

## Dataset

- **Public:** MovieLens (classic CF) or Online Retail / Amazon Reviews subset for products.
- **Alternate schema:** `user_id`, `item_id`, rating or implicit signal (view/purchase), timestamp, category.

---

## Approach

1. Choose explicit ratings vs implicit feedback (purchases/views).
2. Build user–item matrix; filter sparse users/items.
3. User-based or item-based collaborative filtering (cosine / Pearson); optional matrix factorization or simple regression for tougher items.
4. Generate Top-N; evaluate with Precision@K, Recall@K, MAP.
5. Add business rules: in-stock, margin, diversity.
6. Design surfaces: “Recommended for you,” “Customers also bought,” email digests.

---

## Marketing outcomes / KPIs

- CTR on recommendation widgets  
- Attach rate / cross-sell revenue  
- Average items per order  
- Engagement (session length, return visits)  

---

## Website demo

- **Home:** pick a sample user → live “Recommended for you”  
- **Similar users / items:** side-by-side “why recommended”  
- **Catalog browser:** product → “customers also bought”  
- **Metrics:** Precision@5, coverage, popularity-bias note  
- **Campaign view:** email mockup with personalized grid  
- **A/B storyboard:** bestsellers vs personalized (simulated lift)  

```mermaid
flowchart LR
  home[Home] --> widget[RecommendedForYou]
  widget --> why[WhyRecommended]
  home --> catalog[CatalogAlsoBought]
  home --> metrics[MetricsPage]
  home --> report[WrittenReport]
```

---

## Written report outline

1. Introduction — discovery problem and upsell opportunity  
2. Data — interactions, sparsity, time-based split  
3. Methodology — collaborative filtering + evaluation@K  
4. Analysis — example recommendations and failure cases  
5. Results — offline metrics and simulated revenue impact  
6. Recommendations — widget placement and email cadence  
7. Limitations — cold start, popularity bias, privacy  
8. Conclusion — path to hybrid content + CF models  

---

## Advantages

- Tangible demo (“show products for this user”)  
- Clear link to upsell/cross-sell revenue  
- Recognized ML-for-marketing technique  
- Easy to narrate with concrete product examples  

## Disadvantages

- Sparse data and cold-start users/items  
- Offline metrics may not match real CTR  
- Popularity bias in naive CF  
- Catalog UI takes more front-end work  

## Why pick this

Best if you want a **product-facing website demo**. Keep the report honest about evaluation and cold start.

---

## Deliverables checklist

- [ ] Interaction matrix + train/test split  
- [ ] CF model + Precision@K / Recall@K  
- [ ] Sample Top-N with “why” explanations  
- [ ] Website demo (widget + catalog + metrics)  
- [ ] Written report  

## Elevator pitch

> We recommend products with collaborative filtering, explain why each suggestion appears, and show upsell impact on a storefront-style demo site backed by a full methods-and-results report.

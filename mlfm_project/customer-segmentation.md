# Sub-domain: Customer Segmentation

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing)  
**Parent index:** [sub-domain.md](sub-domain.md)  
**One-line goal:** Group customers into meaningful segments and turn each segment into a personalized offer plan.

---

## Problem statement

Group customers into meaningful segments based on demographics, purchase history, or browsing behavior.

| Field | Detail |
|-------|--------|
| **Skills used** | Clustering (K-Means, Hierarchical), dimensionality reduction (PCA) |
| **Marketing value** | Personalized offers, better ad targeting, optimized campaigns |

---

## What this project is (plain English)

Mass messaging treats everyone the same. This project finds **natural groups** of customers, names them as marketing personas, and assigns a clear offer/channel mix to each group — shown on a visual website and documented in a written report.

```mermaid
flowchart LR
  data[CustomerBehavior] --> pca[PCA]
  pca --> cluster[KMeansSegments]
  cluster --> persona[NamedPersonas]
  persona --> offers[PersonalizedCampaigns]
  offers --> kpi[CTRConversionAOV]
```

---

## Pipeline diagram

```mermaid
flowchart LR
  data[CustomerBehaviorData] --> scale[ScaleAndEncode]
  scale --> pca[PCAReduceDimensions]
  pca --> cluster[KMeansOrHierarchical]
  cluster --> name[NameSegments]
  name --> persona[MarketingPersonas]
  persona --> offers[PersonalizedOffers]
```

### Segment map (example)

```mermaid
flowchart TB
  all[AllCustomers] --> s1[BargainHunters]
  all --> s2[LoyalPremium]
  all --> s3[NewExplorers]
  all --> s4[AtRiskSilent]
  s1 --> o1[DiscountBundles]
  s2 --> o2[VIPEarlyAccess]
  s3 --> o3[OnboardingSeries]
  s4 --> o4[WinBackCampaign]
```

---

## Dataset

- **Public:** Mall Customer Segmentation (Kaggle) — age, gender, income, spending score; or Online Retail II (UCI) for RFM clustering.
- **Alternate schema:** `customer_id`, age_band, city_tier, recency, frequency, monetary, category_affinity, channel_pref, session_depth.

---

## Approach

1. Build RFM and behavioral features; encode categoricals; standardize numerics.
2. Optional PCA to 2–3 components for visualization and noise reduction.
3. Choose K via elbow / silhouette; run K-Means; validate with hierarchical clustering on a sample.
4. Profile each cluster (means, top categories, channels).
5. Assign marketing personas and offer rules per segment.
6. Re-cluster on a cadence (e.g. monthly) to watch drift.

---

## Marketing outcomes / KPIs

- Lift in CTR / conversion for personalized vs one-size campaigns  
- Average order value by segment  
- Ad CAC reduction from better audience targeting  
- Share of revenue from high-value segments  

---

## Website demo

- **Home:** “Find who your customers really are” + segment count and silhouette score  
- **PCA scatter:** color by cluster; hover for persona name  
- **Segment cards:** size, avg spend, top products, recommended offer  
- **Offer builder:** pick a segment → draft message and channel mix  
- **Before vs after:** generic vs segmented campaign simulation  
- **Methods:** PCA explained variance + how K was chosen  

```mermaid
flowchart LR
  home[Home] --> scatter[PCAScatter]
  scatter --> cards[SegmentCards]
  cards --> builder[OfferBuilder]
  home --> methods[Methods]
  home --> report[WrittenReport]
```

---

## Written report outline

1. Introduction — why mass messaging fails  
2. Data and feature engineering (RFM / behavior)  
3. Methodology — PCA, K-Means, hierarchical check, choosing K  
4. Analysis — cluster profiles and personas  
5. Results — proposed offers and expected lift  
6. Recommendations — media plan by segment  
7. Limitations — cold start, changing behavior, privacy  
8. Conclusion — operating cadence for re-segmentation  

---

## Advantages

- Visually rich demo (PCA plots, personas)  
- Unsupervised; no churn/ROI labels required  
- Direct path to personalized marketing strategy  
- Aligns with course skills (clustering + PCA)  

## Disadvantages

- Segments are subjective without business review  
- K-Means sensitive to scaling and outliers  
- No ground-truth accuracy metric  
- Segments drift over time  

## Why pick this

Best **visual website** story if you prefer personalization strategy over labeled prediction.

---

## Deliverables checklist

- [ ] Feature table (RFM / behavior)  
- [ ] PCA + K-Means (with K justification)  
- [ ] Named personas + offer rules  
- [ ] Website demo (scatter + segment cards + offer builder)  
- [ ] Written report  

## Elevator pitch

> We cluster customers with PCA and K-Means, turn each cluster into a clear marketing persona, and show how personalized offers beat one-size campaigns — on a visual demo site and in a full report.

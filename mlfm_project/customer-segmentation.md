# Sub-domain: Customer Segmentation

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing)  
**Parent index:** [sub-domain.md](sub-domain.md)  
**Learn in parallel:** [learn.md §4](learn.md#4-learn-track--customer-segmentation)  
**One-line goal:** Discover natural customer groups and turn each into a persona with a personalized offer plan.

---

## 1. Problem statement (official)

Group customers into meaningful segments based on demographics, purchase history, or browsing behavior.

| Field | Detail |
|-------|--------|
| **Skills used** | Clustering (K-Means, Hierarchical), dimensionality reduction (PCA) |
| **Marketing value** | Personalized offers, better ad targeting, optimized campaigns |
| **ML family** | **Unsupervised** learning (no churn/ROI label required) |

---

## 2. Beginner briefing — what is going on?

### The business pain
“Everyone gets the same email” wastes money. Bargain hunters ignore VIP language; premium buyers dislike cheap coupons. You need groups that behave alike.

### The ML idea
Clustering places similar customers near each other in feature space. **K-Means** asks: “Make K groups so members are close to their group center.” **PCA** helps compress many numbers into 2 axes so you can *see* the groups on a scatter plot.

There is **no single correct answer label**. Quality = statistical separation **plus** whether marketers can act on the personas.

```mermaid
flowchart LR
  customers[AllCustomers] --> features[RFMAndBehavior]
  features --> scale[ScaleFeatures]
  scale --> pca[OptionalPCA]
  pca --> kmeans[KMeansGroups]
  kmeans --> personas[NamePersonas]
  personas --> offers[OfferPerPersona]
```

### Tiny toy example (RFM)
| Customer | Recency days | Frequency | Monetary | Likely vibe |
|----------|--------------|-----------|----------|-------------|
| A | 5 | 12 | 900 | Loyal premium |
| B | 7 | 10 | 850 | Loyal premium |
| C | 60 | 2 | 80 | Silent / at risk |
| D | 55 | 1 | 50 | Silent / at risk |
| E | 15 | 8 | 200 | Active value seeker |

K-Means can separate “loyal premium” from “silent” even without a teacher label.

---

## 3. Concepts you will use

| Term | Plain English | Why it matters |
|------|---------------|----------------|
| Unsupervised | No target column | You invent useful structure |
| Distance | How “far” two customers are | Needs comparable scales |
| Scaling/standardizing | Put features on similar ranges | Income must not dominate age |
| K | Number of clusters | Too few = blurry; too many = unusable |
| Elbow / silhouette | Clues for choosing K | Justify K in the report |
| PCA | Compress correlated numbers | Great for visuals |
| RFM | Recency, Frequency, Monetary | Marketing classic feature set |
| Persona | Human story for a cluster | Makes the demo persuasive |

**Beginner trap:** Skipping scaling. K-Means will obsess over large-number features (income, spend) and ignore small-range ones.

---

## 4. End-to-end project design

### Objectives
1. Build meaningful behavioral/demographic features.  
2. Produce K clusters with a justified K.  
3. Profile and name personas.  
4. Attach offer + channel strategy per persona.  
5. Demo with PCA scatter + offer builder; write a clear report.

### Scope
**In:** RFM/behavior features, scaling, PCA viz, K-Means (+ hierarchical check), personas, website, report.  
**Out:** Real-time segment sync to ad platforms; causal measurement of every offer (can be future work).

```mermaid
flowchart LR
  data[CustomerBehaviorData] --> scale[ScaleAndEncode]
  scale --> pca[PCAReduceDimensions]
  pca --> cluster[KMeansOrHierarchical]
  cluster --> name[NameSegments]
  name --> persona[MarketingPersonas]
  persona --> offers[PersonalizedOffers]
```

---

## 5. Dataset (practical)

| Option | Good for | Notes |
|--------|----------|-------|
| Mall Customer Segmentation (Kaggle) | Tiny first win | Age, income, spending score |
| Online Retail II (UCI) | Real RFM | Needs invoice→customer aggregation |
| Custom schema | Your story | `recency`, `frequency`, `monetary`, category affinity, channel |

**Custom schema ideas:** `customer_id`, `age_band`, `city_tier`, `recency`, `frequency`, `monetary`, `category_affinity`, `channel_pref`, `session_depth`.

---

## 6. Step-by-step approach

1. **Define purpose** — targeting ads? loyalty? onboarding? (Purpose shapes features.)  
2. **Build RFM (+ extras)** — compute from transactions if needed.  
3. **Clean & encode** — categoricals to numbers carefully.  
4. **Scale** — StandardScaler (or robust scaling if outliers).  
5. **Optional PCA** — keep 2 components for the website scatter; report variance explained.  
6. **Choose K** — elbow + silhouette; also ask “can marketing run K campaigns?” (often 3–6).  
7. **Fit K-Means** — set `random_state` for reproducibility.  
8. **Validate** — hierarchical dendrogram on a sample; check cluster sizes not 99% vs 1%.  
9. **Profile** — mean RFM, top categories, channels per cluster.  
10. **Persona write-ups** — name, needs, message, offer, channel, KPI.  
11. **Operate** — plan monthly re-segmentation (drift happens).

### Example persona map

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

## 7. Marketing outcomes / KPIs

- CTR / conversion lift vs one-size campaign  
- AOV by segment  
- CAC reduction from better audiences  
- Revenue share from high-value personas  
- % of emails suppressed for wrong-persona offers (waste avoided)

---

## 8. Website demo

| Page | Why it impresses |
|------|------------------|
| Home | “Who are our customers really?” + silhouette / K |
| PCA scatter | Color by cluster; hover persona |
| Segment cards | Size, spend, top products, offer |
| Offer builder | Pick segment → message + channel mix |
| Before/after | Generic vs segmented simulation |
| Methods | Scaling, PCA variance, how K was chosen |

---

## 9. Written report outline

1. Why mass messaging fails  
2. Data + RFM feature engineering  
3. Scaling, PCA, K-Means, hierarchical check  
4. Choosing K (math + marketing usability)  
5. Cluster profiles → personas  
6. Offer strategy and expected lift logic  
7. Website screenshots  
8. Limitations (subjectivity, drift, privacy)  
9. Operating cadence  
10. Conclusion  

---

## 10. Advantages / disadvantages / pitfalls

### Advantages
- Visual, memorable demos  
- No labeled churn needed  
- Direct path to personalization  
- Matches course skills (clustering + PCA)  

### Disadvantages
- Personas can feel invented if profiling is lazy  
- No accuracy% to hide behind — must reason carefully  
- Sensitive to scaling/outliers  
- Segments go stale  

### Beginner pitfalls
- Using K=2 because the elbow “looked okay” without persona sense  
- Naming clusters “Cluster 0/1/2” in the final demo  
- Forgetting to standardize  
- Treating PCA axes as magical business meanings without interpretation  

---

## 11. Deliverables checklist

- [ ] Feature dictionary (RFM+)  
- [ ] Scaled data + PCA viz  
- [ ] Justified K + K-Means labels  
- [ ] Persona one-pagers + offers  
- [ ] Website (scatter + cards + builder)  
- [ ] Report  
- [ ] Study track: [learn.md §4](learn.md#4-learn-track--customer-segmentation)  

## Elevator pitch

> We group customers with scaled RFM features, PCA visuals, and K-Means, then turn each group into a named persona with a concrete offer — so marketing stops shouting the same message at everyone.

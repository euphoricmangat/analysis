# Machine Learning for Marketers — Sub-Domains

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing) (Coursera)  
**Specialization:** Data Science  
**Assignment rule:** Choose **any ONE** problem statement (Annexure 5A / Step 2B).

**New to ML?** Start with the parallel learning guide: **[learn.md](learn.md)**  
Then open exactly one project brief below and learn that track in parallel.

Source screenshot: [problem-statements-source.jpeg](problem-statements-source.jpeg)

---

## What these files are

Each sub-domain brief is now a **full beginner-friendly project guide**, not a thin outline. Expect:

- Official problem statement + skills  
- Plain-English ML briefing + tiny example  
- Glossary of terms you will actually use  
- Dataset choices and schemas  
- Step-by-step build plan  
- Marketing playbook / KPIs  
- Website demo blueprint  
- Report outline  
- Pros, cons, beginner pitfalls  
- Checklist + link into [learn.md](learn.md)

---

## Overview map

```mermaid
flowchart TB
  course[MachineLearningForMarketers]
  course --> churn[CustomerChurnPrediction]
  course --> seg[CustomerSegmentation]
  course --> reco[RecommendationSystem]
  course --> mba[MarketBasketAnalysis]
  course --> roi[ROIPrediction]

  churn --> m1[RetentionCampaigns]
  seg --> m2[PersonalizedOffers]
  reco --> m3[UpsellCrossSell]
  mba --> m4[BundlingPromotions]
  roi --> m5[BudgetAllocation]
```

| # | Sub-domain | Project brief | Learn track | ML style | Marketing decision |
|---|------------|---------------|-------------|----------|--------------------|
| 1 | Customer Churn Prediction | [customer-churn-prediction.md](customer-churn-prediction.md) | [learn §3](learn.md#3-learn-track--customer-churn-prediction) | Supervised classification (CART) | Who to retain |
| 2 | Customer Segmentation | [customer-segmentation.md](customer-segmentation.md) | [learn §4](learn.md#4-learn-track--customer-segmentation) | Unsupervised clustering + PCA | Who gets which offer |
| 3 | Recommendation System | [recommendation-system.md](recommendation-system.md) | [learn §5](learn.md#5-learn-track--recommendation-system) | Collaborative filtering | What to suggest next |
| 4 | Market Basket Analysis | [market-basket-analysis.md](market-basket-analysis.md) | [learn §6](learn.md#6-learn-track--market-basket-analysis) | Association rules | What to bundle |
| 5 | ROI Prediction | [roi-prediction.md](roi-prediction.md) | [learn §7](learn.md#7-learn-track--roi-prediction) | Supervised regression | Where to spend |

---

## How to choose one (beginner-aware)

```mermaid
flowchart TB
  start[PickOneProblem] --> q0{NewToML}
  q0 -->|YesPreferClearLabels| churnPick[ChooseChurn]
  q0 -->|YesPreferVisualGroups| segPick[ChooseSegmentation]
  q0 -->|ComfortableAlready| q1{NeedLabeledOutcome}
  q1 -->|PredictWhoLeaves| churnPick
  q1 -->|PredictRevenue| roiPick[ChooseROI]
  q1 -->|NoLabels| q2{WantBundlesOrProducts}
  q2 -->|Bundles| mbaPick[ChooseMarketBasket]
  q2 -->|ProductSuggestions| recoPick[ChooseRecommendations]
```

| Sub-domain | Beginner friendliness | Data difficulty | Demo impact | Report strength | Fit |
|------------|----------------------|-----------------|-------------|-----------------|-----|
| Churn | **Highest** | Medium | High | High | **Best default** |
| Segmentation | **High** | Low–Medium | Very high | High | **Best visual** |
| Market basket | Medium–High | Low–Medium | High | Medium–High | Strong retail story |
| ROI | Medium | High | High | High if honest | Leadership angle |
| Recommendations | Medium (UI+ sparsity) | Medium–High | Very high | Medium–High | Product UX story |

**Recommendation:** If you are new to ML, choose **Churn** or **Segmentation**, complete foundations in [learn.md](learn.md) Days 1–4, then the matching deep track.

---

## Suggested workflow

1. Skim this index and pick **one** sub-domain.  
2. Open [learn.md](learn.md) foundations + that project’s learn section.  
3. Study the matching project brief end-to-end.  
4. Build data → model/rules → metrics → website → report.  
5. Rehearse a 2-minute demo that ends with a marketing action.  

Do not try to implement all five.

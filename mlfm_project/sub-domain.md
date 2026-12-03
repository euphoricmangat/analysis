# Machine Learning for Marketers — Sub-Domains

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing) (Coursera)  
**Specialization:** Data Science  
**Assignment rule:** Choose **any ONE** problem statement from this specialization (Annexure 5A / Step 2B).

Each sub-domain has its own full umbrella brief (dataset, approach, marketing outcomes, website demo, written report, pros/cons).

## Overview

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

| # | Sub-domain | File | Core skill | Marketing decision |
|---|------------|------|------------|--------------------|
| 1 | Customer Churn Prediction | [customer-churn-prediction.md](customer-churn-prediction.md) | CART, supervised learning | Who to retain and how |
| 2 | Customer Segmentation | [customer-segmentation.md](customer-segmentation.md) | K-Means, hierarchical, PCA | Who gets which offer |
| 3 | Recommendation System | [recommendation-system.md](recommendation-system.md) | Collaborative filtering | What to suggest next |
| 4 | Market Basket Analysis | [market-basket-analysis.md](market-basket-analysis.md) | Apriori / FP-Growth | What to bundle or promote together |
| 5 | ROI Prediction | [roi-prediction.md](roi-prediction.md) | Regression, CART | Where to spend the next rupee |

## How to choose one

```mermaid
flowchart TB
  start[PickOneProblem] --> q1{NeedLabeledOutcome}
  q1 -->|YesPredictWhoLeaves| churnPick[ChooseChurn]
  q1 -->|YesPredictRevenue| roiPick[ChooseROI]
  q1 -->|No| q2{WantVisualPersonasOrBundles}
  q2 -->|PersonasAndOffers| segPick[ChooseSegmentation]
  q2 -->|BoughtTogether| mbaPick[ChooseMarketBasket]
  q2 -->|ProductSuggestions| recoPick[ChooseRecommendations]
```

| Sub-domain | Data difficulty | Model clarity | Website demo impact | Report strength | Assignment fit |
|------------|-----------------|---------------|---------------------|-----------------|----------------|
| Customer Churn Prediction | Medium | High | High | High | **Top pick** |
| Customer Segmentation | Low–Medium | Medium | Very high | High | **Top pick (visual)** |
| Recommendation System | Medium–High | Medium | Very high | Medium–High | Strong if UI is polished |
| Market Basket Analysis | Low–Medium | Medium | High | Medium–High | Strong for retail |
| ROI Prediction | High | High if data is solid | High | High with honest limits | Strong for leadership |

**Tip:** For the strongest website + written report combo, start with [customer-churn-prediction.md](customer-churn-prediction.md) or [customer-segmentation.md](customer-segmentation.md).

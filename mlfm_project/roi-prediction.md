# Sub-domain: ROI Prediction

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing)  
**Parent index:** [sub-domain.md](sub-domain.md)  
**One-line goal:** Estimate campaign revenue/ROI before spend, then allocate budget to the best bets.

---

## Problem statement

Estimate how much revenue a new marketing campaign will generate.

| Field | Detail |
|-------|--------|
| **Skills used** | Regression models (linear/logistic), predictive analytics, CART |
| **Marketing value** | Strategic budget allocation; measure campaign efficiency |

---

## What this project is (plain English)

Marketers often fund campaigns on gut feel. This project learns from **historical campaign performance**, predicts **revenue or ROI** for a new plan, and supports go/no-go and budget what-ifs — on a planner-style website plus a leadership-ready written report.

```mermaid
flowchart LR
  hist[PastCampaigns] --> model[RegressionOrCART]
  model --> pred[PredictedROI]
  pred --> gate[GoOrTweak]
  gate --> spend[AllocateBudget]
  spend --> learn[ActualVsPredicted]
```

---

## Pipeline diagram

```mermaid
flowchart LR
  hist[HistoricalCampaigns] --> feats[CampaignFeatures]
  feats --> model[RegressionOrCART]
  model --> pred[PredictedRevenueOrROI]
  pred --> alloc[BudgetAllocation]
  alloc --> learn[ActualVsPredictedReview]
```

### Decision funnel

```mermaid
flowchart TB
  idea[CampaignIdea] --> score[PredictROI]
  score --> gate{MeetsROIThreshold}
  gate -->|Yes| fund[FundAndLaunch]
  gate -->|No| tweak[TweakChannelOfferOrAudience]
  tweak --> score
  fund --> measure[MeasureActualROI]
  measure --> retrain[RetrainModel]
```

---

## Dataset

- **Public / constructed:** marketing campaign performance sets (spend, impressions, conversions, revenue). If scarce, build a realistic synthetic table and document assumptions.
- **Schema:** `campaign_id`, channel, audience_size, creative_type, offer_depth, budget, duration_days, season, historical_ctr, revenue, cost, ROI.

**ROI definition:** `(Revenue − Cost) / Cost` (or predict revenue first, then derive ROI).

---

## Approach

1. Define target (revenue and/or ROI) clearly.
2. Features: channel, spend, targeting, creative, timing, prior performance.
3. Linear regression baseline; compare CART for non-linear effects.
4. Evaluate with MAE, RMSE, R², and predicted-vs-actual plots.
5. Use as pre-launch scorer and budget what-if tool.
6. After launch, compare predicted vs actual and retrain.

---

## Marketing outcomes / KPIs

- Predicted vs actual ROI error band  
- Budget shifted toward higher predicted-ROI channels  
- Incremental revenue per marketing rupee  
- Kill rate of low-ROI ideas before spend  

---

## Website demo

- **Home:** “Plan the next campaign” form → predicted revenue and ROI  
- **What-if sliders:** budget/duration → live prediction  
- **Historical board:** past campaigns predicted vs actual  
- **Allocation view:** recommended budget split by channel  
- **Model card:** metrics, feature importance, caveats  
- **Report section:** executive summary for leadership  

```mermaid
flowchart LR
  home[HomePlanner] --> whatif[WhatIfSliders]
  whatif --> hist[HistoricalBoard]
  hist --> alloc[AllocationView]
  home --> modelCard[ModelCard]
  home --> report[WrittenReport]
```

---

## Written report outline

1. Introduction — budget waste and need for foresight  
2. Data — campaign history and feature definitions  
3. Methodology — regression / CART, metrics, validation  
4. Analysis — key drivers of ROI (channel, offer, season)  
5. Results — held-out predictions and error analysis  
6. Recommendations — allocation rules and go/no-go thresholds  
7. Limitations — attribution noise, delayed revenue, creative novelty  
8. Conclusion — continuous learning operating model  

---

## Advantages

- Answers “Where should we spend?” directly  
- Predictive modeling with executive-friendly numbers  
- Persuasive what-if website demo  
- Fits course skills (regression, predictive analytics, CART)  

## Disadvantages

- Good campaign history is often incomplete or proprietary  
- Attribution is messy (multi-touch, brand effects)  
- Fails on unprecedented creatives or market shocks  
- Synthetic data needs transparent assumptions  

## Why pick this

Strong for a **management / budget** audience. Invest in data realism and honest limitations.

---

## Deliverables checklist

- [ ] Campaign feature table + ROI definition  
- [ ] Regression / CART model + error metrics  
- [ ] Go/no-go threshold and allocation rules  
- [ ] Website demo (planner + what-if + historical board)  
- [ ] Written report  

## Elevator pitch

> We predict campaign ROI before money is spent, show marketers what-if budget outcomes, and help leadership fund the best channels — demonstrated on a planner website and documented in a full analytical report.

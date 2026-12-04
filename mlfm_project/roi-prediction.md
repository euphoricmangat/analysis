# Sub-domain: ROI Prediction

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing)  
**Parent index:** [sub-domain.md](sub-domain.md)  
**Learn in parallel:** [learn.md §7](learn.md#7-learn-track--roi-prediction)  
**One-line goal:** Estimate campaign revenue/ROI before spending, then allocate budget to the best bets.

---

## 1. Problem statement (official)

Estimate how much revenue a new marketing campaign will generate.

| Field | Detail |
|-------|--------|
| **Skills used** | Regression models (linear/logistic), predictive analytics, CART |
| **Marketing value** | Strategic budget allocation; measure campaign efficiency |
| **ML family** | Supervised **regression** (predict a number) — sometimes classification for go/no-go |

---

## 2. Beginner briefing — what is going on?

### The business pain
Budgets get approved on hope. Leadership wants a foresight tool: *If we spend ₹X on channel Y with offer Z, what return should we expect?*

### The ML idea
You collect past campaigns with known spend and known outcomes. That outcome (revenue or ROI) is the **target**. Channel, audience size, creative type, duration, season are **features**.

**Regression** learns a mapping from features → expected revenue/ROI.  
**CART** can also predict numbers (regression tree) and may capture non-linear effects (“TV works only above budget threshold”).

```mermaid
flowchart LR
  past[HistoricalCampaignResults] --> model[RegressionOrCART]
  model --> predict[PredictNewCampaignROI]
  predict --> decide[FundTweakOrKill]
  decide --> learn[CompareActualLater]
```

### Tiny toy example
| Campaign | Channel | Budget | Season | Revenue | ROI |
|----------|---------|--------|--------|---------|-----|
| 1 | Email | 50 | Festive | 200 | 3.0 |
| 2 | Social | 50 | Normal | 90 | 0.8 |
| 3 | Email | 80 | Festive | 300 | 2.75 |
| 4 | Social | 80 | Normal | 120 | 0.5 |

Even visually: email + festive looks stronger. A model estimates that pattern for new plans.

**ROI definition (put in report):**  
`ROI = (Revenue − Cost) / Cost`  
Example: spend 100, revenue 180 → ROI = 0.8 (80% return on cost). Some teams report revenue ROAS instead — define your term clearly.

---

## 3. Concepts you will use

| Term | Plain English | In this project |
|------|---------------|-----------------|
| Regression | Predict numeric outcome | Revenue or ROI |
| Baseline model | Simple comparison | Mean ROI or spend-only line |
| MAE | Average absolute error | “Off by ₹X on average” |
| RMSE | Error penalizing big mistakes | Sensitive to outliers |
| R² | Variance explained | Useful but easy to misuse |
| Holdout set | Unseen campaigns for honesty | Mandatory |
| Attribution | Who gets credit for a sale | Real-world label noise |
| What-if | Change budget → new prediction | Website killer feature |

**Beginner trap:** Training on the same campaigns you evaluate. Always hold out.

**Reality check:** Marketing outcomes are noisy (brand effects, competitors, seasonality). Your model is a decision aid, not a crystal ball — say so.

---

## 4. End-to-end project design

### Objectives
1. Define ROI/revenue target cleanly.  
2. Engineer campaign features.  
3. Train regression (+ optional CART) and compare errors.  
4. Build go/no-go thresholds and allocation logic.  
5. Ship what-if planner website + leadership report.

### Scope
**In:** historical or carefully documented synthetic campaign table, regression/CART, error analysis, planner UI, report.  
**Out:** Full multi-touch attribution graph; automated media buying.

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

## 5. Dataset (practical)

Public marketing datasets vary in quality. Options:
1. Kaggle campaign / advertising datasets with spend and outcome fields.  
2. Construct a **synthetic but realistic** dataset — allowed if assumptions are documented transparently.  
3. Anonymized internal campaign history (if you have permission; do not publish secrets).

### Suggested schema
| Column | Example | Role |
|--------|---------|------|
| `campaign_id` | C102 | ID |
| `channel` | email/social/search | Feature |
| `audience_size` | 50000 | Feature |
| `creative_type` | video/static | Feature |
| `offer_depth` | 10% off | Feature |
| `budget` | 25000 | Feature |
| `duration_days` | 14 | Feature |
| `season` | festive/normal | Feature |
| `revenue` | 72000 | Target (or intermediate) |
| `cost` | 25000 | For ROI |
| `roi` | 1.88 | Target alternative |

---

## 6. Step-by-step approach

1. **Lock definitions** — revenue window (7-day? 30-day?), cost inclusions.  
2. **Assemble table** — one row per campaign.  
3. **EDA** — ROI by channel/season; outliers; missingness.  
4. **Features** — encode categoricals; consider log(budget) if skewed.  
5. **Split** — random or time-based holdout.  
6. **Baseline** — predict mean ROI / simple spend→revenue line.  
7. **Model** — linear regression; then CART/RandomForest regressor for comparison.  
8. **Evaluate** — MAE, RMSE, R²; plot predicted vs actual.  
9. **Decision layer** — e.g. fund if predicted ROI ≥ 1.0 and interval not disastrous.  
10. **What-if tool** — sliders for budget/channel.  
11. **Honesty section** — attribution noise, creative novelty, external shocks.

---

## 7. Marketing outcomes / KPIs

- Predicted vs actual ROI error band  
- % budget shifted to higher-predicted channels  
- Incremental revenue per marketing rupee  
- Kill rate of weak ideas before spend  
- Leadership adoption: used in planning meetings (qualitative)

---

## 8. Website demo

| Page | Job |
|------|-----|
| Planner form | Inputs → predicted revenue + ROI |
| What-if sliders | Instant recalculation |
| Historical board | Predicted vs actual on past campaigns |
| Allocation view | Suggested budget split |
| Model card | Metrics + caveats |
| Exec summary | One-page recommendation |

**Wow feature:** change budget slider and watch predicted ROI update live.

---

## 9. Written report outline

1. Budget waste problem  
2. Definitions (ROI, revenue window, costs)  
3. Data source & assumptions (esp. if synthetic)  
4. Methodology & baselines  
5. Results + error analysis  
6. Drivers (channel, season, offer)  
7. Allocation rules / thresholds  
8. Website walkthrough  
9. Limitations (attribution, delay, novelty)  
10. Continuous learning plan  
11. Conclusion  

---

## 10. Advantages / disadvantages / pitfalls

### Advantages
- Speaks CMO language (money)  
- Clear supervised ML story  
- What-if demos are persuasive  
- Fits regression + CART skills  

### Disadvantages
- Hard to get clean labeled campaign history  
- Attribution makes targets noisy  
- New creatives / market shocks break patterns  
- Synthetic data weakens credibility if hidden  

### Beginner pitfalls
- Not defining ROI  
- Evaluating on training data  
- Ignoring that high R² can still mean large rupee errors  
- Promising certainty instead of ranges/caveats  

---

## 11. Deliverables checklist

- [ ] Campaign table + explicit ROI definition  
- [ ] Baseline + regression/CART models  
- [ ] MAE/RMSE (+ plots) on holdout  
- [ ] Go/no-go + allocation rules  
- [ ] What-if website  
- [ ] Report with limitations & assumptions  
- [ ] Study track: [learn.md §7](learn.md#7-learn-track--roi-prediction)  

## Elevator pitch

> We predict campaign ROI before money is spent, expose the drivers behind the forecast, and help marketers fund, tweak, or kill ideas using a what-if planner — documented with honest error bars and limitations.

# Sub-domain: Market Basket Analysis

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing)  
**Parent index:** [sub-domain.md](sub-domain.md)  
**One-line goal:** Find products bought together and turn those patterns into bundles, layout ideas, and promotions.

---

## Problem statement

Identify products that are frequently bought together.

| Field | Detail |
|-------|--------|
| **Skills used** | Association rule mining (Apriori / FP-Growth), clustering |
| **Marketing value** | Bundling, store layout optimization, targeted promotion |

---

## What this project is (plain English)

Receipts hide patterns like “laptop buyers often buy a mouse.” This project mines **association rules** (support, confidence, lift), filters the useful ones, and converts them into **bundles and promo ideas** — shown as an interactive rules explorer website plus a written report.

```mermaid
flowchart LR
  tx[Transactions] --> rules[AssociationRules]
  rules --> filter[HighLiftRules]
  filter --> bundles[BundlesAndPromos]
  bundles --> kpi[BasketSizeRevenue]
```

---

## Pipeline diagram

```mermaid
flowchart LR
  tx[TransactionHistory] --> basket[BasketItemsets]
  basket --> mine[AprioriOrFPGrowth]
  mine --> rules[AssociationRules]
  rules --> filter[FilterBySupportConfidenceLift]
  filter --> use[BundlesLayoutPromos]
```

### Example association graph

```mermaid
flowchart LR
  bread[Bread] --- butter[Butter]
  bread --- eggs[Eggs]
  coffee[Coffee] --- filters[Filters]
  diapers[Diapers] --- beer[Beer]
  laptop[Laptop] --- mouse[Mouse]
  laptop --- bag[LaptopBag]
```

---

## Dataset

- **Public:** Online Retail (UCI / Kaggle) invoice baskets; or Instacart Market Basket (sample).
- **Alternate schema:** `invoice_id`, `item_id`, `item_name`, `category`, `quantity`, `timestamp`, `channel`.

---

## Approach

1. Build one basket per invoice/order; encode item presence.
2. Set minimum support; run Apriori or FP-Growth.
3. Generate rules; rank by lift and confidence; drop trivial/redundant rules.
4. Optional: cluster products or customers to refine who buys which pairs.
5. Translate rules into bundles, cross-sell prompts, and adjacency ideas.
6. Validate with holdout periods or A/B tests on bundle offers.

---

## Marketing outcomes / KPIs

- Bundle attach rate and bundle revenue  
- Cross-sell conversion on “frequently bought together”  
- Average basket size / order value  
- Promo efficiency when discounts target high-lift pairs  

---

## Website demo

- **Home:** “If customer buys X → also suggest Y” explorer  
- **Rules table:** support, confidence, lift (sortable)  
- **Network graph:** products as nodes, strong rules as edges  
- **Bundle builder:** seed product → suggested bundle + mock price  
- **Store layout storyboard:** place related categories near each other  
- **Promo simulator:** discount on A → expected lift on B  

```mermaid
flowchart LR
  home[Home] --> explorer[RuleExplorer]
  explorer --> graph[NetworkGraph]
  graph --> bundle[BundleBuilder]
  home --> promo[PromoSimulator]
  home --> report[WrittenReport]
```

---

## Written report outline

1. Introduction — co-purchase and merchandising value  
2. Data — transaction prep and item taxonomy  
3. Methodology — Apriori/FP-Growth, support/confidence/lift  
4. Analysis — top rules and surprising associations  
5. Results — proposed bundles and layout/promo ideas  
6. Recommendations — pricing and channel placement  
7. Limitations — rare items, seasonality, association ≠ causation  
8. Conclusion — how often to refresh rules  

---

## Advantages

- Intuitive for non-technical marketers  
- Strong visual demos (graphs, bundle cards)  
- No labeled churn/ROI outcomes required  
- Classic retail / e-commerce use case  

## Disadvantages

- Association ≠ causation; easy to overclaim  
- Support thresholds are sensitive (noise vs only-obvious)  
- Sparse catalogs with many SKUs struggle  
- Less “predictive ML” feel than CART unless framed carefully  

## Why pick this

Great for **retail storytelling** and a visually engaging rules explorer. Keep lift-vs-causation caveats clear in the report.

---

## Deliverables checklist

- [ ] Basket-encoded transactions  
- [ ] Apriori/FP-Growth rules with metrics  
- [ ] Filtered high-lift rule set + bundle ideas  
- [ ] Website demo (explorer + graph + bundle builder)  
- [ ] Written report  

## Elevator pitch

> We mine which products are bought together, rank the strongest association rules, and turn them into bundles and promos — explored on an interactive website and documented with clear marketing recommendations.

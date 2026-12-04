# Sub-domain: Market Basket Analysis

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing)  
**Parent index:** [sub-domain.md](sub-domain.md)  
**Learn in parallel:** [learn.md §6](learn.md#6-learn-track--market-basket-analysis)  
**One-line goal:** Find products bought together and convert those patterns into bundles, layout ideas, and promotions.

---

## 1. Problem statement (official)

Identify products that are frequently bought together.

| Field | Detail |
|-------|--------|
| **Skills used** | Association rule mining (Apriori / FP-Growth), clustering |
| **Marketing value** | Bundling, store layout optimization, targeted promotion |
| **ML family** | Frequent pattern / rule mining (unsupervised discovery) |

---

## 2. Beginner briefing — what is going on?

### The business pain
Merchandisers guess which products to bundle or place nearby. Receipts already contain the answer: *what actually walks out together?*

### The ML idea
Treat each order as a **basket** (a set of items). Algorithms like **Apriori** or **FP-Growth** find itemsets that appear often, then form rules:

> IF laptop → THEN mouse

You score rules with **support**, **confidence**, and **lift** (defined below). Marketers keep high-lift, understandable rules and throw away trivia (“banana → banana bag” may be obvious or useless depending on context).

```mermaid
flowchart LR
  receipts[OrderHistory] --> baskets[ItemSets]
  baskets --> mine[AprioriOrFPGrowth]
  mine --> rules[AssociationRules]
  rules --> filter[KeepHighLiftUsefulRules]
  filter --> action[BundlesLayoutPromos]
```

### Tiny handmade example (learn this cold)
Baskets:
1. {bread, butter}  
2. {bread, butter, eggs}  
3. {bread, eggs}  
4. {milk, cereal}  
5. {bread, butter}

Suppose we study rule **bread → butter**:
- Support: how often {bread, butter} appears among all baskets  
- Confidence: among baskets with bread, how often butter also appears  
- Lift: does butter appear with bread more than butter’s base rate?

If lift &gt; 1, the pair is positively associated.

---

## 3. Concepts you will use

| Term | Formula intuition | Marketer reading |
|------|-------------------|------------------|
| Support | Frequency of the itemset | Is this pattern common enough to care? |
| Confidence | P(B \| A) | If they buy A, how often B follows |
| Lift | Confidence / P(B) | &gt;1 interesting; ≈1 random; &lt;1 avoid |
| Antecedent → Consequent | Left → right side of rule | “If this, then suggest that” |
| Min-support threshold | Filter rarity | Too low = noise; too high = only obvious |

**Critical warning:** Association ≠ causation. Always say this in demos and reports.

**Beginner trap:** Showing 500 rules. Curate 10–20 actionable ones.

---

## 4. End-to-end project design

### Objectives
1. Build clean baskets from transactions.  
2. Mine frequent itemsets + rules.  
3. Rank/filter by lift & business sense.  
4. Propose bundles, cross-sell prompts, layout ideas.  
5. Ship interactive explorer website + report.

### Scope
**In:** Apriori/FP-Growth on public retail data, metric explanations, curated rules, optional light clustering of products, website, report.  
**Out:** Real planogram software integration; automatic price optimization.

```mermaid
flowchart LR
  tx[TransactionHistory] --> basket[BasketItemsets]
  basket --> mine[AprioriOrFPGrowth]
  mine --> rules[AssociationRules]
  rules --> filter[FilterBySupportConfidenceLift]
  filter --> use[BundlesLayoutPromos]
```

---

## 5. Dataset (practical)

| Dataset | Notes |
|---------|-------|
| **UCI / Kaggle Online Retail** | Invoice-level baskets; classic choice |
| Instacart sample | Grocery storytelling |
| Custom schema | `invoice_id`, `item_id`, `item_name`, `category`, `qty`, `timestamp`, `channel` |

**Prep tip:** One invoice = one basket. Drop canceled invoices / empty item names. Consider category-level mining if SKUs are too sparse.

---

## 6. Step-by-step approach

1. **Business framing** — bundles? cross-sell widget? shelf adjacency?  
2. **Basket encoding** — list of items per invoice.  
3. **Set thresholds** — start conservative; tune.  
4. **Run Apriori or FP-Growth** — FP-Growth often faster on larger data.  
5. **Generate rules** — sort by lift, then confidence.  
6. **Human filter** — remove redundant, unsafe, or trivial rules.  
7. **Optional clustering** — which customer types buy which pairs.  
8. **Translate to actions** — bundle price, “frequently bought together,” aisle ideas.  
9. **Validate** — holdout period or simple before/after logic; do not overclaim causality.  
10. **Demo + report** — teach support/confidence/lift on one toy rule first.

### Example association graph

```mermaid
flowchart LR
  bread[Bread] --- butter[Butter]
  bread --- eggs[Eggs]
  coffee[Coffee] --- filters[Filters]
  laptop[Laptop] --- mouse[Mouse]
  laptop --- bag[LaptopBag]
```

---

## 7. Marketing outcomes / KPIs

- Bundle attach rate and bundle revenue  
- CTR/conversion on “frequently bought together”  
- Average basket size / order value  
- Promo efficiency (discount only high-lift partners)  
- Reduction in dead inventory via smarter adjacencies (qualitative OK if stated)

---

## 8. Website demo

| Page | Teaching + wow |
|------|----------------|
| Home | Interactive “bought X → suggest Y” |
| Rules table | Sortable support/confidence/lift |
| Network graph | Products as nodes, strong rules as edges |
| Bundle builder | Seed item → mock bundle + price |
| Layout storyboard | “Place these categories near each other” |
| Metrics primer | Mini explainer of the three scores |

**Demo tip:** Start with the handmade bread/butter example, then zoom into real retail rules.

---

## 9. Written report outline

1. Merchandising problem  
2. Data prep & taxonomy  
3. Method: Apriori/FP-Growth + metric definitions with toy example  
4. Top rules & surprising findings  
5. Bundle / promo / layout recommendations  
6. What you filtered out and why  
7. Website screenshots  
8. Limitations (seasonality, rarity, no causation)  
9. Refresh cadence for rules  
10. Conclusion  

---

## 10. Advantages / disadvantages / pitfalls

### Advantages
- Intuitive for non-ML audiences  
- Gorgeous graph demos  
- No churn labels needed  
- Natural retail narrative  

### Disadvantages
- Easy to overclaim causation  
- Threshold tuning is fiddly  
- Huge catalogs → sparse pain  
- May feel “less ML” than CART unless you teach metrics well  

### Beginner pitfalls
- Dumping unfiltered rule lists  
- Using support alone without lift  
- Ignoring seasonality (holiday baskets)  
- Recommending bundles that destroy margin  

---

## 11. Deliverables checklist

- [ ] Basket dataset + prep notes  
- [ ] Frequent itemsets + rules table  
- [ ] Curated actionable rule set  
- [ ] Bundle/layout recommendations  
- [ ] Website explorer  
- [ ] Report with toy metric walkthrough  
- [ ] Study track: [learn.md §6](learn.md#6-learn-track--market-basket-analysis)  

## Elevator pitch

> We mine real receipts for products that travel together, rank the strongest association rules with support/confidence/lift, and turn them into bundles and promotions on an interactive explorer.

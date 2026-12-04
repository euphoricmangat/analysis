# Sub-domain: Recommendation System

**Course:** [Machine Learning for Marketers](https://www.coursera.org/learn/machine-learning-marketing)  
**Parent index:** [sub-domain.md](sub-domain.md)  
**Learn in parallel:** [learn.md §5](learn.md#5-learn-track--recommendation-system)  
**One-line goal:** Suggest the next best products for each customer to increase upsell, cross-sell, and engagement.

---

## 1. Problem statement (official)

Recommend products to customers based on past behavior and similarity to other customers.

| Field | Detail |
|-------|--------|
| **Skills used** | Collaborative filtering, predictive modeling, regression analysis |
| **Marketing value** | Upselling, cross-selling, customer engagement |
| **ML family** | Preference ranking from interaction history (often matrix-based) |

---

## 2. Beginner briefing — what is going on?

### The business pain
Catalogs are huge. Customers cannot browse everything. If you only show bestsellers, you miss personal taste and leave cross-sell money on the table.

### The ML idea — collaborative filtering
**Collaborative filtering (CF)** uses the wisdom of similar people:

> Customers who liked what you liked also liked *these* items.

You build a **user–item matrix** (rows = users, columns = products). Cells can be:
- **Explicit:** star ratings  
- **Implicit:** views, clicks, purchases (more common in commerce)

```mermaid
flowchart LR
  history[WhoInteractedWithWhat] --> matrix[UserItemMatrix]
  matrix --> similar[FindSimilarUsersOrItems]
  similar --> topn[TopNRecommendations]
  topn --> surface[SiteEmailApp]
```

### Tiny toy example
| User | Laptop bag | Mouse | Keyboard | HDMI cable |
|------|------------|-------|----------|------------|
| Ann | Bought | Bought | — | — |
| Ben | Bought | — | Bought | — |
| Che | — | Bought | Bought | Bought |

If Ann is similar to Ben (both bought laptop bag), you might recommend **keyboard** to Ann. If item-based, mouse is often bought with bag → recommend mouse accessories.

---

## 3. Concepts you will use

| Term | Plain English | Watch-out |
|------|---------------|-----------|
| User–item matrix | Giant spreadsheet of interactions | Mostly empty = **sparse** |
| User-based CF | Find similar people | Slow / noisy with huge user bases |
| Item-based CF | Find similar products | Often more stable for retail |
| Cold start | New user/item with no history | CF fails until data exists |
| Precision@K | In top K, how many were good | Main offline metric |
| Recall@K | Of all relevant items, how many appeared in top K | Complements precision |
| Popularity bias | Always recommending hits | Looks “accurate,” feels boring |

**Beginner trap:** Evaluating with random split that leaks future purchases into training. Prefer **time-based** split when timestamps exist.

---

## 4. End-to-end project design

### Objectives
1. Build interaction data into a usable matrix.  
2. Generate Top-N recommendations per sample user.  
3. Report offline ranking metrics.  
4. Explain *why* an item was recommended (similar users/items).  
5. Show marketing surfaces on a storefront-style demo + report.

### Scope
**In:** item- or user-based CF on a public dataset, Top-N, metrics@K, simple explanations, website, report.  
**Out:** Deep neural recommenders, real-time personalization platform, multi-armed bandits (future).

```mermaid
flowchart LR
  interact[UserItemInteractions] --> matrix[UserItemMatrix]
  matrix --> cf[CollaborativeFiltering]
  cf --> score[PredictedAffinity]
  score --> topn[TopNRecommendations]
  topn --> surface[SiteEmailAppSurfaces]
  surface --> kpi[CTRAddToCartRevenue]
```

---

## 5. Dataset (practical)

| Dataset | Why use it |
|---------|------------|
| **MovieLens** | Clean classic for learning CF |
| Online Retail / Amazon reviews subset | Closer to commerce story |
| Custom schema | `user_id`, `item_id`, `signal` (rate/buy/view), `timestamp`, `category` |

**Design choice to document:** explicit ratings vs implicit purchases. Commerce projects usually use implicit.

---

## 6. Step-by-step approach

1. **Define success** — “Customers also bought” widget? Email digest? Homepage rail?  
2. **Prepare interactions** — remove bots/duplicates; filter ultra-rare users/items if needed.  
3. **Build matrix** — sparse representation.  
4. **Split in time** — train on past, test on future.  
5. **Fit CF** — start item-based cosine similarity (conceptually clear for beginners).  
6. **Generate Top-N** — exclude already purchased items.  
7. **Evaluate** — Precision@5/10, Recall@K; note coverage.  
8. **Explain** — “Because you bought X / users like you bought Y.”  
9. **Business rules** — in stock, margin floor, diversity (don’t recommend 5 phone cases).  
10. **Package** — website + report with cold-start section.

### Similarity story diagram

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

## 7. Marketing outcomes / KPIs

- CTR on recommendation widgets  
- Attach rate / cross-sell revenue  
- Average items per order  
- Conversion vs “popular products” control  
- Catalog coverage (% items that ever get recommended)

---

## 8. Website demo

| Page | Job |
|------|-----|
| Home | Pick sample user → “Recommended for you” |
| Why view | Similar users/items evidence |
| Catalog | Product page → “Customers also bought” |
| Metrics | Precision@K + popularity-bias note |
| Campaign | Email mock personalized grid |
| A/B storyboard | Bestsellers vs personalized (simulated) |

Minimum wow factor: **interactive user picker + visible Top-N + one plain-English why.**

---

## 9. Written report outline

1. Discovery / upsell problem  
2. Data, sparsity stats, train/test design  
3. CF method details  
4. Metrics@K and example recommendations  
5. Failure cases (cold start, weird long-tail)  
6. Marketing placement recommendations  
7. Website screenshots  
8. Limitations & future hybrid (content + CF)  
9. Conclusion  

---

## 10. Advantages / disadvantages / pitfalls

### Advantages
- Extremely tangible demos  
- Clear revenue story  
- Recognizable ML-for-marketing technique  

### Disadvantages
- Sparse data is hard  
- Offline metrics ≠ real CTR  
- Cold start needs a fallback (popularity / category)  
- More UI work than a churn dashboard  

### Beginner pitfalls
- Recommending items the user already bought  
- Ignoring time leakage  
- Declaring victory from popularity baseline alone  
- No discussion of bias toward bestsellers  

---

## 11. Deliverables checklist

- [ ] Interaction matrix + split strategy  
- [ ] CF Top-N for sample users  
- [ ] Precision@K / Recall@K table  
- [ ] “Why recommended” explanations  
- [ ] Website demo  
- [ ] Report with cold-start section  
- [ ] Study track: [learn.md §5](learn.md#5-learn-track--recommendation-system)  

## Elevator pitch

> We turn purchase history into personalized Top-N product suggestions with collaborative filtering, show why each suggestion appears, and demonstrate upsell potential on a storefront-style site.

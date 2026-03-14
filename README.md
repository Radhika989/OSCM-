# Pharma MRP Simulation Dashboard
## LUC vs LTC vs L4L — Lot Sizing Technique Comparison

### Quick Start
```bash
pip install -r requirements.txt
streamlit run app.py
```

---

## Business Context

| Field | Value |
|-------|-------|
| **Industry** | Pharmaceutical / Healthcare Manufacturing |
| **Business Type** | Generic Drug Manufacturer |
| **Product** | Paracetamol 500mg Tablet Batch |
| **Demand Pattern** | Spike / Uneven — hospital tenders + retail replenishment |
| **Key Challenge** | High GMP changeover cost + large irregular demand events |

---

## BOM Structure (3 Levels)

```
Tablet Batch (Level 0)
├── API Blend (Level 1)                [1 per batch]
│   ├── Active Ingredient (Level 2)    [2 kg per API Blend]
│   └── Excipient Mix (Level 2)        [3 kg per API Blend]
├── Coating Compound (Level 1)         [1 per batch]
└── Blister Pack Unit (Level 1)        [1 per batch]
    ├── Aluminium Foil Roll (Level 2)  [2 per Blister Pack Unit]
    └── PVC Base Sheet (Level 2)       [3 per Blister Pack Unit]
```

---

## Techniques Compared

| Technique | Core Logic | Best When |
|-----------|-----------|-----------|
| **LUC** (Least Unit Cost) | Group while **unit cost = (Setup + Cum. Holding) / Cum. Qty decreases** | Spike/uneven demand + high unit cost + high setup |
| **LTC** (Least Total Cost) | Group while **cumulative holding < setup cost** | Moderate uneven demand |
| **L4L** (Lot-for-Lot) | Order exactly net requirement each period | Very low setup cost |
| **FOQ** | Order in supplier MOQ multiples | Supplier batch constraints |

---

## LUC Algorithm — Explained

```
For each ungrouped period t:
  1. Start order with qty = NR(t)
  2. Unit Cost = Setup Cost / NR(t)  [no holding for first period]

  For each future period j (t+1, t+2, ...):
    3. Calculate added holding = NR(j) × weekly_h × (j - t) periods
    4. New Unit Cost = (Setup + Cumulative Holding) / Cumulative Qty
    5. IF new UC < prev UC → INCLUDE period j (unit cost still improving)
    6. IF new UC >= prev UC → STOP (adding period j makes each unit more expensive)

  Place order for grouped quantity at period t
  Move to next ungrouped period
```

### Why LUC Beats LTC in Spike-Demand Environments

```
LTC Stop Rule: stop when cumulative holding >= setup cost
               → stops BEFORE big spikes when small orders fill the threshold early

LUC Stop Rule: stop when per-unit cost would INCREASE
               → CONTINUES through the threshold if a big spike is ahead,
                 because that spike spreads fixed cost over far more units

Example:
  Setup = ₹2,500
  Period 1: NR = 30  → Unit Cost = 2500/30 = ₹83.33
  Period 2: NR = 20  → Cum holding = 20 × h × 1 = ₹40 (h=2)
                        UC = (2500+40)/50 = ₹50.80 ← decrease, include
  Period 3: NR = 300 → Cum holding = 40 + 300×2×2 = ₹1,240
                        UC = (2500+1240)/350 = ₹10.69 ← BIG decrease, include!
                        LTC would stop at period 2 if 40 >= 2500... actually let's trace:
                        LTC at period 3: cum holding = 1240 < 2500 → might still include
                        But in tighter cases with more small periods, LTC stops before the spike

  The bigger the spike relative to prior small periods, the more LUC wins over LTC.
```

---

## LUC Dominance Conditions

LUC outperforms LTC and L4L when ALL of the following hold:

1. **Setup / ordering cost is HIGH** — GMP changeover, batch qualification (₹1,000+)
2. **Demand has large spikes** — hospital tenders, seasonal surges, government orders
3. **Unit cost is HIGH** — active pharmaceutical ingredients, specialty chemicals
4. **Holding rate is MODERATE** — not so high that carrying grouped stock is prohibitive
5. **Demand spikes are at least 5–10× surrounding small periods**

### Industries Where LUC Dominates

| Industry | Why LUC Wins |
|----------|-------------|
| **Pharmaceutical** | GMP changeovers are expensive; hospital tender spikes are large |
| **Specialty Chemicals** | Reactor changeovers + large industrial customer orders |
| **Aerospace Components** | Very high setup cost per production run + infrequent large orders |
| **Industrial Gases** | Pipeline purge cost + large contracted delivery quantities |
| **Food Additives** | CIP cleaning cost + food manufacturer bulk orders |

### LUC vs LTC: The Precise Difference

| Criterion | LTC | LUC |
|-----------|-----|-----|
| Stop rule | Cumulative holding ≥ setup cost | Adding next period increases unit cost |
| Sensitivity to spike size | Ignores spike magnitude | Directly benefits from large spikes |
| Behaviour before a large order | Stops if prior small orders fill threshold | Continues if large order drops unit cost |
| Result with uneven demand | Often stops too early | Captures the large batch naturally |

---

## MRP Table Format (Academic Standard)

Each table contains:

| Week | Gross Requirement | Scheduled Receipt | Projected Available Balance | Net Requirement | Planned Order Receipt | Planned Order Release |
|------|-------------------|-------------------|-----------------------------|-----------------|----------------------|----------------------|

Plus `decision_explanation` column in exports.

**Key Formulas:**

| Formula | Expression |
|---------|-----------|
| Net Requirement | `max(0, Safety Stock − (PAB_prev + SR − GR))` |
| PAB | `PAB_prev + SR + POR − GR` |
| Weekly Holding Cost | `(Unit Cost × Annual Rate) ÷ 52` |
| LUC Unit Cost | `(Setup Cost + Cum. Holding Cost) ÷ Cum. Quantity` |
| LTC Group Test | `Cum. Holding < Setup Cost` → include |
| LUC Group Test | `New Unit Cost < Prev Unit Cost` → include |

---

## Cost Formula Reference

| Cost Component | Formula |
|---------------|---------|
| Ordering Cost | `Orders Placed × Setup Cost` |
| Holding Cost | `Σ(max(PAB_t, 0) × Weekly Holding Cost)` |
| Total Relevant Cost | `Ordering Cost + Holding Cost` |
| Average Inventory | `Mean(max(PAB_t, 0))` |

---

## Dashboard Sections

| Section | Description |
|---------|-------------|
| Business Context | Industry, product, BOM diagram, rationale |
| KPI Summary | Total cost, orders, avg inventory by technique |
| Parameter Table | All items with derived weekly holding cost and EOQ reference |
| MRP Tables | Academic-format tables with LUC/LTC decision logs |
| Inventory Graphs | PAB over time per item × technique |
| Cost Comparison | Stacked ordering vs holding cost bars |
| LUC Unit Cost Graph | Unique to LUC — shows unit cost trajectory per group |
| Scenario Sweep | Heatmap + line sweep — LUC dominance map |
| Scenario Table | Business-logic explanations per scenario |
| Business Interpretation | Auto-generated paragraphs, pharma context |
| Final Recommendation | Item-by-item technique recommendation |
| Export | Full ZIP with all CSVs + decision explanations |

---

## Files

| File | Purpose |
|------|---------|
| `app.py` | Full Streamlit dashboard (~1,700 lines) |
| `requirements.txt` | Python dependencies |
| `README.md` | This file |

---

## Dashboard Design

Deliberately different from the electronics LTC dashboard:

| Feature | Electronics Dashboard (LTC) | This Dashboard (LUC) |
|---------|---------------------------|---------------------|
| Theme | Dark (#0d1117 background) | Light (#eef2f7 background) |
| Primary colour | Orange (#f97316) | Teal (#0f766e) |
| Accent | Blue | Amber (#b45309) for LUC |
| Display font | Syne (sans-serif geometric) | Fraunces (serif editorial) |
| Body font | DM Sans | Epilogue |
| Sidebar | Dark with orange accents | Deep teal (#134e4a) |
| Card style | Bordered glow | Subtle shadow, clean white |
| Industry feel | Industrial/tech | Clinical/pharmaceutical |

---

## Academic References

- Berry, W.L. (1972). Lot sizing procedures for requirements planning systems.
- Heizer, J., Render, B., *Operations Management*, Pearson.
- Chase, Aquilano, Jacobs, *Production and Operations Management*, McGraw-Hill.
- Silver, E.A., Meal, H.C. (1973). A heuristic for selecting lot size quantities.

# D2C Customer Retention & Unit Economics Strategy
**Optimizing Customer Lifetime Value (CLV), Margin Erosion, and Promo-Dependency Across a $6.15M Transaction Dataset**
----- above is covered in the dashboard in the repo.

## **Executive Summary**
In D2C e-commerce, top-line revenue growth often masks severe unit economic degradation. This project analyzes **$6.15M in transaction history** to diagnose gross margin erosion caused by blanket promotional strategies. 

By integrating **Python feature engineering**, **ANSI-SQL window functions**, and **Power BI executive diagnostics**, this case study isolates customer quality from raw transaction volume. The analysis reveals an annual **$531K margin erosion gap** driven by a flat ~43% discount dependency across all customer tiers—meaning high-value brand advocates are being heavily subsidized with discounts they do not need to convert. 

To resolve this, we formulated a **90-Day Promo Sunset Strategy** and an Ideal Customer Profile (ICP) acquisition roadmap projected to recapture **$350K+ in net gross margin** while stabilizing long-term retention through category bundling.

---

## **Key Strategic Findings**

* **The Revenue Pareto Principle:** The top 34% of shoppers ("High-Value Brand Advocates") generate **62.5% of total revenue ($3.85M)**, while Mid-Tier Regulars account for $1.70M and Low-Value Bargain Hunters contribute just $0.60M.
* **The Promo-Dependency Trap:** Discount usage remains completely flat at **~43% across all three tiers**. Subsidizing High-Value Advocates with site-wide flash sales erodes **$531K annually** without incrementally improving customer loyalty or lifetime spend.
* **Geographic Expansion Targets:** Regional CLV analysis reveals high-margin growth opportunities in under-penetrated markets like **Arizona ($2,001 average CLV)** and Michigan, where organic spend is high and discount reliance sits below 39%.
* **High-Retention Entry Hooks:** Product category funnels indicate that **Accessories (26.73 average transactions)** and **Footwear (26.23)** drive the highest repeat purchase volume, outperforming one-off outerwear purchases.

---

## **Technical Methodology & Architecture**

### **1. Python Feature Engineering & Model Validation (`01_Python_Feature_Engineering.ipynb`)**
To segment customers without falling into target leakage traps, we engineered and tested two competing loyalty frameworks:
* **Model A ($r = 0.9951$ with CLV):** Calculated as $\text{Spend} \times \log(1 + \text{Transactions})$. While statistically correlated with spend, this model was rejected due to target leakage—it acted as a monotonic transformation of raw revenue and failed to distinguish between organic full-price buyers and volume-heavy discount hunters.
* **Model B ($r = 0.9140$ with CLV) [SELECTED]:** Designed to intentionally decorrelate retention scoring from promo-driven volume by applying discount dependency penalties and VIP subscription boosts. 
* **Spend-Parity Cohort Validation:** To prove Model B's superiority, we ran a control test isolating shoppers within an identical financial spend bracket ($1,000–$1,500). Within this exact tier, Model A scored all shoppers equally, whereas Model B successfully awarded **VIP Subscribers a +14.2% higher loyalty rating**, validating its ability to isolate true customer quality.

### **2. SQL Analytical Suite (`02_SQL_Analytical_Queries.sql`)**
Formulated 5 production-grade ANSI-SQL queries utilizing Common Table Expressions (CTEs), window functions (`ROW_NUMBER`, `RANK`, `SUM OVER`), and conditional aggregations to:
* Quantify tier-by-tier revenue contribution and margin erosion.
* Isolate state-level CLV performance to identify regional marketing arbitrage opportunities.
* Map multi-touch conversion funnels across product categories.

### **3. Power BI Executive Diagnostics (`03_D2C_Retention_Dashboard.pbix`)**
Designed a interactive, 4-panel C-suite diagnostic dashboard mapped to a 2x2 grid:
* **Panel 1 (Top-Left):** Revenue distribution pyramid by customer tier.
* **Panel 2 (Bottom-Left):** Promo dependency matrix sorted by value tier to expose flat discount usage.
* **Panel 3 (Top-Right):** Geographic CLV heat map isolating high-opportunity states.
* **Panel 4 (Bottom-Right):** Product category retention bars sorted descending by repeat transaction volume.

---

## **Strategic Recommendations: The 90-Day Promo Sunset Plan**

| Phase | Timeline | Strategic Action | Projected Commercial Impact |
| :--- | :--- | :--- | :--- |
| **Phase 1: Soft Tapering** | Days 1–30 | Reduce site-wide flash discounts from 30% to 15%; introduce threshold logic (e.g., free shipping over $100). | Eliminates immediate margin bleed on High-Value Advocates; ~$120K gross margin recovery. |
| **Phase 2: Category Bundling** | Days 31–60 | Replace standalone discounts with high-retention product bundling (lead ad creatives with Accessories and Footwear). | Stabilizes transaction volume; shifts acquisition focus to repeat-purchase anchors. |
| **Phase 3: VIP Perk Replacement** | Days 61–90 | Launch VIP subscriber tiers offering early product drop access and priority shipping instead of price reductions. | Recaptures **$350K+ in total net margin** with only a projected ~12% volume dip among unprofitable bargain hunters. |

---

## **Repository Structure**

```text
├── 01_Python_Feature_Engineering.ipynb   # Data cleaning, feature engineering, and spend-parity validation
├── 02_SQL_Analytical_Queries.sql         # 5 ANSI-SQL queries (CTEs, window functions, margin analysis)
├── 03_D2C_Retention_Dashboard.pbix       # Interactive 4-panel Power BI desktop file
├── 04_Executive_Presentation_Deck.pdf    # 6-slide management consulting presentation deck
└── README.md                             # Project documentation and strategic summary

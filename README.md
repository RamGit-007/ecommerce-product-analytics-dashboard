# E-Commerce Product Analytics Dashboard

An interactive Power BI dashboard designed to track and analyze 25,000+ e-commerce user sessions, monitoring critical product metrics including DAU, MAU, AOV, Conversion Rate, Stickiness Ratio, and Churn Rate.

![Dashboard Preview](dashboard_preview.png)

## Project Overview & Core Metrics

* **Platform Stickiness (DAU/MAU):** Evaluated daily vs. monthly active user baselines to measure overall platform habituation and retention.
* **Conversion Rate (%):** Tracked completed transactions against total session logs to identify user drop-offs.
* **Average Order Value (AOV):** Monitored average transaction values across device types, payment channels, and geographic regions.
* **Cart Abandonment Rate (%):** Analyzed drop-off patterns during final checkout steps across payment gateways.

---

## Key Business Insights & Strategic Findings

* **Platform Retention & Engagement:** Achieved a **Stickiness Ratio (DAU/MAU) of ~84.6%**, indicating exceptionally high daily recurring usage among active platform users.
* **Checkout Bottlenecks & Payment Friction:**
  * Cart abandonment remains consistent across major payment channels (~65%), with higher drop-offs observed during **Cash on Delivery (COD)** and manual **Bank Transfer/Net Banking** options.
  * Digital wallet and UPI payment methods demonstrated higher checkout completion rates due to lower transactional friction.
* **Geographical & Regional Performance:**
  * **City-level Revenue Trends:** City 1 and City 0 generated peak Net Revenue contributions, maintaining stable Average Order Values (**~$2.15K - $2.18K**).
  * High-performing cities showed conversion rates upwards of **26% - 33%**, whereas lower-tier regions lagged at **15%**, highlighting opportunities for targeted regional marketing campaigns.
* **Device Utilization:** Desktop sessions accounted for the largest share of total Net Revenue, though mobile sessions represented steady top-of-funnel traffic growth.

---

## Data-Driven Recommendations

1. **Optimize Checkout Flow:** Streamline mobile payment gateway integrations (specifically UPI and one-click digital wallets) to reduce the ~65% cart abandonment drop-off rate.
2. **Targeted Regional Campaigns:** Reallocate marketing budget toward top-converting regions (City 1 & City 0) while introducing localized promotional offers in underperforming cities to raise baseline conversion rates above 20%.
3. **Cross-Selling & Basket Size:** Implement dynamic cross-selling prompts during checkout to push Average Order Value (AOV) past the $2.5K threshold across all device types.

---

## Repository Files

* `Product Metrics Dashboard.pbix` - Interactive Power BI desktop analytics report.
* `Ecommerce.csv` - Transactional session dataset containing 25,000+ user logs.
* `dashboard_preview.png` - Preview screenshot of the Power BI dashboard canvas.
* `README.md` - Technical overview, metric specifications, and key business insights.

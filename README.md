# Freight-Pricing-Yield-Engine
End-to-end freight pricing model and analytics dashboard built to optimize margins, mitigate fuel risk, and audit logistics profitability.
# 🚛 Executive Logistics & Rate Optimization Dashboard

*An end-to-end business intelligence tool designed to audit freight profitability, analyze fuel surcharge sensitivity, and dynamically generate optimized shipping rates.*

![Executive Dashboard Main View](Dashboard1.png)

---

## 🎯 Business Objective
In the highly volatile freight and logistics industry, protecting profit margins requires real-time visibility into lane performance and dynamic pricing models. This project was developed to solve three core operational challenges:
1.  **Auditing Profitability:** Identifying unprofitable freight lanes, customers, and commodities.
2.  **Mitigating Fuel Risk:** Tracking fuel surcharge sensitivity to protect yields against market volatility.
3.  **Dynamic Spot Quoting:** Empowering sales and logistics teams with an instant rate optimization calculator to secure profitable new business.

---

## ⚙️ Key Features & Methodologies

### 1. Dynamic Rate Optimization Engine
Built a dynamic pricing calculator that factors in distance, weight, current fuel prices, and driver costs. The model calculates the exact required revenue to hit a custom target margin, outputting precise Rate Per Mile (RPM) and Rate Per Pound figures. 

![Rate Optimization Calculator](Dashboard7.png)

The underlying pricing logic relies on the following margin optimization formula:

$\text{Required Revenue} = \frac{\text{Estimated Total Cost}}{1 - \text{Target Margin}}$

### 2. Strategic Yield & Risk Analysis
Developed a **Fuel Surcharge Sensitivity Matrix** to act as an automated risk identification tool. By running scenario analyses on fuel price fluctuations, the matrix predicts the implied margin degradation, allowing for proactive adjustments to base rates or surcharges before profitability drops below acceptable thresholds.

![Strategic Yield & Risk Analysis](Dashboard3.png)

### 3. Lane & Commodity Auditing
Processed and aggregated granular shipment data to track over **$33.4M in total profit across 30,000 shipments**. The dashboard includes automated pivot analysis to isolate performance by:
* **Top 10 Freight Lanes:** Highlighting top-performing routes (e.g., Edmonton $\rightarrow$ Toronto).
* **Commodity Profiles:** Balancing yield across Chemicals, Electronics, Food, Machinery, and Retail sectors.
* **Customer Scorecards:** Providing clear visibility into Total Revenue vs. Average Margin per client.

![Lane and Customer Performance](Dashboard2.png)

---

## 📂 Data Architecture & Model Structure

**`Logistics_Yield_and_Rate_Optimization_Model.xlsx`**
The core interactive workbook containing 30,000 sanitized shipment records, data aggregation layers, and the automated front-end dashboard.

*   **`Raw_Data` (The Foundation):** Contains the foundational dataset of shipment logs tracking *Distance, Weight, Origin/Destination, Fuel Price, Driver Cost,* and *Revenue Per Mile (RPM).*
*   **`Calculations` & Analysis Sheets (The Logic Layer):** Houses the intermediate Power Query and pivot structures. This layer aggregates the raw data to calculate essential logistics KPIs such as Total Profit, Profit Margin %, Fuel Cost % of Revenue, and Monthly Yield trends.
    *   *See Commodity Aggregation:* ![Commodity Profitability](Dashboard5.png)
    *   *See Lane Aggregation:* ![Lane Profitability](Dashboard6.png)
    *   *See Monthly Trends:* ![Monthly Profit Performance](Dashboard4.png)
*   **`Rate Optimization Calculator` (The Tool):** A standalone dynamic model allowing end-users to input specific trip parameters to output precise, profitable billing rates.
*   **`Dashboard` & `Yield Analysis` (The Presentation):** The executive front-end view compiling backend calculations into interactive visuals.

---

## 📊 Key Business Insights
* **Margin Stability:** Despite average fuel prices fluctuating between $1.57 and $1.64 per gallon over the tracking period, the network profit margin was successfully maintained at a strict **41.7%**.
* **Highest Yielding Commodities:** Machinery and Electronics are the most profitable sectors, both maintaining margins above 41.7%.
* **Strategic Routing:** The Edmonton $\rightarrow$ Winnipeg and Edmonton $\rightarrow$ Toronto lanes generate the highest overall profit volume, but require close monitoring of driver costs to maintain their >41.5% margins.

---

## 🛠️ Technical Stack
* **Data Aggregation & Cleaning:** Power Query / Advanced Excel
* **Data Modeling:** Pivot Tables, Relational Data Mapping
* **Visualization & UI:** Excel Dashboarding, Conditional Formatting, Dynamic Charting
* **Analytics:** Scenario Analysis, Margin Optimization Formulas

> **Disclaimer:** *All customer names, exact freight rates, and proprietary company data in this repository have been fully randomized and sanitized for public portfolio demonstration purposes.*

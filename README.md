
#  Food Delivery Analytics — End-to-End Data Analysis Project

An end-to-end analytics and machine learning project evaluating a multi-city food delivery business across **10 major Indian cities**, analyzing **100,000 orders** placed between **January 2025 and August 2026** (totaling **₹96.12 Million** in revenue). 

This project uses **Excel (Power Pivot)**, **Power BI**, **Python**, and a **Generative-AI Analyst (Google Gemini)** to diagnose operational bottlenecks, evaluate customer behavior, analyze marketing campaign ROI, and present an evidence-backed executive action plan.

**Author:** Stuti Tripathi · Data Analyst  
**Tools:** Excel (Power Pivot Data Model, Pivot Tables) · Power BI · Python (Pandas, Scikit-learn, Statsmodels, Seaborn) · Google Gemini API · Google Colab  

---

##  Analytics Stack & Tools (In Simple Words)

Rather than using basic spreadsheets or static charts, this project uses a complete end-to-end data stack to turn raw operational records into actionable business decisions:

*  **Excel (Power Pivot & DAX):** Connects all 9 relational tables into a unified star-schema data model. Utilizes 21 custom Pivot Tables and Pivot Charts across 5 dedicated sheets to analyze revenue trends, customer recency, restaurant performance, and campaign numbers.
*  **Power BI (5-Page Interactive Dashboard):** Connects directly to the relational data model (`Food_.pbix`) to deliver a fully interactive executive interface featuring cross-filtering slicers, city heatmaps, delivery scatter plots, performance rankers, and drill-through customer reports.
*  **Python (Pandas, Scikit-learn, Seaborn):** Performs exploratory data analysis (EDA), behavioral customer clustering (K-Means), delivery time driver regression (Random Forest), cancellation anomaly detection, and time-series decomposition.
*  **Generative-AI Analytics Assistant (Google Gemini API):** A natural-language interface that accepts plain-English business questions, dynamically generates and executes Python code against the live dataset, and returns verified data answers without hallucinations.

---

##  Repository File Structure

| File | Tool | Description |
|---|---|---|
| `food.xlsx` | **Excel** | Power Pivot data model connecting 9 tables, featuring 21 pivot tables and charts across 5 sheets (Sales, Customers, Restaurants, Delivery, Marketing). |
| `Food_.pbix` | **Power BI** | Interactive 5-page dashboard: Executive Overview, Customer Intelligence, Restaurant Performance, Delivery Intelligence, and Marketing Intelligence. |
| `Food_Delivery_EDA.ipynb` | **Python** | Notebook containing EDA, K-Means customer segmentation, delivery time driver modeling, cancellation prediction, anomaly detection, and review sentiment analysis. |
| `Food_Delivery_AI_Analyst.ipynb` | **Gen-AI** | Conversational analytics assistant powered by Google Gemini API that runs validated Pandas queries directly on the live data. |
| `Business_Insights.md` | **Markdown** | Comprehensive executive memo detailing business problem diagnoses, evidence, root-cause testing, and strategic management recommendations. |

---

##  Database Architecture (9 Relational Tables)

The dataset contains **9 linked relational tables** (~1.4 million rows total) organized in a star-schema data model centered on the `orders` fact table:

              [ customers ]
                    │
                    ▼
[ restaurants ] ──► ( ORDERS ) ◄── [ riders ] │ ┌────────────────┼────────────────┬────────────────┐ ▼                ▼                ▼                ▼ [ order_items ]    [ payments ]  [ delivery_tracking ]  [ customer_reviews ]


##  Data Understanding & Quality Audit Log

Before performing analysis or building dashboards, all 9 relational tables were audited for data integrity, grain consistency, schema alignment, and business rule validity.

### 1. Data Integrity & Verification Audit

| Data Quality Check | Audit Finding | Decision & Action | Business Justification |
| :--- | :--- | :--- | :--- |
| **Missing / Null Values** | Checked across all 9 tables. | **0 missing values found** (100% complete records). | Confirmed data completeness across all transactions, profiles, and logs. |
| **Duplicate Records** | Checked for exact row duplicates & PK duplicates. | **0 duplicates found** across primary keys (`order_id`, `customer_id`, etc.). | Verified key uniqueness and relational integrity. |
| **Outlier Detection** | Extreme delivery times up to **147 minutes** (IQR upper threshold: **99.5 min**). | Flagged extreme values (>99.5 min) for operational delay analysis rather than deleting. | Delivery delays represent genuine operational bottlenecks, not data entry errors. |
| **Business Rule Reconciliation** | Verified financial columns: `order_total` vs. `gross_food_value - discount_amount + delivery_fee + tax_amount`. | Reconciled rounding across currency fields. | Ensures exact financial sum alignment across Excel Power Pivot and Power BI. |
| **Recency & Date Audit** | Evaluated customer recency bands (Active, Warning, At Risk, Inactive). | Set reference benchmark to the last platform order date (**August 2026**). | Ensures accurate customer retention and drop-off metrics. |
| **Table Grain Aggregation** | Joining tracking, payment, and review logs expanded 100k orders into multi-row joins during EDA. | Aggregated detail tables back to a 1-row-per-order grain before computing totals. | Prevents artificial inflation of order volumes, revenue, and customer frequencies. |

---

### 2. Feature Engineering & Derived Columns

To support downstream analytics in Excel, Power BI, and Python, the following derived columns were calculated:

* **`order_month` & `order_week`:** Extracted from `order_datetime` to analyze monthly revenue trends and seasonality.
* **`delivery_delay_flag`:** Binary flag set to `1` if `total_delivery_time_min > 45` minutes to track service failures.
* **`revenue_per_order`:** Net platform food revenue (`order_total - delivery_fee - tax_amount`).
* **`customer_tenure`:** Months elapsed between `signup_date` and `order_datetime`.
* **`rider_tenure`:** Months active from `joining_date` to order execution.
* **`review_turnaround_time`:** Duration between `order_datetime` and `review_datetime`.
### Table Schema Breakdown

| Table | Rows | Primary Key | Foreign Keys | Grain / Description |
|---|---|---|---|---|
| `orders` | 100,000 | `order_id` | `customer_id`, `restaurant_id`, `rider_id` | **Central Fact Table:** Order timing, value, discounts, delivery times, status. |
| `customers` | 10,000 | `customer_id` | — | Customer profile, city, segment, acquisition channel, preferred cuisine. |
| `restaurants` | 500 | `restaurant_id` | — | Restaurant details, cuisine, rating, average prep time, commission rate. |
| `riders` | 1,000 | `rider_id` | — | Rider experience, vehicle type, rating, joining date. |
| `order_items` | ~245,000 | `order_item_id` | `order_id` | Product line items per order, quantity, unit price, line totals. |
| `payments` | 100,000 | `payment_id` | `order_id` | Payment method, fee structure, transaction status, refund amounts. |
| `delivery_tracking` | ~350,000 | — | `order_id`, `rider_id` | Event-level delivery timeline (accepted, picked up, delivered). |
| `customer_reviews` | 70,000 | `review_id` | `order_id`, `customer_id`, `restaurant_id` | Overall, food, and delivery ratings with free-text customer reviews. |
| `marketing_campaigns`| 500 | `campaign_id` | — | Campaign budget, target segment, impressions, clicks, attributed spend/ROI. |

---

##  Power BI Interactive Dashboard Architecture (`Food_.pbix`)

The Power BI report consists of a central **Navigation Home Page** connected to **5 specialized analytical pages**, providing interactive drill-down capabilities for business leaders:

                      ┌───────────────────────────┐
                      │   Home Navigation Page    │
                      └─────────────┬─────────────┘
                                    │
  ┌──────────────────┬──────────────┼──────────────┬──────────────────┐
  ▼                  ▼              ▼              ▼                  ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐ │ 1. Executive│   │ 2. Customer │   │3. Restaurant│   │ 4. Delivery │   │ 5. Marketing│ │  Overview   │   │ Intelligence│   │ Performance │   │ Intelligence│   │ Intelligence│ └─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘

###   Executive Overview
* **Core Scorecard Cards & KPIs:** Total Orders (**100,000**), Total Gross Revenue (**₹96.12M**), Average Order Value (**₹961.21**), Active Customers (**41,101**), Platform Cancellation Rate (**~0.7%**), Average Delivery Time (**54.4 min**), and Average Rating (**4.07/5**).
* **Key Visualizations:**
  * **Sales Trend:** Monthly revenue line chart showing revenue stability between ₹4.41M and ₹5.01M.
  * **Geographic Distribution:** Interactive 10-city map and treemap highlighting top order hubs (Mumbai: 11,913 orders, Pune: 11,619, Bengaluru: 10,982).
  * **Time & Payment Mix:** Peak (17:00–20:59) vs. Non-Peak hour revenue split, Weekday vs. Weekend order distribution, and Payment Method donut chart.
* **Interactive Slicers:** Global Date Range and City Slicers affecting all visuals on the page.
* **Page Takeaway:** Revenue is concentrated during evening dinner hours (**47.5% of sales**), while city performance is balanced across all 10 hubs.

---

###  Customer Intelligence
* **Segment Analysis:** Breakdown of order volume, revenue share, and AOV across customer segments (**Regular**: 55,562 orders; **Budget**: 19,739 orders; **Premium**: 19,742 orders; **VIP**: 4,957 orders).
* **Demographics & Channels:** Age group histogram, Gender split (Female 48.9%, Male 47.0%, Other 4.1%), and Acquisition Channel revenue chart (Referral: ₹16.26M, Influencers: ₹16.13M, Instagram: ₹16.08M, Google Ads: ₹16.05M).
* **Recency & Retention Health:** Customer recency status matrix (**Active**: 41.1%, **Warning**: 38.8%, **At Risk**: 15.0%, **Inactive**: 3.5%).
* **Interactive Features:** Device Type slicer (Mobile App vs. Web) and **Drill-Through** functionality allowing users to right-click a segment to view individual customer spend profiles.
* **Page Takeaway:** Standard customer segment labels fail to predict customer spend (AOV is uniform at ₹947–₹963 across all segments), requiring behavioral re-segmentation.

---

###   Restaurant Performance
* **Top & Bottom Performers:** Revenue ranker table highlighting top partners (e.g., `REST0412` with ₹247.8K, `REST0110` with ₹235.4K, and `REST0227` with a 4.19 rating).
* **Operational Bottleneck Visuals:** Scatter plot comparing average kitchen preparation time against order cancellation volume, illustrating that high-cancellation restaurants average **43.4 minutes prep time** (vs. 31.9 min platform average).
* **Chain vs. Independent Analysis:** Performance breakdown comparing chain restaurants against standalone outlets across cuisine categories.
* **Interactive Slicers:** City, Cuisine Type (Desserts, Continental, Street Food, etc.), and Rating Range slicers.
* **Page Takeaway:** Order cancellations are concentrated within a small subset of slow-prep kitchens, directly impacting high-revenue partners like `REST0412`.

---

###  Delivery Logistics & Intelligence
* **Delivery Timeline Drivers:** Delivery time trend by hour of the day, showing delays peaking at **59.6 minutes** during evening peak hours (17:00–20:59).
* **Weather Impact Matrix:** Matrix visual measuring delivery duration across weather conditions (**Clear/Cloudy**: 52.2 min; **Rain/Storm**: 60.5 min — a +8.5 minute delay).
* **Courier & Distance Analytics:** Courier vehicle type mix (Bikes, Scooters, EVs), rider rating performance summary table, and Distance vs. Time scatter plot (average distance: 4.36 km).
* **Page Takeaway:** Kitchen preparation time accounts for **59% of total delivery time** (~32 out of 54 minutes), proving that logistics delays are driven primarily by restaurant prep rather than courier transit.

---

### Marketing Intelligence
* **Campaign Attributed Performance:** Spend vs. Attributed Revenue column chart, order volume ranker per campaign (**Weekend Feast**: 307,672 orders; **Lunch Saver**: 219,546 orders; **Late Night Deals**: 211,898 orders).
* **Discount & Channel ROI:** Discount Band vs. Revenue chart, Blended ROI comparison across channels (Social, Search, Referral, Email), and Target Segment response donut charts.
* **Interactive Controls:** Campaign selector dropdown and interactive spend-vs-revenue slider.
* **Page Takeaway:** Campaign attribution logic over-counts orders (1.58M attributed vs. 100K actual), requiring multi-touch attribution recalibration to measure true net incremental ROI.

---

##  Comprehensive Analysis & Business Findings

### 1.  Sales & Revenue Dynamics
* **Revenue Stagnation:** Total platform revenue reached **₹96.12M** across **100,000 orders** with an Average Order Value (AOV) of **₹961.21**. Monthly sales remained flat between ₹4.41M and ₹5.01M, yielding a year-over-year growth of only **+0.6%** (Jan–Aug 2026 vs Jan–Aug 2025).
* **Dinner Concentration:** **47.5% of total platform revenue** (₹45.7M) is generated during evening dinner hours (17:00–20:59). The 18:00 hour alone generates **₹12.8M**. Off-peak morning hours (08:00–12:00) produce only ~₹2.7M–₹2.8M per hour.
* **Cuisine Drivers:** **Desserts** (₹10.71M), **Continental** (₹9.70M), **Street Food** (₹9.25M), **North Indian** (₹9.20M), and **Healthy** (₹8.57M) generate the highest gross sales. Lowest sellers include Burgers (₹6.40M) and Biryani (₹6.49M).
* **Weekend vs. Weekday:** Weekend orders account for **28.8% of total volume** (28,819 orders, ₹27.72M revenue). Daily order volume is nearly identical (~14,410 orders/day on weekends vs ~14,236 orders/day on weekdays).

### 2.  Customer Intelligence & Segmentation
* **Top Spenders:** The top 20 customers spent between ₹21.8K and ₹25.8K each (₹459.5K combined), led by `CUST07186` (₹25,810) and `CUST08988` (₹24,911). High-value customers order evenly throughout the week.
* **Segment Value Uniformity:** Assigned customer labels fail to predict order value: AOV is **₹963** (Regular), **₹961** (Budget), **₹959** (Premium), and **₹947** (VIP). Surprisingly, VIP customers display the lowest AOV.
* **Customer Retention Health:** Order recency tracking reveals that **41%** of orders belong to Active customers, **38.8%** to Warning customers, **15.0%** to At Risk customers, and **3.5%** to Inactive customers.
* **Acquisition Channels:** Customer acquisition channels show balanced revenue distribution across Referral (₹16.26M), Influencer (₹16.13M), Instagram (₹16.08M), Google Ads (₹16.05M), Email (₹16.01M), and Organic (₹15.60M).

### 3.  Restaurant Performance & Operations
* **Top Revenue Generators:** The top 10 restaurants each generate ₹226K–₹248K (1.3x platform average). Top performers include `REST0412` (₹247.8K), `REST0110` (₹235.4K), and `REST0227` (₹234.2K, leading rating at 4.19).
* **Cancellation Clustering:** Order cancellations (~0.7% overall) are concentrated in a small group of slow-prep partners. The 10 worst-cancelling restaurants account for **198 cancelled orders** and average **43.4 minutes kitchen prep time** vs the **31.9-minute platform average**.
* **High-Value Impact:** Major revenue generators `REST0412` (24 cancellations) and `REST0247` (18 cancellations) are among the worst cancellers, indicating operational friction at high-volume partners.

### 4.  Delivery Logistics & Bottlenecks
* **Platform Delivery Average:** Average total delivery time is **54.4 minutes** across all 10 cities (city averages vary by less than 30 seconds: 54.25–54.68 min).
* **Peak & Weather Impact:** Peak-hour orders take **59.6 minutes** vs **50.0 minutes** off-peak (+9.6 min delay). Adverse weather (rain, heavy rain, storm) adds an extra **+8.5 minutes** (60.5 min vs 52.2 min in clear weather).
* **Kitchen Prep Bottleneck:** Kitchen prep time (31.9 min) accounts for **59% of total delivery time**, whereas courier travel time accounts for 22.2 min.

### 5.  Marketing & Campaign Performance
* **Top Campaigns by Volume:** **Weekend Feast** (307,672 attributed orders, ₹149.1M revenue) and **Lunch Saver** (219,546 attributed orders, ₹102.7M revenue) generated the highest overall volume.
* **Attribution Over-Reporting:** Marketing attribution tables report 1.58M attributed orders and ₹759M attributed revenue against 100K actual orders and ₹96M actual revenue, indicating multi-touch over-counting in campaign logs.

---

##  Generative-AI Analytics Assistant Pipeline

The project features an automated **Natural Language Q&A Assistant** built with the Google Gemini API (`Food_Delivery_AI_Analyst.ipynb`):

┌─────────────────────────┐     ┌───────────────────────────┐     ┌───────────────────────────┐ │ User Asks Plain-English │ ──► │ Gemini Translates Intent  │ ──► │ Code Executes on Live     │ │ Business Question       │     │ to Executable Python      │     │ DataFrames (No Hallucination)│ └─────────────────────────┘     └───────────────────────────┘     └───────────────────────────┘

1. **Schema Context Injection:** Loads all CSV files into a dictionary of DataFrames and passes the 9-table schema and relationship dictionary to Gemini.
2. **Code Generation & Validation:** Gemini translates the plain-English question into clean Pandas code.
3. **Sandboxed Execution:** Executes code directly on the actual data to extract exact numerical results.
4. **Verified Response:** Returns verified data tables and plain-language executive summaries.

*Example:* Querying `"TOP 5 CITIES BY ORDER VOLUME"` returns **Mumbai (11,913)**, **Pune (11,619)**, **Bengaluru (10,982)**, **Ahmedabad (9,872)**, and **Chennai (9,759)**.

---

##  Three Major Operational Problems Identified

### Problem 1 — Delivery Delays Spike During Peak Revenue Hours
* **Evidence:** Delivery time averages **54.4 minutes**. Peak-hour orders take **59.6 min** (+19% delay), and rain/storms push delivery times to **60.5 min** (+16% delay). Because **47.5% of revenue** is earned during peak dinner hours, delivery friction directly impacts customer experience during peak monetization windows.
* **Root Cause:** Kitchen prep time (31.9 min) constitutes **59% of total delivery time**. Delivery speed cannot be solved by courier management alone.

### Problem 2 — Slow Kitchen Prep Drives Concentrated Order Cancellations
* **Evidence:** The 10 restaurants with the highest cancellation counts account for **198 failed orders** and average **43.4 minutes prep time** (+36% above platform average). High-revenue partners `REST0412` and `REST0247` are heavily impacted.

### Problem 3 — Growth Plateau & Flawed Marketing Attribution
* **Evidence:** Year-over-year monthly revenue growth has stalled at **+0.6%**. Assigned customer segment labels show virtually zero spend differentiation (AOV ₹947–₹963). Marketing attribution data over-counts orders by 15x (1.58M attributed vs 100K real orders), distorting campaign ROI evaluation.

---

##  Strategic Management Recommendations

1.  **Optimize Peak & Bad Weather Courier Capacity (Immediate Priority):**
   * Introduce rider incentives and targeted fleet additions between 17:00 and 21:00 and during rainfall.
   * Deploy dynamic, weather-adjusted Estimated Time of Arrival (ETA) displays in the customer mobile app to set realistic expectations.

2.  **Enforce Kitchen Prep-Time Service Level Agreements (SLAs):**
   * Establish a **35-minute maximum prep-time SLA** for high-cancellation restaurants (`REST0068`, `REST0412`, `REST0383`, `REST0313`).
   * Pause promotional campaigns for slow-prep kitchens during peak hours to prevent kitchen overload.

3.  **Reactivate At-Risk Customers & Fix Attribution Models:**
   * Launch targeted win-back promotions for the **53.8% of customers** in "Warning" (38.8%) and "At Risk" (15.0%) recency bands.
   * Shift promotional discounting toward off-peak hours (08:00–12:00) to smooth demand throughout the day.
   * Recalibrate multi-touch marketing attribution logic to base campaign budget decisions on true net incremental orders.

---

.

---


# 🍔 Food Delivery Analytics — End-to-End Data Project

Welcome to the **Food Delivery Analytics Project**! This repository contains a full end-to-end data analysis of a multi-city food delivery platform operating across **10 major cities in India**. 

The dataset tracks **100,000 real orders** placed between **January 2025 and August 2026** (totaling **₹96.12 Million** in gross revenue), spread across **9 relational tables** with over 1.4 million data points.

---

## 🛠️ Tools & Technologies Used (In Simple Words)

We used a combination of traditional data tools, analytics platforms, code, and Artificial Intelligence to analyze this dataset:

* 📊 **Microsoft Excel (Power Pivot & Pivot Tables):** Used as the initial modeling tool to connect all 9 tables, calculate key numbers, and build 21 custom Pivot Tables and Pivot Charts to spot trends quickly.
* 📈 **Power BI:** Used to convert raw data into interactive visual dashboards with clickable filters, city maps, and executive summaries.
* 🐍 **Python (Pandas, Seaborn, Scikit-learn):** Used for advanced data cleaning, statistical testing, finding customer groups (K-Means Clustering), predicting cancellations, and detecting delivery anomalies.
* 🤖 **Google Gemini API (Generative AI Analyst):** A smart AI assistant that lets users ask questions in plain English (e.g., *"Which city has the most orders?"*), automatically writes Python code in the background, and gives exact, real-time answers.

---

## 📂 Repository File Structure

| File | What it Contains |
|---|---|
| `food.xlsx` | **Excel Workbook:** Power Pivot data model + 21 Pivot Tables & Charts across 5 sheets (Sales, Customers, Restaurants, Delivery, Marketing). |
| `Food_.pbix` | **Power BI Dashboard:** Interactive 5-page dashboard with executive overview, customer demographics, and delivery tracking. |
| `Food_Delivery_EDA.ipynb` | **Python Analytics Notebook:** Exploratory analysis, machine learning models (clustering, prediction), and statistical driver modeling. |
| `Food_Delivery_AI_Analyst.ipynb` | **Gen-AI Assistant Notebook:** Natural-language query interface powered by Google Gemini. |
| `Business_Insights.md` | **Executive Memo & Findings:** Detailed documentation of business questions, findings, and strategic guidance. |

---

## 🗄️ Database Architecture (9 Relational Tables)

The data is structured as a **Star-Schema**, centered around the `orders` fact table:

              [ customers ]
                    │
                    ▼
[ restaurants ] ──► ( ORDERS ) ◄── [ riders ] │ ┌────────────────┼────────────────┬────────────────┐ ▼                ▼                ▼                ▼ [ order_items ]    [ payments ]  [ delivery_tracking ]  [ customer_reviews ]

* **Core Dimension Tables:** `customers` (10,000), `restaurants` (500), `riders` (1,000), `marketing_campaigns` (500).
* **Central Fact Table:** `orders` (100,000 orders, ₹96.12M value).
* **Transactional Detail Tables:** `order_items` (~245k lines), `payments` (100k), `delivery_tracking` (~350k events), `customer_reviews` (70k reviews).

---

## ❓ Business Questions Answered

This project evaluates performance across 5 key operational pillars:

### 1. 💰 Sales & Revenue Trends
* *What is our overall revenue performance?* Flat at ~₹4.7M–₹5.0M per month (+0.6% YoY growth).
* *When do customers order the most?* Dinner hours (17:00–20:59) bring in **47.5% of total revenue** (peak at 18:00 with ₹12.8M).
* *Which food categories sell best?* **Desserts** (₹10.71M), **Continental** (₹9.70M), and **Street Food** (₹9.25M) lead total sales.

### 2. 👥 Customer Intelligence & Behavior
* *Who are our highest-spending customers?* Top 20 customers spent between ₹21.8K and ₹25.8K each, ordering consistently throughout the week.
* *Do customer segments spend differently?* Average Order Value (AOV) is nearly identical across all segments (₹947 to ₹963 for Budget, Regular, Premium, and VIP).
* *Are customers dropping off?* **41%** of customers are "Active", **38.8%** are in the "Warning" band, and **15%** are "At Risk" of leaving.

### 3. 🍳 Restaurant Performance & Quality
* *Which restaurants generate the highest revenue?* Top partners like `REST0412` (₹247.8K) and `REST0110` (₹235.4K) earn 1.3x the average restaurant revenue.
* *What causes order cancellations?* Cancellations concentrate in a small group of restaurants with **unusually long kitchen preparation times** (averaging 43.4 minutes vs. the 31.9-minute platform average).

### 4. 🛵 Delivery Efficiency & Bottlenecks
* *How long does delivery take on average?* **54.4 minutes** platform-wide across all 10 cities.
* *What slows deliveries down?* **Peak dinner hours** add +9.6 minutes (59.6 min vs. 50.0 min off-peak). **Rain/storms** add another +8.5 minutes.
* *Is travel or cooking the main bottleneck?* Kitchen prep time accounts for **59% of total delivery time** (~32 out of 54 minutes).

### 5. 🎯 Marketing & Campaign ROI
* *Which campaigns drive the most orders?* **Weekend Feast** (307k attributed orders) and **Lunch Saver** (219k attributed orders) lead overall volume.
* *Which channels acquire the best customers?* Referral (₹16.26M) and Influencers (₹16.13M) perform best, though all channels are fairly close.

---

## 💡 Key Insights & Major Business Problems

Through our analysis, we identified **3 major operational bottlenecks**:

1. **Peak Hours & Rain Cause Severe Delays:** Deliveries slow down by **19% during peak dinner hours** and **16% during rain storms**. Because dinner generates nearly half of all revenue, this impacts our most valuable customer experiences.
2. **Slow Kitchens Drive Order Cancellations:** Out of 500 restaurants, 10 specific partners account for the vast majority of cancellations because their prep times average **43.4 minutes** (over 11 minutes slower than average).
3. **Stalled Growth & Marketing Attribution Errors:** Monthly sales growth has plateaued (+0.6% year-over-year). Furthermore, existing marketing models over-attribute orders, making campaign ROI metrics unreliable for decision-making.

---

## 🎯 Executive Recommendations (Action Plan)

Based on data evidence, we recommend the following three immediate actions for management:

1. 🛵 **Optimize Peak & Weather Delivery Capacity (Highest Priority):**
   * Introduce surge bonuses for delivery riders between 17:00 and 21:00 and during rainstorms to boost rider availability.
   * Provide dynamic, weather-adjusted Estimated Time of Arrival (ETA) predictions to customers during bad weather.

2. ⏱️ **Enforce Restaurant Prep-Time Standards:**
   * Work directly with the 10 slowest restaurants (`REST0068`, `REST0412`, etc.) to set a strict **35-minute kitchen prep limit**.
   * Temporarily pause aggressive marketing promotions for restaurants that cannot keep up with peak dinner orders.

3. 🔄 **Reactivate At-Risk Customers & Fix Attribution:**
   * Launch targeted **Win-Back Campaigns** for the 53.8% of customers in the "Warning" and "At Risk" recency bands.
   * Use targeted off-peak discounts to shift demand into quiet morning/afternoon hours (08:00–12:00).
   * Recalibrate the marketing attribution logic to accurately measure real campaign ROI before spending further budget.

***

# Korvux Project Analysis & Recommendations

## Project Overview & Analysis

### 1. AI-Based Floor Plan Optimization
**Complexity:** High | **Impact:** High | **AI/ML Depth:** Deep Learning, Computer Vision
- **What it does:** Uses existing floor plans to recommend optimal room configurations
- **Technical challenge:** Requires computer vision for floor plan parsing, constraint optimization, possibly generative models
- **Business value:** Critical for scaling new locations efficiently
- **Data needs:** 41 existing floor plans + desired room mix ratios
- **Skills needed:** CV, optimization algorithms, spatial reasoning

### 2. Revenue per Square Meter Analysis
**Complexity:** Medium | **Impact:** Medium-High | **AI/ML Depth:** Analytics/ML
- **What it does:** Identifies which room types generate highest revenue density
- **Technical challenge:** Data analysis, feature engineering, possibly clustering/segmentation
- **Business value:** Direct revenue optimization insights
- **Data needs:** Revenue data, room sizes, occupancy data
- **Skills needed:** Data analysis, statistical modeling, business intelligence

### 3. Daily Occupancy Optimization (Automation)
**Complexity:** Very High | **Impact:** Very High | **AI/ML Depth:** Reinforcement Learning, Optimization
- **What it does:** Automates manual bed allocation across 26,500 beds
- **Technical challenge:** Complex optimization problem, RL for learning from human decisions, constraint satisfaction
- **Business value:** Massive operational efficiency (replaces 3 employees)
- **Data needs:** Historical allocation decisions, constraints, outcomes
- **Skills needed:** RL, optimization, operations research, systems thinking

### 4. P&L Highlights and Benchmarking
**Complexity:** Medium | **Impact:** Medium | **AI/ML Depth:** Anomaly Detection, Time Series
- **What it does:** Automated financial analysis and anomaly detection across locations
- **Technical challenge:** Time series analysis, anomaly detection, benchmarking algorithms
- **Business value:** Early warning system for financial issues
- **Data needs:** P&L statements across all locations, historical data
- **Skills needed:** Time series analysis, anomaly detection, financial domain knowledge

### 5. Customer Feedback and Complaint Handling
**Complexity:** High | **Impact:** Medium-High | **AI/ML Depth:** NLP, Classification, Possibly RL
- **What it does:** Automates complaint resolution by learning from human handlers
- **Technical challenge:** NLP for understanding complaints, classification, possibly RL for decision-making
- **Business value:** Reduces manual workload, improves response time
- **Data needs:** Historical complaint data, resolution outcomes, employee decision patterns
- **Skills needed:** NLP, text classification, possibly RL, customer service domain knowledge

### 6. Spending and Subscription Monitoring
**Complexity:** Low-Medium | **Impact:** Low-Medium | **AI/ML Depth:** Pattern Recognition, Clustering
- **What it does:** Identifies duplicate/unnecessary subscriptions
- **Technical challenge:** Pattern matching, duplicate detection, cost analysis
- **Business value:** Cost savings, but limited scope
- **Data needs:** Transaction data, subscription records
- **Skills needed:** Data analysis, pattern recognition, financial analysis

### 7. Brand and Social Media Monitoring
**Complexity:** Medium-High | **Impact:** Medium | **AI/ML Depth:** NLP, Sentiment Analysis
- **What it does:** Monitors brand perception across 10 countries
- **Technical challenge:** Multi-language NLP, sentiment analysis, trend detection, social media APIs
- **Business value:** Brand reputation management, market insights
- **Data needs:** Social media data, review platforms, possibly multi-language data
- **Skills needed:** NLP, sentiment analysis, social media APIs, multi-language processing

### 8. Shopping Intelligence – Local Event Monitoring
**Complexity:** Medium | **Impact:** Medium | **AI/ML Depth:** Web Scraping, NLP, Classification
- **What it does:** Monitors events that could impact demand
- **Technical challenge:** Web scraping, event extraction, relevance classification
- **Business value:** Demand planning support
- **Data needs:** Event data sources, historical event-impact correlations
- **Skills needed:** Web scraping, NLP, information extraction

### 9. Shopping Intelligence – Competitive Pricing Alerts
**Complexity:** Medium | **Impact:** Medium-High | **AI/ML Depth:** Web Scraping, Time Series
- **What it does:** Tracks competitor pricing and alerts on lower prices
- **Technical challenge:** Web scraping, price tracking, alert systems
- **Business value:** Competitive intelligence, pricing strategy
- **Data needs:** Competitor pricing data, historical pricing
- **Skills needed:** Web scraping, data pipelines, alerting systems

### 10. Machine Learning–Based Demand Forecasting (PRIMARY FOCUS)
**Complexity:** High | **Impact:** Very High | **AI/ML Depth:** Time Series, ML, Feature Engineering
- **What it does:** Predicts location-level demand using multiple data sources
- **Technical challenge:** Time series forecasting, feature engineering, multi-source data integration, model selection
- **Business value:** Core business function - enables accurate capacity planning and pricing
- **Data needs:** Historical demand, attendance, transportation prices, weather, events, pricing, macro indicators
- **Skills needed:** Time series forecasting, ML, feature engineering, data integration

---

## Strategic Recommendations

### **RECOMMENDED SELECTION:**

#### **Option A: Focused & High-Impact (Recommended)**
1. **#10 - Demand Forecasting (PRIMARY)** ⭐
   - Marked as primary focus
   - Core business function
   - High technical challenge
   - Direct revenue impact
   - Strong ML/AI component

2. **#3 - Daily Occupancy Optimization**
   - Complements demand forecasting perfectly
   - Very high business impact (automates 3 employees)
   - Advanced ML challenge (RL)
   - Shows ability to tackle complex operational problems

**Why this combo:** Demand forecasting predicts *what* demand will be, occupancy optimization determines *how* to allocate resources. They're naturally complementary and show both predictive and operational ML skills.

---

#### **Option B: Comprehensive ML Portfolio**
1. **#10 - Demand Forecasting (PRIMARY)** ⭐
2. **#3 - Daily Occupancy Optimization**
3. **#5 - Customer Complaint Handling**

**Why this combo:** Shows breadth across:
- Time series forecasting (demand)
- Reinforcement learning (occupancy)
- NLP (complaints)

---

#### **Option C: Revenue-Focused**
1. **#10 - Demand Forecasting (PRIMARY)** ⭐
2. **#2 - Revenue per Square Meter Analysis**
3. **#9 - Competitive Pricing Alerts**

**Why this combo:** All revenue-focused, shows business acumen alongside technical skills.

---

## My Top Recommendation: **Option A**

**Select Projects #10 and #3**

### Why:
1. **#10 is mandatory** - It's explicitly marked as primary focus
2. **#3 complements perfectly** - Uses demand forecasts to optimize allocation
3. **High impact** - Both have very high business value
4. **Technical depth** - Shows advanced ML skills (time series + RL)
5. **Realistic scope** - 2 projects is manageable and shows focus
6. **Clear narrative** - "Predict demand, then optimize allocation" tells a cohesive story

### What This Shows:
- ✅ Ability to work on primary business priorities
- ✅ Advanced ML skills (time series, RL, optimization)
- ✅ Systems thinking (predictive → operational)
- ✅ High-impact problem solving
- ✅ Understanding of business operations

---

## Projects to Avoid (Unless You Have Specific Interest):
- **#6 (Spending Monitoring)**: Too narrow, limited ML depth
- **#8 (Event Monitoring)**: Less ML-focused, more web scraping
- **#4 (P&L Benchmarking)**: Good but less innovative than others

---

## Next Steps:
1. Select **#10 (Demand Forecasting)** + **#3 (Occupancy Optimization)**
2. Create detailed PRDs for both
3. Highlight how they work together as a system

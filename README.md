# SkyGeni Sales Intelligence Challenge

  Author:   Mohammed Irshad
  Date:   9 February 2025

---

## Part 1: Problem Framing

### 1.1 What is the Real Business Problem?

The CRO's complaint reveals a diagnostic gap in the sales organization:

> *"Our win rate has dropped over the last two quarters, but pipeline volume looks healthy. I don't know what exactly is going wrong or what my team should focus on."*

The real problem is not just low win rates—it's the lack of actionable intelligence. The CRO has data (pipeline volume) but lacks:

1.   Root cause analysis:  Which factors are actually driving wins vs. losses?
2.   Segmentation:   Are all deals suffering equally, or are specific industries/regions/products underperforming?
3.   Actionable guidance:   What specific actions should sales managers take tomorrow?
4.   Early warning:   Can we identify at-risk deals before they're lost?

### 1.2 Key Questions an AI System Should Answer

Which deals in our current pipeline are at risk of being lost? , Allows proactive intervention 
What are the top 3 factors hurting our win rate right now? , Focuses management attention 
Which sales reps need coaching and on what? , Enables targeted training 
Which industry/region combinations are most/least profitable? , Guides resource allocation 
What is our expected revenue for next quarter? , Supports financial planning 
Are there unusual patterns in our pipeline behavior? , Detects systemic issues 

### 1.3 Metrics That Matter for Diagnosing Win Rate Issues

  Primary Metrics:  
-   Win Rate by Segment:   Industry, Region, Product, Lead Source, Deal Stage
-   Sales Cycle Length:   Time from creation to close (won vs. lost)
-   Pipeline Velocity:   (Win Rate × Average Deal Size) / Sales Cycle Length

  Secondary Metrics:  
-   Conversion Rate by Stage:   Where do deals drop off?
-   Average Deal Size by Outcome:   Are we losing bigger deals?
-   Rep-level Performance:   Win rate variance across team

  Custom Metrics (Invented):  
-   Pipeline Velocity Score (PVS):   Measures revenue generation efficiency per day
-   Deal Quality Index (DQI):   Combines deal size, win probability, and cycle time

### 1.4 Key Assumptions

1.   Data Quality:   The provided data is accurate and representative of actual sales activity
2.   Causal Interpretation:   Correlations identified can guide actionable interventions
3.   Stable Environment:   Market conditions haven't changed drastically during the analysis period
4.   Representative Sample:   The 5,000 deals are representative of the company's overall pipeline
5.   Outcome Definition:   "Won" and "Lost" are clearly defined and consistently applied

---

## Part 2: Data Exploration & Insights

### 2.1 Dataset Overview

-   Total Deals:   5,000
-   Date Range:   January 2023 - July 2024
-   Overall Win Rate:   45.3%
-   Average Deal Size:   $26,286
-   Average Sales Cycle:   64 days

### 2.2 Three Meaningful Business Insights

#### Insight 1: Quick Deals Win More (Sales Cycle Matters)

![Win Rate by Sales Cycle](eda_insights.png)

  Finding:   Deals that close within 30 days have a 49.1% win rate, nearly 6 percentage points higher than deals taking 31-60 days (43.2%).

  Why It Matters:  
- Speed is a strong indicator of buyer intent
- Longer cycles may indicate unclear value proposition or decision-making complexity
- The 31-60 day segment represents 1,311 deals—our biggest improvement opportunity

  Recommended Action:  
- Implement "Fast Track" process for deals approaching 30 days
- Weekly check-ins (instead of bi-weekly) for deals in the 30-45 day window
- Pre-approved discount tiers to accelerate decisions

  Potential Impact:   Converting just 5% more short-cycle deals = +$965K additional revenue

---

#### Insight 2: FinTech Outperforms, EdTech Underperforms

  Finding:   FinTech has a   47.7% win rate   (2.4% above average), while EdTech trails at   44.2%   (1.1% below average).

  Why It Matters:  
- Industry focus can significantly impact overall performance
- FinTech buyers may have clearer ROI calculations and faster procurement
- EdTech may face longer decision cycles due to budget constraints

  Recommended Action:  
- Reallocate SDR capacity from EdTech or HealthTech to FinTech
- Develop FinTech-specific case studies and sales plays
- Investigate why EdTech underperforms—pricing, product fit, or competition?

---

#### Insight 3: Partner Leads Are Underperforming

  Finding:   Partner-sourced deals have the lowest win rate at 44.0% (1.3% below average), despite representing 1,240 deals.

  Why It Matters:  
- Partners may not be qualifying leads effectively
- Misaligned incentives between partner and company
- Potential for significant improvement with partner enablement

  Recommended Action:  
- Implement partner scoring based on lead quality
- Provide sales training to top partners
- Reduce volume from low-converting partners by 20%

---

### 2.3 Two Custom Metrics

#### Custom Metric 1: Pipeline Velocity Score (PVS)

  Formula:   `PVS = (Win Rate % × Average Deal Amount) / Average Sales Cycle Days`

  Purpose:   Measures how efficiently each segment generates revenue per day. Higher PVS = better return on sales effort.

| Industry | Win Rate | Avg Deal | Avg Cycle | PVS |
|----------|----------|----------|-----------|-----|
| FinTech | 47.7% | $25,760 | 64 days |   192.4   |
| EdTech | 44.2% | $27,347 | 63 days |   192.0   |
| Ecommerce | 44.9% | $26,626 | 64 days |   187.1   |
| SaaS | 45.2% | $26,502 | 65 days |   185.2   |
| HealthTech | 44.6% | $25,164 | 63 days |   176.7   |

  Insight:   FinTech and EdTech have similar PVS despite different win rates because EdTech's higher deal values compensate for lower conversion.

---

#### Custom Metric 2: Deal Quality Index (DQI)

  Formula:   `DQI = (Deal Amount / $1,000) × Win Rate / (Sales Cycle Days / 30)`

  Purpose:   Measures expected revenue per month for a given segment. Helps prioritize which product-region combinations to focus on.

| Product | Region | Win Rate | DQI |
|---------|--------|----------|-----|
| Pro | India | 47.6% |   6.45   |
| Core | APAC | 43.8% |   5.95   |
| Pro | APAC | 47.4% |   5.86   |
| Core | Europe | 46.7% |   5.83   |
| Enterprise | North America | 46.0% |   5.73   |

  Insight:   Pro product in India has the highest deal quality—this should be a priority expansion segment.

---

## Part 3: Build a Decision Engine

### 3.1 Win Rate Driver Analysis (Opt B)

Win Rate Driver Analysis because it directly addresses the CRO's core question: *"What exactly is going wrong?"*

### 3.2 Problem Definition

Identify and quantify the factors that most significantly impact win rate, enabling the CRO to prioritize improvement efforts.

  Approach:  
1. Calculate win rate lift for each segment vs. overall average
2. Weight by deal volume to identify high-impact opportunities
3. Generate actionable recommendations with estimated revenue impact

### 3.3 Methodology

```python
# Impact Score Calculation
Impact_Score = |Win_Rate_Segment - Overall_Win_Rate| × Deal_Count / 100
```

This weights segments by both their deviation from average AND their volume, ensuring we focus on meaningful opportunities.

### 3.4 Key Findings

![Driver Analysis](driver_analysis.png)

  Top Positive Drivers (What's Working):  
1. Quick deals (≤30 days): +3.8% lift, 1,029 deals
2. FinTech industry: +2.4% lift, 937 deals
3. Inbound leads: +0.7% lift, 1,262 deals

  Top Negative Drivers (Needs Attention):  
1. Short cycle deals (31-60 days): -2.1% lift, 1,311 deals - BIGGEST OPPORTUNITY  
2. Partner leads: -1.3% lift, 1,240 deals
3. Long cycle deals (91-120 days): -1.0% lift, 1,315 deals

### 3.5 Actionable Outputs

#### Priority Action Items for the CRO

| Priority | Action | Expected Impact | Timeline |
|----------|--------|-----------------|----------|
| HIGH | Accelerate deals stuck 31-45 days | +$965K revenue | 30 days |
| MEDIUM | Partner enablement program | +$640K revenue | 60 days |
| GROWTH | Shift capacity to FinTech | +$184K revenue | 90 days |

#### Specific Playbook: "Fast Track" Process

  Trigger:   Deal reaches 30 days without closing

  Actions:  
1.   Daily check-ins instead of weekly 
2.   Pre-approved discounts: 10% for close within 7 days, 5% within 14 days ( Example )
3.   Executive involvement: VP Sales joins next call
4.   Competition analysis: What are we competing against?

  Success Metric:   Increase 31-60 day win rate from 43.2% to 45%

---

## Part 4: Mini System Design

### 4.1 High-Level Architecture

![System Architecture](system_architecture.png)

```

### 4.3 Example Alerts & Insights

#### Alert 1: Win Rate Drop Detection

```
ALERT: Win Rate Anomaly Detected

Region: North America
Current Win Rate: 42.1% (down from 45.8% last month)
Threshold: 43.0%
Affected Deals: 156 deals in pipeline

Recommended Actions:
• Review deals stuck >60 days (23 deals)
• Check competitor activity in region
• Schedule coaching for reps with <40% win rate

```

#### Alert 2: High-Value Deal at Risk

```
DEAL AT RISK

Deal: ACME Corp - Enterprise License
Value: $125,000
Days Open: 87 days (avg for won: 64 days)
Risk Score: 78/100 (HIGH)

Factors Contributing to Risk:
• Exceeded typical sales cycle by 36%
• No activity in last 14 days
• Similar deals in FinTech have 52% loss rate

Suggested Actions:
• Schedule executive sponsor call
• Offer implementation support
• Address pricing concerns

```

#### Weekly Insight Digest

```
Weekly Sales Intelligence Digest
Week of: Jan 27 - Feb 2, 2025

━━━ WIN RATE TREND ━━━
This Week: 46.2% (↑ 1.2% vs last week)
Trend:  Improving

━━━ TOP PERFORMERS ━━━
FinTech: 49.1% win rate
Quick Deals (≤30d): 51.2% win rate
Rep: Sarah Chen (58% win rate)

━━━ ATTENTION NEEDED ━━━
Partner Leads: 41.2% win rate (-2.8%)
23 deals at risk of stalling (>60 days)
Enterprise product: Below target by 3.1%

━━━ RECOMMENDED ACTIONS ━━━
1. Review partner qualification criteria
2. Fast-track 23 at-risk deals
3. Share Sarah's playbook with team

```

### 4.3 System Schedule

| Component | Frequency | Time | Duration |
|-----------|-----------|------|----------|
| Data Ingestion | Daily | 6:00 AM UTC | 10 min |
| Feature Engineering | Daily | 6:15 AM UTC | 5 min |
| Model Scoring | Daily | 6:25 AM UTC | 3 min |
| Driver Analysis | Daily | 6:30 AM UTC | 2 min |
| Alert Generation | Daily | 6:35 AM UTC | 1 min |
| Dashboard Refresh | Hourly | Every hour | 30 sec |
| Full Retraining | Weekly | Sunday 2 AM | 30 min |

### 4.4 Failure Cases & Limitations

  Failure Modes:  

| Failure | Impact | Mitigation |
|---------|--------|------------|
| CRM API down | Missing deal updates | Queue & retry; use cached data |
| Model degradation | Inaccurate risk scores | AUC monitoring; auto-retrain at <0.55 |
| Data quality issues | Incorrect insights | Data validation rules; alert on anomalies |
| System overload | Delayed alerts | Horizontal scaling; priority queue |

  Known Limitations:  

1. Causality vs. Correlation: The system identifies associations, not causal relationships. A "quick deal" may be quick because the buyer was already convinced, not because speed causes wins.

2. Sample Size: Segments with <50 deals may have unreliable win rates.

3. Temporal Effects: Market conditions change; models need regular retraining.

4. Missing Context: The system doesn't capture qualitative factors (relationship strength, competitive landscape).

---

## Part 5: Reflection

### 5.1 Weakest Assumptions

1. Stable Market Conditions:I assumed the data represents a stable period. If there was a major market shift (e.g., new competitor, economic downturn), the analysis would be misleading.

2. Representative Data: The 5,000 deals may not represent future deals if the company's ICP (Ideal Customer Profile) has evolved.

### 5.2 What Would Break in Production

| Issue | Why | Prevention |
|-------|-----|------------|
| Data drift | Deal patterns change over time | Monitor feature distributions; auto-retrain |
| Label leakage | Future information leaks into features | Strict temporal validation |
| Overfitting to historical patterns | Model doesn't generalize | Cross-validation by time period |
| Alert fatigue | Too many alerts cause users to ignore | Tiered alerting; smart thresholds |
| CRM sync failures | Data inconsistencies | Validation rules; reconciliation jobs |

### 5.3 What I Would Build Next (Given 1 Month)

Weeks 1 to 2: Build a deal risk scoring model to predict closure probability, integrate scores into the CRM, and trigger alerts for high risk deals.

Week 3: Develop rep level performance analysis to identify skill gaps and generate targeted coaching recommendations.

Week 4: Implement probabilistic revenue forecasting using deal level predictions, including confidence intervals and scenario analysis.


### 5.4 Least Confident Parts

1.Causal Recommendations: I'm least confident that my recommendations (e.g., "accelerate deals") will actually improve win rates. The correlation is clear, but causality requires experimentation (A/B testing).

2.evenue Impact Estimates: The potential revenue impacts are rough estimates. They assume linear relationships that may not hold.

3.Model Performance: The Random Forest model achieved only 0.508 AUC—barely better than random. This suggests win/loss may have significant stochastic elements, or we need more features (e.g., rep tenure, engagement data).

---

## How to Run

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

# Or use the Jupyter notebook
jupyter notebook analysis.ipynb
```

### Project Structure

```
skygeni-sales-intelligence/
├── README.md                          # This file
├── skygeni_sales_data.csv             # Raw data
├── win_rate_analyzer.py               # Analysis module
├── enriched_sales_data.csv            # Data with derived features
├── eda_insights.png                   # EDA visualizations
├── driver_analysis.png                # Driver analysis chart
├── system_architecture.png            # System design diagram
└── analysis.ipynb                     # Full Jupyter notebook
```

### Key Decisions

1.   Chose Win Rate Driver Analysis over other options because it directly answers the CRO's question.

2.   Used Impact Score (lift × volume) to prioritize opportunities rather than just looking at win rate differences.

3.   Created custom metrics (PVS, DQI) to capture efficiency and quality dimensions not visible in standard metrics.

4.   Designed a lightweight system that can run daily on modest infrastructure—prioritizing actionable insights over complex ML.

---

## Contact

For questions or feedback, please reach out via mohdirshad0623@gmail.com

---

*This project was completed as part of the SkyGeni Sales Intelligence Challenge.*

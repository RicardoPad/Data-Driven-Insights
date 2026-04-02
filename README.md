# 🎮 How Can Player Behavior Drive Revenue and Retention?

### A Data-Driven Insights Study (Pokémon GO Case)  
### Ricardo Padilla Herrera  

---

## 🎯 Objective  

How can player behavior be leveraged to improve retention and maximize revenue?

In free-to-play games, understanding player engagement is critical to driving monetization and long-term retention. This analysis explores behavioral patterns to identify which players generate value, who is at risk of churn, and how targeted interventions (e.g. bonuses) influence future behavior.

The objective is to translate gameplay data into **actionable growth and retention strategies**.

---

## 🗃️ Dataset  

Player-level dataset (gameplay + monetization data)

| Field | Description |
|------|------------|
| CustomerID | Unique player identifier |
| Summer Metrics | Sessions, distance, raids, social interactions |
| Monetary | Revenue generated during summer |
| Recency / Frequency | Engagement indicators |
| Fall Metrics | Post-summer engagement and spending |
| Payer_Summer / Fall | Purchase behavior |
| Churn | Player inactivity in fall |
| Bonus | Promotional incentive received |

**Structure:**  
- Unit of analysis: player level  
- Time split: Summer (baseline) → Fall (outcome)  
- Focus on retention, churn, and monetization  

---

## 🧠 Analytical Focus  

The analysis focuses on:

- Player segmentation (RFM framework)  
- Churn behavior and retention patterns  
- Impact of bonuses on player behavior  
- Relationship between engagement and revenue  

---

## 🔬 Methods  

- Exploratory Data Analysis (EDA)  
- RFM segmentation (Recency, Frequency, Monetary)  
- Lifecycle grid analysis (Recency × Frequency)  
- Churn calculation (summer payers → fall inactivity)  
- Revenue estimation (monthly + CLV approximation)  
- Logistic regression for churn drivers  

---

## 📊 Analytical Approach  

- Built a customer-level basetable combining engagement, monetization, and demographics  
- Segmented players into behavioral groups (e.g. loyal, at-risk)  
- Compared payer vs non-payer behavior  
- Evaluated the effect of fall bonuses on retention  
- Estimated future value using simplified CLV model  

---

## 🔑 Key Findings  

- High-frequency and recent players generate the highest revenue and retention  
- Players with low recency are significantly more likely to churn  
- Fall bonuses increase retention, but impact varies by segment  
- Not all players respond equally — behavioral segmentation is critical  

👉 Key insight:  
Retention strategies are most effective when targeted at **specific behavioral segments**, not the entire player base.

---

## 💡 Recommendations  

**1. Target At-Risk Players**  
- Focus on players with low recency and declining activity  
- Deploy re-engagement campaigns  

**2. Personalize Incentives**  
- Use bonuses strategically based on player segment  
- Avoid uniform promotions  

**3. Prioritize High-Value Players**  
- Retain high-frequency, high-monetary users  
- Enhance their experience to maximize CLV  

**4. Implement Predictive Retention Models**  
- Use churn prediction to trigger interventions  
- Optimize timing of promotions  

---

## ⚠️ Limitations  

- Simplified CLV estimation  
- Limited behavioral variables  
- No experimental validation of bonus impact  

---

## 🚀 Business Impact  

This project demonstrates how data-driven insights can:

- Improve player retention strategies  
- Increase monetization efficiency  
- Enable targeted marketing and personalization  

---

## 🛠️ Tools & Technologies  

- Python (pandas, numpy)  
- seaborn / matplotlib  
- Logistic Regression  
- Data aggregation and feature engineering  

---

## 📌 Key Takeaway  

Player value is not uniform — it depends on behavior.

Understanding recency, frequency, and monetary patterns is key to driving both retention and revenue in free-to-play games.

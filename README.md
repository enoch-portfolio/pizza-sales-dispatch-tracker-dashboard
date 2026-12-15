# 🍕 Pizza Sales & Dispatch Tracker Dashboard

An interactive dashboard that combines **revenue intelligence** with **live delivery operations**, turning 21,000+ pizza orders into clear, actionable business insights.

![Dashboard Preview]<img width="1442" height="810" alt="PIZZA SALES   DISPATCH TRACKER DASHBOARD" src="https://github.com/user-attachments/assets/97f29830-070c-43ba-a8f7-b1f1ad43f19b" />
)

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Business Questions](#-business-questions)
- [Key Metrics](#-key-metrics)
- [Dashboard Features](#-dashboard-features)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)
- [Tools & Technologies](#-tools--technologies)
- [Project Structure](#-project-structure)
- [How to Use](#-how-to-use)
- [Author](#-author)

---

## 📖 Project Overview

This project analyzes pizza sales data to understand **what sells, when it sells, and how it gets delivered**. The dashboard gives managers a single view of sales performance and dispatch operations, helping them make faster decisions on staffing, menu design, and promotions.

## ❓ Business Questions

1. How much revenue, how many orders, and how many pizzas are we selling?
2. What is the average value of an order?
3. At what hours of the day is demand highest?
4. Which pizzas and categories drive the most revenue?
5. Which pizza sizes perform best?
6. How can delivery operations be tracked alongside sales performance?

## 📊 Key Metrics

| Metric | Value |
|---|---|
| **Total Revenue** | $817,860 |
| **Total Orders** | 21,350 |
| **Total Pizzas Sold** | 49,574 |
| **Average Order Value** | $38.31 |

## 🖥️ Dashboard Features

- **KPI Cards:** Total revenue, orders, pizzas sold, and average order value with trend sparklines
- **Time Filters:** Today, This Week, This Month, and a category dropdown
- **Live Dispatch Tracking:** Rider name, order number, route, ETA, and delivery status from shop to customer
- **Orders by Hour of Day:** Column chart highlighting peak demand windows
- **Sales by Pizza Category:** Donut chart of Classic, Supreme, Chicken, and Veggie
- **Top 5 Best-Selling Pizzas:** Ranked bar chart by revenue
- **Sales by Pizza Size:** Revenue breakdown from Small to XXL

## 💡 Key Insights

### ⏰ Demand peaks at mealtimes
Orders peak at lunch (12 PM to 1 PM, about 2.5K orders per hour) and again in the evening (5 PM to 7 PM, with 6 PM reaching 2.4K). There is a clear dip between 2 PM and 3 PM at about 1.5K orders.

### 📏 Large pizzas dominate revenue
| Size | Sales |
|---|---|
| L | $375.3K |
| M | $249.4K |
| S | $178.1K |
| XL | $14.1K |
| XXL | $1.0K |

XL and XXL together contribute only about $15K, a small fraction of total sales.

### 🍗 Chicken pizzas lead the menu
Three of the top five best-sellers are chicken pizzas:

| Rank | Pizza | Sales |
|---|---|---|
| 1 | The Thai Chicken Pizza | $43.4K |
| 2 | The Barbecue Chicken Pizza | $42.8K |
| 3 | The California Chicken Pizza | $41.4K |
| 4 | The Classic Deluxe Pizza | $38.2K |
| 5 | The Spicy Italian Pizza | $34.8K |

### 🥧 Balanced category mix
Classic (27%), Supreme (25%), Chicken (24%), and Veggie (24%) are nearly even, so the menu appeals broadly and no single category carries the business.

## ✅ Recommendations

1. **Align staffing with peak hours.** Schedule kitchen staff and riders around the 12 PM to 1 PM and 5 PM to 7 PM windows.
2. **Smooth out demand.** Run targeted promotions during slower periods such as 2 PM to 3 PM and late evening.
3. **Double down on winners.** Feature chicken pizzas and Large sizes in marketing and combo deals.
4. **Review low performers.** Evaluate whether XL and XXL sizes justify the inventory and menu space.

## 🛠️ Tools & Technologies

- **Dashboard:** Power BI *(update if you used a different tool)*
- **Data Modeling & Measures:** DAX / Power Query *(update as needed)*
- **Data Source:** Pizza sales dataset *(add source or link)*

## 📁 Project Structure

```
├── data/
│   └── pizza_sales.csv
├── images/
│   └── PIZZA_SALES___DISPATCH_TRACKER_DASHBOARD.png
├── dashboard/
│   └── Pizza_Sales_Dispatch_Tracker.pbix
└── README.md
```

*Adjust the folder names to match your repository.*

## 🚀 How to Use

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. Open the dashboard file in Power BI Desktop.
3. If prompted, update the data source path to point to the file in the `data/` folder.
4. Use the filters at the top to explore by time period and category.

## 👤 Author

**Enoch Micah**
- LinkedIn: [your-profile](https://www.linkedin.com/in/enochmicah)
- GitHub: [[@your-username](https://github.com/your-username](https://github.com/enoch-portfolio/enoch-portfolio))

---

⭐ If you found this project useful, consider giving it a star!

# Ride-Sharing-Performance-Customer-Experience-Analysis
A Power BI project focused on analyzing ride-sharing operations to uncover insights into customer behavior, driver performance, revenue trends, and operational efficiency.

# Ride-Sharing Performance & Customer Experience Analysis

## Project Overview

This project explores ride-sharing operational data to identify patterns in customer behavior, driver performance, pricing, and external factors that influence ride efficiency. The goal was to use data-driven insights to understand operational bottlenecks, improve customer experience, and support better business decisions.

The dashboard was built in **Power BI** and focuses on key business questions around ride demand, revenue generation, ride completion, driver performance, and the effect of weather and traffic conditions.



## Business Problem

Ride-sharing platforms depend on efficient operations, customer satisfaction, and effective pricing strategies. However, fluctuations in demand, ride cancellations, traffic conditions, and service quality can affect both revenue and customer experience.

This project analyzes ride data to answer important business questions such as:

* Which pickup and drop-off locations have the highest demand?
* How do weekdays and weekends affect ride volume?
* Which vehicle types are most preferred by customers?
* How does driver performance affect ratings and ride completion?
* How does surge pricing affect revenue?
* What effect do weather and traffic have on ride duration?



## Tools Used

* **Power BI** — dashboard design and data visualization
* **Power Query** — data cleaning and transformation
* **DAX** — calculated measures and KPIs
* **Excel** — data source



## Data Cleaning & Preparation

The dataset was cleaned and prepared before analysis.

### Data cleaning steps

* Removed duplicate records
* Handled missing values in customer ratings and ride duration
* Standardized category values such as vehicle type, payment method, and weather condition
* Corrected data types for dates, numeric values, and categorical fields

### Feature engineering

Additional columns were created to improve analysis:

* Day Type (Weekday / Weekend)
* Traffic Level (Low, Medium, High)
* Surge Pricing indicator



## Date Table

A custom date table was created to support time-based analysis.

### Date table fields

* Day Type
* Month
* Month Number
* Month Year
* Month Year Number
* Quarter
* Quarter Number
* Weekday Name
* Weekday Number
* Year



## Measures Created (DAX)

The following measures were created in Power BI:

* Total Revenue
* Number of Rides
* Average Fare Amount
* Average Customer Rating
* Average Ride Duration
* No-Show Rate (%)



## Dashboard KPIs

* **Total Revenue:** 600.94K
* **Total Rides:** 10K
* **Average Customer Rating:** 3.73
* **Average Ride Duration:** 54 minutes
* **No-Show Rate:** 5.27%



## Key Insights

### Revenue & Pricing

* About **80% of total revenue came from non-surge rides**
* About **20% came from surge rides**

**Insight:** Revenue was mainly driven by ride volume rather than pricing strategy.



### Ride Completion

* Approximately **85% of rides were completed**
* About **15% were lost through cancellations and no-shows**

**Insight:** Ride failures represent a direct loss of revenue and operational efficiency.



### Customer Behavior

* **Weekday demand accounted for about 86% of rides**
* **Weekend demand accounted for about 14%**

**Insight:** Ride demand is strongly linked to daily commuting patterns.



### Vehicle Preference

* **Sedan** was the most preferred vehicle type
* **SUV** was the second most preferred

**Insight:** Customers appear to prioritize affordability and availability.



### Driver Performance

* Average customer rating was **3.73**
* Driver ratings ranged from approximately **3.5 to 4.8**

**Insight:** There is variation in service quality across drivers.



### External Factors

#### Weather

* Rain and thunderstorms increased ride duration
* Customer ratings slightly declined during poor weather conditions

#### Traffic

* High traffic resulted in longer ride duration
* Low traffic improved ride efficiency

**Insight:** External conditions significantly affect ride efficiency.



## Recommendations

* Improve surge pricing during peak demand periods
* Reduce cancellations through better ride matching and notifications
* Monitor and improve low-performing drivers
* Use demand patterns to allocate drivers to high-demand locations
* Increase weekend demand through promotions and partnerships



## Conclusion

This project demonstrates how **Power BI** can be used to transform raw operational data into actionable business insights.

The analysis highlights opportunities to improve pricing strategy, reduce ride losses, enhance customer experience, and optimize driver allocation.



## Dashboard Preview

![Dashboard](https://app.powerbi.com/links/HdiWOJt48y?ctid=f2e574f3-70eb-49c1-bfb1-97080e0b03cd&pbi_source=linkShare&bookmarkGuid=435078d2-25d6-4777-98f8-ad5c7b1fcbeb)


## Author

**Bethel Enumah**
Data Analyst | Nurse | Exploring data-driven problem solving

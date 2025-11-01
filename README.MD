## 🧾 Uber Trip Analysis Dashboard (Power BI)
🚀 Project Overview

The Uber Trip Analysis Dashboard provides actionable insights into Uber’s trip data to help stakeholders understand booking trends, revenue performance, trip patterns, and operational efficiency.
This project was developed in Power BI, with interactive dashboards, DAX measures, and dynamic visuals designed to support data-driven decision-making.

## 📊 Project Objectives

Analyze Uber trip data to identify booking and revenue trends.

Understand trip efficiency through average distance and time metrics.

Discover location-based insights such as the most frequent pickup and drop-off points.

Optimize pricing, driver distribution, and resource allocation using time-based demand analysis.

## 🧠 Business Requirements Summary Dashboard 1 – Overview Analysis
![overview dashboard](/Uber%20Data/overview%20dashboard.png)

Focuses on high-level KPIs and overall performance metrics.

KPIs:

Total Bookings

Total Booking Value

Average Booking Value

Total Trip Distance

Average Trip Distance

Average Trip Time

Key Visuals & Insights:

Total Bookings by Payment Type (Card, Cash, Wallet, etc.)

Total Bookings by Trip Type (Day/Night)

Vehicle Type Analysis → KPIs by Uber vehicle categories (UberX, UberXL, Comfort, etc.)

Total Bookings by Location (Top 5)

Most Frequent Pickup / Dropoff Points (using DAX measures and relationships)

Farthest Trip (shows the longest trip by distance, including pickup & dropoff locations)

Enhancements:

Dynamic titles & measure selector

Interactive slicers for Date and City

Tooltips with extra KPIs

Clear filters & export data buttons

## Dashboard 2 – Time Analysis
![overview dashboard](/Uber%20Data/time%20analysis%20daschboard.png)

Focuses on temporal trends to identify when customers travel the most.

Visuals:

Bookings by Pickup Time (10-minute intervals) – Area chart

Bookings by Day Name (Mon–Sun) – Line chart

Bookings by Hour and Day – Heatmap (hour vs. weekday)

Purpose:

Identify peak and off-peak hours

Compare weekday vs. weekend demand

Support time-based resource and pricing decisions


## ⚙️ Power BI Implementation

Data Modeling:

Tables: Trip Details, Location Table, Calendar Table

Relationships:

Trip Details[PULocationID] → Location Table[LocationID]

Trip Details[DOLocationID] → Location Table[LocationID] (inactive, used via USERELATIONSHIP)

Key DAX Measures:

Most Frequent Pickup Point

Most Frequent Dropoff Point

Farthest Trip (using SELECTEDVALUE + LOOKUPVALUE)

Dynamic Measure Selector (for Total Bookings, Total Booking Value, Total Trip Distance)

KPIs (Total, Average, etc.)


## 🔍 Key Insights from the Dashboard

The most frequent pickup point was Penn Station/Madison Sq West.

The most frequent drop-off point was Upper East Side North.

The longest trip covered 144.1 miles from Lower East Side → Crown Heights North.

UberX generated the highest number of bookings among all vehicle types.

Peak booking hours were between 3 PM – 8 PM, especially on weekends.

## 🧩 Project Learnings

Building complex DAX measures (using TOPN, USERELATIONSHIP, RANKX, SELECTEDVALUE).

Dynamic dashboard design using disconnected tables.

Handling inactive relationships in Power BI.

Applying conditional formatting and bookmarks for user-friendly interactivity.


## 🏁 Conclusion

This Power BI project provides a full analytical overview of Uber’s operations, helping decision-makers:

Optimize driver allocation,

Improve pricing models,

Understand customer behavior patterns,

And enhance operational efficiency based on data-driven insights.
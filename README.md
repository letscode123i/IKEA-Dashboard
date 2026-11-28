# IKEA-Dashboard
An interactive Power BI report that tracks revenue and customers over time, then digs into who the best customers are using RFM segmentation and how many of them are leaving .

About this project
I built this dashboard to answer a simple business question: where does the money actually come from, and who are we losing? It looks at about $17.4M in revenue from 5.9K customers and splits those customers into five groups: Champions, Loyal, New, Risk and Lost.
It has two pages. Overview shows revenue and customer trends by segment, month, quarter and year. RFM Analysis goes deeper into each segment (and each country) and tracks churn over time. Everything is filterable by month, quarter, year, country, segment and churn status.
This is a practice project. I made it to get more comfortable with DAX, customer segmentation and dashboard design in Power BI. The IKEA branding is only there to give the report a theme.

Tech stack
Power BI Desktop for building the report and visuals
DAX for measures like Total Revenue, Total Customers, Average Customer Value and Churned %, plus the logic behind the segments
RFM scoring (Recency, Frequency, Monetary) to group customers into segments
Buttons and toggles to switch views (Revenue / Customer, Segment / Country) and a "Clear all slicers" button

Features and highlights
The problem

A business can have lots of customers and still depend on only a few of them. Without segmentation, it's hard to tell which customers drive revenue, which ones are about to leave, and where a marketing budget would do the most good.

Goal of the dashboard
Track revenue and customer numbers over time
Group customers with RFM so each segment can be treated differently
Show how much revenue each segment brings in and what each customer is worth
Keep an eye on churn by month, quarter and year
Walkthrough of the key visuals

Overview page

KPI cards: Total Revenue ($17.4M), Average Customer Value ($2.95K), Total Customers (5.9K) and Churned % (50.9%).
Slicers: Month, Quarter, Year, Country, Segment and Is Churned. Everything on the page reacts to them.
Revenue / Customer toggle: one button flips every chart on the page between revenue and customer count, so I didn't need two separate pages.
By segment: a bar chart plus a retention chart (pie in revenue view, stacked bars in customer view).
Trend charts: revenue or customers by month, by quarter and by year.

RFM Analysis page

Segment table: customers, revenue and average R, F and M scores for each segment.
Average customer value by segment.
Segment / Country toggle: the same table and chart can be switched to a country view.
Churned % by month, by quarter and by year.
Insights
A small group carries the business. Loyal customers are about 2,249 people (roughly 38% of all customers) but bring in around $13.6M of the $17.4M total. Their average value is about $6K each, far above any other segment.
Q4 is the biggest quarter by far. Revenue goes from $3.4M in Q1 to $6.2M in Q4, and monthly revenue peaks in the autumn. Customer counts follow the same shape.
Revenue was flat from 2010 to 2011 ($8.4M and $8.3M), so growth seems to have levelled off after the first jump.
Churn is high. Overall it's 50.9%. It's highest early in the year (around 40%+ from January to April) and drops in the autumn, to the mid-20s from September to November. By year, 2010 was the worst at 56.3% and 2011 the best at 31.5%.
There are 2.2K New customers, but they're worth very little so far (around $0.5K each). Turning them into repeat buyers looks like the biggest opportunity.
The Risk segment looks worth a win-back campaign. These 821 customers have decent frequency and monetary scores (about 3.9 and 3.85) but a very low recency score (1.72), which means they used to buy a lot and haven't lately.
Country view: Ireland (EIRE) has the highest average customer value by a wide margin, while most other countries have small customer counts

Who can use it
Marketing teams can pick the right message for each segment: reward Champions, retain Loyal, win back Risk, nurture New.
Sales and business managers can see how dependent revenue is on one segment and plan around the Q4 peak.
Analysts can reuse the RFM logic on their own customer data.
![IKEA Customer Overview](IKEA%20Overview_Customer.png)
![IKEA Revenue Overview](IKEA%20Overview_revenue.png)

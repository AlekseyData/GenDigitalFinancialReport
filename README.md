## ⚠️ Data Disclaimer
Please note that the dataset used for this dashboard is a hybrid of real and synthetic data. While high-level financial figures (like overall revenue and GAAP income) reflect public reports, specific operational metrics (such as precise churn rates, granular product sales, active users by country, and threat data) have been synthesized or mocked. 

This approach was chosen intentionally to simulate a complex, real-world corporate analytical environment while strictly maintaining data privacy and avoiding the disclosure of sensitive commercial information.


📊 Gen Digital Financial & Operational Dashboard (FY2022 - FY2024)

📝 About the Project:
This project features an interactive analytical dashboard developed in Microsoft Power BI. It is designed to provide a comprehensive analysis of the financial and operational performance of Gen Digital (the multinational software company formed by the merger of NortonLifeLock and Avast) across the 2022–2024 fiscal years.

The dashboard allows users to track high-level macroeconomic business metrics, dive deep into specific product sales (Norton, Avast, CCleaner), and visualize the global distribution of the customer base.

📈 Dashboard Structure:
The project is divided into three logical pages, each focusing on a specific data domain:

1. Financial Report
A high-level overview of the company's key financial metrics.

Revenue & Profit: Trends in GAAP and Non-GAAP Operating Income, EBITDA, and overall Revenue segmented by region (AMER, APAC, EMEA).

Customer Metrics: Total Direct Customers (in millions) and Average Revenue Per User (ARPU).

Business Efficiency: Operating Margin (%) and Earnings Per Share (EPS).

2. Product & Sales Metrics:
An in-depth analysis of specific software products and user activity.

Sales Analysis: Revenue breakdown by license type (e.g., Renewals) and Units Sold by platform (focusing on Windows).

Product Segmentation: Granular filtering across key portfolio products (Avast Premium Security, Norton 360 Deluxe, CCleaner Professional, etc.).

User Engagement: A direct comparison of Active Users versus Churned Users in key markets (e.g., US, Japan).

KPIs & Security Impact: Tracking Revenue Targets by month and displaying the total volume of Threats Blocked.

3. Geographic Distribution:
A spatial analysis of the company's global market footprint.

Interactive Mapping: A map visualization (powered by Bing/TomTom) displaying Total Installs by country code and continent.

Regional Product Share: On-map pie charts breaking down the market share of specific products (Norton vs. Avast vs. CCleaner) within regions like North America, Europe, Asia, and South America.

🛠 Tools & Technologies:
Microsoft Power BI: For data visualization and interactive reporting.

DAX (Data Analysis Expressions): (Optional: Keep this if you wrote custom measures to calculate ARPU, EBITDA, or churn rates).

Power Query: (Optional: Keep this if you used it for cleaning and transforming the raw datasets).

🚀 How to Use:
Clone the repository to your local machine:
git clone https://github.com/Your_Username/Your_Repository_Name.git

Open the .pbix file using Microsoft Power BI Desktop.

Interact with the built-in slicers and cross-filtering capabilities to drill down into specific fiscal years, regions, or product lines.

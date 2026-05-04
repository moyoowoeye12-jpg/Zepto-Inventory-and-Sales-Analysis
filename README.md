
<img width="1545" height="868" alt="Dashboard" src="https://github.com/user-attachments/assets/ed5b6ec6-e656-44ac-b915-0c3c9f32d9d3" />






Introduction

Objective of the Project: The primary goal of this analysis is to evaluate inventory health and sales performance for Zepto's retail operations. The project aims to identify high-revenue product categories, analyze discount strategies, and assess inventory availability to optimize stock levels and pricing. 
Problem Being Addressed: Retail operations often face challenges with "out of stock" items and inefficient discounting. This analysis seeks to determine which categories are underperforming in terms of availability and which high-value items are currently missing from the shelves. 
Key Datasets and Methodologies: The analysis utilized two primary datasets containing SKU IDs, categories, MRP, discount percentages, and stock status. Methodologies included data cleaning via SQL (pgAdmin), statistical aggregation, and the creation of a visual dashboard to communicate key metrics. 






Story of Data

• Data Source: The data was derived from Zepto’s internal inventory and sales records, provided in Excel and CSV formats. 

• Data Structure: The dataset is organized by SKU, with columns for product name, category, MRP, discounted selling price, weight (gms), and a boolean field for "out of stock" status.
 
• Important Features: "MRP" and "Discounted Selling Price" allow for revenue calculations, while "OutOfStock" and "AvailableQuantity" serve as the primary metrics for inventory health. 

• Data Limitations: The initial dataset contained entries with an MRP of 0, which required removal to prevent skewing the average calculations. Additionally, some prices were recorded in paise and required conversion to rupees. 




Data Splitting and Preprocessing

• Data Cleaning: Rows where the MRP or selling price was 0 were deleted as they represented invalid data.
 
• Data Transformations: All pricing values were divided by 100.0 to convert them from paise to a standard rupee format. 

• Data Splitting: The data was categorized into three weight-based groups for better logistics analysis: "Low" (under 1000g), "Medium" (under 5000g), and "Bulk" (5000g and above).
 
• Stakeholders: Key beneficiaries include the Inventory Management team, the Marketing department (for discount strategies), and Senior Management. 




Pre-Analysis

Initial exploration revealed that approximately 87.86% of the analyzed SKUs (roughly 3,000 items) were marked as "False" for inventory availability (Out of Stock), representing a significant operational gap. Early trends suggested that high-demand categories like Chocolates, Ice Cream, and Packaged Foods were the top revenue drivers, each generating roughly ₹17M. 





In-Analysis

• Inventory Weight: The "Cooking Essentials" and "Munchies" categories carry the highest total inventory weight, each accounting for approximately 307K grams.
 
• Discount Correlation: "Paan Corner" and "Personal Care" offer the highest average discounts (189.74%), suggesting a strategy to move stock quickly in these niche categories. 

• Techniques Used: SQL queries were employed for data exploration (COUNT, DISTINCT, GROUP BY) and business logic (CASE statements for weight categories). 






Post-Analysis and Insights

• Key Findings: While the total revenue reached ₹122,274,328, the high "out of stock" rate (87.86%) suggests the brand is leaving substantial potential revenue on the table. 

• Revenue Leaders: The "Chocolates & Sweets," "Ice Cream," and "Packaged Foods" categories are the core pillars of the business revenue. 

• High-Value Gaps: Several high-MRP products (above ₹300) are currently out of stock, which directly impacts the average transaction value. 






Data Visualizations & Charts

Chart Observations:
• Top 10 Categories: The bar chart highlights a plateau in revenue among the top three categories, indicating they are equally vital to the ecosystem. 

• Inventory Status: The donut chart shows a critical imbalance, with only 12.14% of items currently in stock. 

• Average Discount: The funnel chart for discounts shows that high-volume categories like "Health & Hygiene" receive lower average discounts compared to lifestyle categories like "Paan Corner". 





Recommendations and Observations

• Restock High-Value Items: Prioritize restocking products with MRP > ₹500 that are currently out of stock to capture missed high-ticket sales. 

• Optimize Cooking Essentials: Given the high inventory weight in "Cooking Essentials," the company should evaluate if the logistics costs of these heavy items are justified by their revenue, which currently trails behind Munchies and Chocolates.
 
• Adjust Discount Strategy: Review the 189.74% average discount in the "Paan Corner" category. If these are low-margin items, such deep discounting may be unsustainable. 





Conclusion

The analysis concludes that Zepto has a strong revenue base in impulse-buy categories (Chocolates, Munchies). However, the 87.86% out-of-stock rate is a critical vulnerability that must be addressed to ensure long-term growth. Future research should focus on "days-to-restock" metrics and customer churn rates resulting from item unavailability. 




References & Appendices

• References: Zepto Inventory Dataset (v1 and v2), SQL Analysis Scripts. 

• Appendices:

o Total SKUs: 3,731 

o Total Revenue: ₹122,274,328 

o Avg Discount: 141.97% 

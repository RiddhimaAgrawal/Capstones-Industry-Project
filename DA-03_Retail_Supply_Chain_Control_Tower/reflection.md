# Individual reflection: DA-03 Retail_supply_chain_product_tower

## What I owned

I worked on building the Retail Supply Chain Control Tower to analyze order fulfillment and delivery performance. I prepared and validated the retail order data, organized it in PostgreSQL, and developed SQL-based analysis to identify late deliveries, cancellations, and delivery patterns across shipping modes. I also created visualizations and prepared the data for an interactive dashboard so the results could be explored more clearly.

## What I learned

I learned how to turn raw operational data into meaningful supply chain insights. This project strengthened my understanding of data cleaning, SQL aggregation, metric definition, and dashboard design. I also learned that analysis depends heavily on consistent business rules—for example, defining eligible orders, calculating late-delivery rates, and handling canceled orders correctly. I gained experience connecting analytical results across PostgreSQL, Python visualizations, and a BI dashboard.

## Hardest problem and how I handled it

The hardest part was ensuring that the delivery metrics were accurate and consistent across the dataset and visualizations. The data included canceled orders and records whose delivery status did not always align with the calculated delivery outcome. I handled this by validating the order counts, separating canceled orders from eligible orders, checking delivery-status categories, and comparing SQL results with the generated charts. This helped me identify data-quality issues and avoid presenting misleading performance figures.

## What I would do next

I would complete and refine the interactive Superset dashboard with clear KPI cards, delivery trends, shipping-mode comparisons, and filters for order date and product or market categories. I would also add automated data-quality checks, document the metric definitions, and introduce more operational insights such as delay drivers, high-risk shipping modes, and regional performance. Finally, I would improve the project documentation and include dashboard screenshots so the analysis and its business value are easy to review.

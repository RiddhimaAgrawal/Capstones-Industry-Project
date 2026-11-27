# Individual reflection: DA-02 Customer_360_and_Marketing_Attribution_Platform

## What I owned

I worked on developing a Customer 360 and Marketing Attribution platform that combines GA4 event data with customer and marketing information to build a more complete view of customer behavior. I prepared the data, developed transformation models, created customer-level metrics such as RFM and lifetime value, and implemented multiple attribution approaches to understand how marketing touchpoints contribute to purchases. I also prepared campaign-performance outputs to support analysis of revenue, acquisition cost, and return on marketing spend.

## What I learned

I learned how to transform event-level analytics data into structured customer and marketing datasets. This project strengthened my understanding of data modeling, identity resolution, data validation, customer segmentation, and attribution logic. I also learned that business conclusions depend on the quality and coverage of the underlying data—for example, a mapped customer identity or verified transaction should not be assumed when the available data does not support it. Comparing attribution methods helped me understand how different models can distribute credit differently across marketing touchpoints.

## Hardest problem and how I handled it

The hardest part was connecting GA4 activity to reliable customer and purchase records while avoiding overstated results. GA4 contains repeated purchase events, incomplete identifiers, and visitors that could not be confidently matched to a customer. I handled this by validating transaction IDs and revenue, separating verified purchases from unverified events, applying the available identity mapping, and checking model outputs against source-level totals. I also kept the limitations of the synthetic identity and campaign data explicit so the results would not imply stronger customer matching or marketing measurement than the data supported.

## What I would do next

I would expand the dashboard with customer segments, cohort and retention analysis, channel-level acquisition performance, and a clearer comparison of first-touch, last-touch, linear, and time-decay attribution. I would improve identity resolution with additional reliable identifiers and document the matching rules and confidence levels. I would also add automated data-quality tests for transaction uniqueness, revenue reconciliation, and attribution totals, then publish a concise walkthrough showing the pipeline, key findings, and limitations of the analysis.

# Supply-Chain-Delay-Analysis
EDA project analyzing delivery delays and operational inefficiencies using Python

## Overview

* Exploratory Data Analysis (EDA) of a supply chain dataset (53 columns, 180,000+ records)
* Focus on identifying key drivers of late deliveries across shipping modes, markets, regions, product categories, and customer segments

## Dataset

* Includes: order and shipping dates, delivery status, late delivery risk, shipping mode, market, region, customer segment, product category, sales, payment type, and order status

## Tech Stack

* Python (Pandas, NumPy)
* Matplotlib, Seaborn
* Google Colab

## Analysis Workflow

* Data Cleaning:

  * Removed high-missing columns (zipcode, product description)
  * Dropped rows with low missing values (≤8 nulls)
  * Verified no duplicate records
* Feature Engineering:

  * Created Delivery Delay Index (DDI)
  * Created high-risk flag (late_delivery_risk = 1 and DDI > 0)
  * Built route feature (region + shipping mode)
  * Extracted time features (year, month, quarter, day of week)
  * Classified orders as single-item or bulk
* Exploratory Analysis:

  * Shipping mode performance and DDI distribution
  * Market and regional analysis, including high-risk routes (>500 orders)
  * Monthly and seasonal delay trends
  * Revenue impact of late deliveries
  * Product category and department-level risk
  * Customer segment comparison
  * Order type (single vs bulk) analysis
  * Payment type vs order status analysis

## Key Insights

* First Class had highest delay frequency but low severity
* Second Class had highest delay severity and variability
* Certain region–shipping routes showed ~70%+ late deliveries
* Late deliveries significantly impacted revenue
* Pet Shop department had the highest delay risk
* Bulk orders showed slightly higher delays than single-item orders
* Seasonal peaks indicated operational strain
* Transfer payments showed higher risk (delays, cancellations, fraud)

## Project Structure

* supply_chain_delay_analysis.ipynb → Full analysis

## Outcome

* Identified high-risk delivery patterns and operational inefficiencies
* Provided data-driven insights for improving supply chain performance

# Supply-Chain-Delay-Analysis
EDA project analyzing delivery delays and operational inefficiencies using Python

## Overview

* Exploratory Data Analysis (EDA) of a supply chain dataset (53 columns, 180,000+ records)
* Focus on identifying key drivers of late deliveries across shipping modes, markets, regions, product categories, and customer segments

## Dataset

* Includes: order and shipping dates, delivery status, late delivery risk, shipping mode, market, region, customer segment, product category, sales, payment type, and order status

## Tech Stack

* Python (Pandas, Matplotlib, Seaborn)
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
* Overall, 54.83% of the 180,519 records were flagged for late delivery, providing a baseline for comparisons across operational segments.
* First Class had the highest late-delivery rate at 95.3%, followed by Second Class at 76.6%, Same Day at 45.7% and Standard Class at 38.1%.
* First Class had a median delay of one day, while Second Class had a median delay of two days, showing that delay frequency and severity require separate evaluation.
* Southern Europe's overall late-delivery rate was 54.38%, but its First Class subset reached 97.21% across 1,504 records, demonstrating how regional averages can conceal service-level problems.
* Central America and Western Europe recorded First Class late-delivery rates of 95.50% and 95.25% across 4,382 and 4,312 records respectively, making them review priorities based on both rate and volume.
* Pet Shop had the highest departmental late-delivery rate at 58.94%. Shipping-method mix and volume require further investigation before attributing this difference to the department.
* Customer segments showed similar late-delivery rates, ranging from 54.72% to 55.07%. Bulk and single-item records also performed similarly, at 54.77% and 54.88%.
* Approximately 18.08 million in the dataset's monetary units was associated with late-flagged records. This represents sales linked to those records, not proven revenue loss or recoverable savings.

## Project Structure

* Projectt(EDA).ipynb → Full analysis

## Outcome

* Identified high-risk delivery patterns and operational inefficiencies
* Provided data-driven insights for improving supply chain performance

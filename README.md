
# 📊 SQL Query Project

This repository contains SQL scripts for **data mapping** and **ASIN coverage extraction**.  
The queries demonstrate how to use **temporary tables, joins, filters, CASE statements, and window functions** to transform and analyze data efficiently.  

> 🔒 All confidential field names and schema references have been replaced with safe placeholders.

---

## 🚀 Introduction

In many business intelligence and analytics use cases, we need to:
- Create temporary mapping tables for tracking product/ASIN-level data.  
- Join mappings with daily coverage datasets.  
- Apply filters and ranking logic to extract meaningful insights.  

This project showcases **SQL best practices** such as:
- Using **temporary tables** for staging.  
- **Row-level ranking** with `ROW_NUMBER()`.  
- **Conditional logic** with `CASE`.  
- **Null handling** with `NVL`.  
- Applying **filters** for clean, production-ready outputs.  

---

## 📌 Queries

### 1️⃣ Create Mapping Table

```sql
CREATE TEMPORARY TABLE MAPPING AS
(
    SELECT activity_day, marketplace_id, asin, 'Y' as cmt_tried_if
    FROM
    (
        SELECT asin
             , REPLACE(source_field,'_PLACEHOLDER','') AS competitor
             , activity_day
             , marketplace_id
             , lower(mapper_field) as mapper_id
             , mapping_status
        FROM DATA_EXT."SAFE_SCHEMA".SAFE_MAP_SNAPSHOT
        WHERE ACTIVITY_DAY = '2025-09-08' 
          AND MARKETPLACE_ID IN (6)
          AND OPERATION_NAME = 'ADD'
          AND MAPPING_STATUS = 'IF'
    )
    GROUP BY 1,2,3,4
);
````

---

### 2️⃣ Extract ASIN Coverage with Ranking

```sql
SELECT snapshot_day, region_id, marketplace_id, offer_type, offer_sub_type, asin, product_family,
       gl_description, category_description, subcategory_description, merchant_brand_name,
       glance_view_band, glance_view_count, weekly_running_sum_gv, monthly_running_sum_gv,
       last_7days_gv, last_30days_gv, marca_score, is_excluded, is_national_brand,
       total_priceenabled_if_count, total_instock_price_enabled_ic_if_count,
       total_priceenabled_ic_inf_count, is_brand_owned, exclusion_reason,
       (CASE WHEN REGION_ID=2 THEN 'EU5' ELSE 'NA_ROW' END) as team_name,
       cmt_tried_if
FROM
(
    SELECT ifs.snapshot_day, ifs.region_id, ifs.marketplace_id, ifs.offer_type, ifs.offer_sub_type,
           ifs.asin, ifs.product_family, ifs.gl_description, ifs.category_description,
           ifs.subcategory_description, ifs.merchant_brand_name, ifs.glance_view_band,
           ifs.glance_view_count, ifs.weekly_running_sum_gv, ifs.monthly_running_sum_gv,
           ifs.last_7days_gv, ifs.last_30days_gv, ifs.marca_score, ifs.is_excluded,
           ifs.is_national_brand, ifs.total_priceenabled_if_count,
           ifs.total_instock_price_enabled_ic_if_count, ifs.total_priceenabled_ic_inf_count,
           ifs.is_brand_owned, ifs.exclusion_reason,
           ROW_NUMBER() OVER (partition by ifs.marketplace_id, ifs.offer_type 
                              order by ifs.last_30days_gv DESC) AS RN,
           NVL(mpg.cmt_tried_if,'N') as cmt_tried_if
    FROM DATA_EXT."SAFE_SCHEMA".D_DAILY_ASIN_COVERAGE ifs
    LEFT OUTER JOIN
         MAPPING mpg ON ifs.marketplace_id=mpg.marketplace_id AND ifs.asin=mpg.asin
    WHERE ifs.snapshot_day = '2025-09-08'
      AND ifs.marketplace_id IN (6)
      AND ifs.offer_type IN ('Retail','3P Unique')
      AND ifs.total_instock_price_enabled_ic_if_count = 0
      --AND ifs.glance_view_band in ('A', 'B', 'C', 'D', 'E')
      AND ifs.is_excluded = 'N'
      AND ifs.product_family NOT IN ('Others','Digital')
      AND NVL(mpg.cmt_tried_if,'N')='N'
)
WHERE RN < 50001;
```

---

## ✅ Key Highlights

* **Temporary Tables**: Efficient staging for intermediate logic.
* **Ranking with ROW\_NUMBER()**: Helps identify top records per group.
* **Null Handling (NVL)**: Ensures clean outputs.
* **Business Filters**: Exclude irrelevant data for precise results.

---

## 📖 How to Use

1. Copy the queries from this README.
2. Run them directly in your SQL client (Snowflake, Redshift, Oracle, etc.).
3. Modify schema/table names (`DATA_EXT."SAFE_SCHEMA"`) to match your environment.

---

✨ This project can be used as a **portfolio piece** to demonstrate SQL proficiency in:

* Data transformation
* Query optimization
* Business intelligence pipelines



-- ============================================================
-- FOOD DELIVERY DATA ANALYSIS
-- PostgreSQL
-- ============================================================


-- ============================================================
-- 1. TABLE CREATION
-- ============================================================

CREATE TABLE food_delivery_order (
    Restaurant_ID text,
    Restaurant_name text,
    Subzone text,
    City text,
    Order_ID text,
    Order_Placed_At timestamp,
    Order_Status text,
    Delivery text,
    Distance text,
    Items_in_order text,
    Instructions text,
    Discount_construct text,
    Bill_subtotal numeric,
    Packaging_charges numeric,
    Restaurant_discount_Promo numeric,
    Restaurant_discount_Flat_offs numeric,
    Gold_discount numeric,
    Brand_pack_discount numeric,
    Total numeric,
    Rating numeric,
    Review text,
    Cancellation_Rejection_reason text,
    Restaurant_compensation_Cancellation numeric,
    Restaurant_penalty numeric,
    KPT_duration_minutes numeric,
    Rider_wait_time_minutes numeric,
    Order_Ready_Marked text,
    Customer_complaint_tag text,
    Customer_ID text
);


-- ============================================================
-- 2. DATA EXPLORATION
-- ============================================================

SELECT *
FROM food_delivery_order;


-- ============================================================
-- 3. DATA CLEANING
-- ============================================================


-- 3.1 Total Number of Records

SELECT COUNT(*) AS total_rows
FROM food_delivery_order;


-- 3.2 Duplicate Row Check

SELECT
    COUNT(*) AS total_rows,
    COUNT(DISTINCT ROW(
        Restaurant_ID,
        Restaurant_name,
        Subzone,
        City,
        Order_ID,
        Order_Status,
        Delivery,
        Distance,
        Items_in_order,
        Instructions,
        Discount_construct,
        Bill_subtotal,
        Packaging_charges,
        Restaurant_discount_Promo,
        Restaurant_discount_Flat_offs,
        Gold_discount,
        Brand_pack_discount,
        Total,
        Rating,
        Review,
        Cancellation_Rejection_reason,
        Restaurant_compensation_Cancellation,
        Restaurant_penalty,
        KPT_duration_minutes,
        Rider_wait_time_minutes,
        Order_Ready_Marked,
        Customer_complaint_tag,
        Customer_ID
    )) AS unique_rows
FROM food_delivery_order;


-- 3.3 Unique Order ID Check

SELECT
    COUNT(*) AS total_rows,
    COUNT(DISTINCT Order_ID) AS unique_order_id
FROM food_delivery_order;


-- 3.4 Null Value Check

SELECT
    COUNT(*) FILTER (WHERE Restaurant_ID IS NULL) AS Restaurant_ID_nulls,
    COUNT(*) FILTER (WHERE Restaurant_name IS NULL) AS Restaurant_name_nulls,
    COUNT(*) FILTER (WHERE Subzone IS NULL) AS Subzone_nulls,
    COUNT(*) FILTER (WHERE City IS NULL) AS City_nulls,
    COUNT(*) FILTER (WHERE Order_ID IS NULL) AS Order_ID_nulls,
    COUNT(*) FILTER (WHERE Order_Placed_At IS NULL) AS Order_Placed_At_nulls,
    COUNT(*) FILTER (WHERE Order_Status IS NULL) AS Order_Status_nulls,
    COUNT(*) FILTER (WHERE Delivery IS NULL) AS Delivery_nulls,
    COUNT(*) FILTER (WHERE Distance IS NULL) AS Distance_nulls,
    COUNT(*) FILTER (WHERE Items_in_order IS NULL) AS Items_in_order_nulls,
    COUNT(*) FILTER (WHERE Instructions IS NULL) AS Instructions_nulls,
    COUNT(*) FILTER (WHERE Discount_construct IS NULL) AS Discount_construct_nulls,
    COUNT(*) FILTER (WHERE Bill_subtotal IS NULL) AS Bill_subtotal_nulls,
    COUNT(*) FILTER (WHERE Packaging_charges IS NULL) AS Packaging_charges_nulls,
    COUNT(*) FILTER (WHERE Restaurant_discount_Promo IS NULL) AS Promo_discount_nulls,
    COUNT(*) FILTER (WHERE Restaurant_discount_Flat_offs IS NULL) AS Flat_discount_nulls,
    COUNT(*) FILTER (WHERE Gold_discount IS NULL) AS Gold_discount_nulls,
    COUNT(*) FILTER (WHERE Brand_pack_discount IS NULL) AS Brand_discount_nulls,
    COUNT(*) FILTER (WHERE Total IS NULL) AS Total_nulls,
    COUNT(*) FILTER (WHERE Rating IS NULL) AS Rating_nulls,
    COUNT(*) FILTER (WHERE Review IS NULL) AS Review_nulls,
    COUNT(*) FILTER (WHERE Cancellation_Rejection_reason IS NULL) AS Cancellation_reason_nulls,
    COUNT(*) FILTER (WHERE Restaurant_compensation_Cancellation IS NULL) AS Compensation_nulls,
    COUNT(*) FILTER (WHERE Restaurant_penalty IS NULL) AS Penalty_nulls,
    COUNT(*) FILTER (WHERE KPT_duration_minutes IS NULL) AS KPT_nulls,
    COUNT(*) FILTER (WHERE Rider_wait_time_minutes IS NULL) AS Rider_wait_nulls,
    COUNT(*) FILTER (WHERE Order_Ready_Marked IS NULL) AS Order_ready_marked_nulls,
    COUNT(*) FILTER (WHERE Customer_complaint_tag IS NULL) AS Customer_complaint_tag_nulls,
    COUNT(*) FILTER (WHERE Customer_ID IS NULL) AS Customer_ID_nulls
FROM food_delivery_order;


-- 3.5 Distinct Values

SELECT DISTINCT City
FROM food_delivery_order;

SELECT DISTINCT Subzone
FROM food_delivery_order;

SELECT DISTINCT Restaurant_name
FROM food_delivery_order;

SELECT DISTINCT Delivery
FROM food_delivery_order;

SELECT DISTINCT Customer_complaint_tag
FROM food_delivery_order;


-- 3.6 Numeric Range

SELECT
    MIN(Total),
    MAX(Total),
    AVG(Total)
FROM food_delivery_order;


-- 3.7 Date Range

SELECT
    MIN(Order_Placed_At),
    MAX(Order_Placed_At)
FROM food_delivery_order;


-- 3.8 Rider Waiting Time Range

SELECT
    MIN(Rider_wait_time_minutes),
    MAX(Rider_wait_time_minutes)
FROM food_delivery_order;


-- 3.9 Rating Range

SELECT
    MIN(Rating),
    MAX(Rating)
FROM food_delivery_order;


-- 3.10 Bill Subtotal Range

SELECT
    MIN(Bill_subtotal),
    MAX(Bill_subtotal)
FROM food_delivery_order;


-- 3.11 Negative Monetary Values

SELECT *
FROM food_delivery_order
WHERE Bill_subtotal < 0;

SELECT *
FROM food_delivery_order
WHERE Total < 0;


-- 3.12 Duplicate Record Verification

SELECT
    Restaurant_ID,
    Restaurant_name,
    Subzone,
    City,
    Order_ID,
    Order_Placed_At,
    Order_Status,
    Delivery,
    Distance,
    Items_in_order,
    Instructions,
    Discount_construct,
    Bill_subtotal,
    Packaging_charges,
    Restaurant_discount_Promo,
    Restaurant_discount_Flat_offs,
    Gold_discount,
    Brand_pack_discount,
    Total,
    Rating,
    Review,
    Cancellation_Rejection_reason,
    Restaurant_compensation_Cancellation,
    Restaurant_penalty,
    KPT_duration_minutes,
    Rider_wait_time_minutes,
    Order_Ready_Marked,
    Customer_complaint_tag,
    Customer_ID,
    COUNT(*) AS duplicate_count
FROM food_delivery_order
GROUP BY
    Restaurant_ID,
    Restaurant_name,
    Subzone,
    City,
    Order_ID,
    Order_Placed_At,
    Order_Status,
    Delivery,
    Distance,
    Items_in_order,
    Instructions,
    Discount_construct,
    Bill_subtotal,
    Packaging_charges,
    Restaurant_discount_Promo,
    Restaurant_discount_Flat_offs,
    Gold_discount,
    Brand_pack_discount,
    Total,
    Rating,
    Review,
    Cancellation_Rejection_reason,
    Restaurant_compensation_Cancellation,
    Restaurant_penalty,
    KPT_duration_minutes,
    Rider_wait_time_minutes,
    Order_Ready_Marked,
    Customer_complaint_tag,
    Customer_ID
HAVING COUNT(*) > 1;


-- ============================================================
-- 4. FEATURE ENGINEERING
-- ============================================================


-- 4.1 Total Discount

ALTER TABLE food_delivery_order
ADD COLUMN total_discount numeric;

UPDATE food_delivery_order
SET total_discount =
    COALESCE(Restaurant_discount_Promo, 0)
    + COALESCE(Restaurant_discount_Flat_offs, 0)
    + COALESCE(Gold_discount, 0)
    + COALESCE(Brand_pack_discount, 0);


-- 4.2 Discount Percentage

ALTER TABLE food_delivery_order
ADD COLUMN discount_percentage numeric;

UPDATE food_delivery_order
SET discount_percentage =
    ROUND(
        (total_discount / NULLIF(Bill_subtotal, 0)) * 100,
        2
    );


-- 4.3 Distance Category

ALTER TABLE food_delivery_order
ADD COLUMN distances_categories varchar(25);

UPDATE food_delivery_order
SET distances_categories =
    CASE
        WHEN TRIM(LOWER(Distance)) IN ('<1km', '<1')
            THEN 'near'
        WHEN CAST(
            REPLACE(REPLACE(LOWER(Distance), 'km', ''), ' ', '')
            AS numeric
        ) < 2
            THEN 'near'
        WHEN CAST(
            REPLACE(REPLACE(LOWER(Distance), 'km', ''), ' ', '')
            AS numeric
        ) BETWEEN 2 AND 5
            THEN 'medium'
        ELSE 'far'
    END;


-- 4.4 Order Value Category

ALTER TABLE food_delivery_order
ADD COLUMN order_value_category varchar(20);

UPDATE food_delivery_order
SET order_value_category =
    CASE
        WHEN Total < 300 THEN 'Low'
        WHEN Total BETWEEN 300 AND 700 THEN 'Medium'
        ELSE 'High'
    END;


-- 4.5 Order Hour

ALTER TABLE food_delivery_order
ADD COLUMN order_hour int;

UPDATE food_delivery_order
SET order_hour = EXTRACT(HOUR FROM Order_Placed_At);


-- 4.6 Time Slot

ALTER TABLE food_delivery_order
ADD COLUMN time_slot varchar(25);

UPDATE food_delivery_order
SET time_slot =
    CASE
        WHEN order_hour BETWEEN 6 AND 11 THEN 'Breakfast'
        WHEN order_hour BETWEEN 12 AND 15 THEN 'Lunch'
        WHEN order_hour BETWEEN 16 AND 18 THEN 'Snacks'
        WHEN order_hour BETWEEN 19 AND 23 THEN 'Dinner'
        ELSE 'Late Night'
    END;


-- 4.7 Complaint Flag

ALTER TABLE food_delivery_order
ADD COLUMN complaint_flag varchar(5);

UPDATE food_delivery_order
SET complaint_flag =
    CASE
        WHEN Customer_complaint_tag IS NULL THEN 'No'
        ELSE 'Yes'
    END;


-- ============================================================
-- 5. BUSINESS ANALYSIS
-- ============================================================


-- Query 1: Restaurants with the Highest Average Kitchen Preparation Time (KPT)

SELECT
    Restaurant_name,
    AVG(KPT_duration_minutes) AS avg_kpt
FROM food_delivery_order
GROUP BY Restaurant_name
ORDER BY avg_kpt DESC;


-- Query 2: Restaurants with the Highest Average Rider Waiting Time

SELECT
    Restaurant_name,
    AVG(Rider_wait_time_minutes) AS avg_rider_wait
FROM food_delivery_order
GROUP BY Restaurant_name
ORDER BY avg_rider_wait DESC;


-- Query 3: Restaurant Contributing the Most Revenue

WITH revenue_cte AS (
    SELECT
        Restaurant_name,
        SUM(Total) AS revenue
    FROM food_delivery_order
    GROUP BY Restaurant_name
)

SELECT
    DENSE_RANK() OVER (ORDER BY revenue DESC) AS revenue_rank,
    Restaurant_name,
    revenue
FROM revenue_cte
ORDER BY revenue DESC
LIMIT 1;


-- Query 4: Restaurants with the Highest Number of Correctly Marked Ready Orders

SELECT
    Restaurant_name,
    COUNT(*) AS ready_orders
FROM food_delivery_order
WHERE LOWER(TRIM(Order_Ready_Marked)) = 'correctly'
GROUP BY Restaurant_name
ORDER BY ready_orders DESC;


-- Query 5: Rank Restaurants Based on Total Revenue

WITH revenue AS (
    SELECT
        Restaurant_name,
        SUM(Total) AS revenue
    FROM food_delivery_order
    GROUP BY Restaurant_name
)

SELECT
    *,
    DENSE_RANK() OVER (ORDER BY revenue DESC) AS restaurant_rank
FROM revenue;


-- Query 6: Restaurants Offering the Highest Effective Discount

SELECT
    Restaurant_name,
    ROUND(
        100.0 * SUM(COALESCE(total_discount, 0))
        / NULLIF(SUM(Bill_subtotal), 0),
        2
    ) AS effective_discount_pct
FROM food_delivery_order
GROUP BY Restaurant_name
ORDER BY effective_discount_pct DESC;


-- Query 7: Restaurants Receiving Customer Complaints

SELECT
    Restaurant_name,
    COUNT(
        CASE
            WHEN Customer_complaint_tag IS NOT NULL THEN 1
        END
    ) AS customer_complaints
FROM food_delivery_order
GROUP BY Restaurant_name
ORDER BY customer_complaints DESC;


-- Query 8: Restaurants with the Highest Penalty

SELECT
    Restaurant_name,
    SUM(COALESCE(Restaurant_penalty, 0)) AS total_penalty
FROM food_delivery_order
GROUP BY Restaurant_name
ORDER BY total_penalty DESC;


-- Query 9: Restaurants Where Rider Waiting Time Exceeds 10 Minutes

SELECT
    Restaurant_name,
    COUNT(*) AS order_exceeding_10min
FROM food_delivery_order
WHERE Rider_wait_time_minutes > 10
GROUP BY Restaurant_name
ORDER BY order_exceeding_10min DESC;


-- Query 10: Restaurant-Level KPT and Rider Waiting-Time Metrics

SELECT
    Restaurant_name,
    ROUND(AVG(KPT_duration_minutes), 2) AS avg_kpt,
    ROUND(AVG(Rider_wait_time_minutes), 2) AS avg_rider_wait
FROM food_delivery_order
GROUP BY Restaurant_name
ORDER BY avg_kpt DESC;


-- Query 11: Hour of the Day with the Highest Number of Orders

SELECT
    EXTRACT(HOUR FROM Order_Placed_At) AS order_hour,
    COUNT(*) AS total_orders
FROM food_delivery_order
GROUP BY EXTRACT(HOUR FROM Order_Placed_At)
ORDER BY total_orders DESC;


-- Query 12: Discount and Order Value Metrics for Relationship Analysis

WITH order_discount AS (
    SELECT
        Total,
        COALESCE(Restaurant_discount_Promo, 0)
        + COALESCE(Restaurant_discount_Flat_offs, 0)
        + COALESCE(Gold_discount, 0)
        + COALESCE(Brand_pack_discount, 0) AS total_discount
    FROM food_delivery_order
)

SELECT
    CASE
        WHEN total_discount = 0 THEN 'No discount'
        WHEN total_discount < 50 THEN 'Low discount'
        WHEN total_discount < 100 THEN 'Medium discount'
        ELSE 'High discount'
    END AS discount_band,
    COUNT(*) AS order_count,
    ROUND(AVG(total_discount), 2) AS avg_discount,
    ROUND(AVG(Total), 2) AS avg_order_value
FROM order_discount
GROUP BY discount_band
ORDER BY
    CASE
        WHEN discount_band = 'No discount' THEN 1
        WHEN discount_band = 'Low discount' THEN 2
        WHEN discount_band = 'Medium discount' THEN 3
        ELSE 4
    END;


-- Query 13: Subzone Generating the Highest Total Revenue

SELECT
    Subzone,
    ROUND(SUM(Total), 2) AS total_revenue
FROM food_delivery_order
GROUP BY Subzone
ORDER BY total_revenue DESC;


-- Query 14: Monthly Order Trend

SELECT
    DATE_TRUNC('month', Order_Placed_At) AS month,
    COUNT(*) AS total_orders
FROM food_delivery_order
GROUP BY DATE_TRUNC('month', Order_Placed_At)
ORDER BY month;


-- Query 15: Restaurant Performance Classification

SELECT
    Restaurant_name,
    ROUND(AVG(Rating), 2) AS avg_rating,
    ROUND(AVG(KPT_duration_minutes), 2) AS avg_kpt,
    CASE
        WHEN AVG(Rating) >= 4.5
             AND AVG(KPT_duration_minutes) <= 15
            THEN 'Excellent'
        WHEN AVG(Rating) >= 4
             AND AVG(KPT_duration_minutes) <= 15
            THEN 'Good'
        ELSE 'Needs Improvement'
    END AS performance
FROM food_delivery_order
GROUP BY Restaurant_name
ORDER BY avg_rating DESC;


-- ============================================================
-- END OF FOOD DELIVERY DATA ANALYSIS
-- ============================================================

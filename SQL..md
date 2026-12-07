FOOD DELIVERY DATA ANALYSIS
PostgreSQL ANALYSIS

create table food_delivery_order(
Restaurant_ID text,
Restaurant_name text,
Subzone	text,
City text,
Order_ID text,
Order_Placed_At Timestamp,
Order_Status text,
Delivery text,
Distance text,
Items_in_order text,
Instructions text,
Discount_construct text,
Bill_subtotal numeric,
Packaging_charges numeric,
Restaurant_discount_Promo	 numeric,
Restaurant_discount_Flat_offs numeric,
Gold_discount numeric,
Brand_pack_discount numeric,
Total numeric,
Rating numeric,
Review text,
Cancellation_Rejection_reason text,
Restaurant_compensation_Cancellation numeric,
Restaurant_penalty  numeric,
KPT_duration_minutes numeric,
Rider_wait_time_minutes numeric,
Order_Ready_Marked	 text,
Customer_complaint_tag text,
Customer_ID text
);
select*from food_delivery_order;

DATA CLEANING:

Select Count(*) As total_rows
from food_delivery_order;

--Duplicate Rows
Select count(*)as total rows,
count(distinct row(Restaurant_ID,
Restaurant_name ,
Subzone	,
City ,
Order_ID ,
Order_Status ,
Delivery ,
Distance ,
Items_in_order ,
Instructions ,
Discount_construct ,
Bill_subtotal ,
Packaging_charges ,
Restaurant_discount_Promo,
Restaurant_discount_Flat_offs ,
Gold_discount ,
Brand_pack_discount ,
Total ,
Rating ,
Review ,
Cancellation_Rejection_reason ,
Restaurant_compensation_Cancellation ,
Restaurant_penalty ,
KPT_duration_minutes ,
Rider_wait_time_minutes ,
Order_Ready_Marked,
Customer_complaint_tag ,
Customer_ID
))as unique_rows from food_delivery_order;



--Unique primary key
select count(*) as total_rows,
count(distinct order_id) as unique_order_id
from food_delivery_order;

--Null values
SELECT COUNT(*) FILTER (WHERE Restaurant_ID IS NULL) AS Restaurant_ID_nulls,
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
 COUNT(*) FILTER (WHERE order_ready_marked IS NULL) AS order_ready_marked_nulls,
 COUNT(*) FILTER (WHERE customer_complaint_tag IS NULL) AS customer_complaint_tag_nulls,
 COUNT(*) FILTER (WHERE customer_id IS NULL) AS customer_id_nulls
 FROM food_delivery_order;

--Distinct values

select distinct city
from food_delivery_order;

select distinct subzone
from food_delivery_order;

select distinct restaurant_name
from food_delivery_order;

select distinct delivery
from food_delivery_order;

select distinct customer_complaint_tag
from food_delivery_order;

--Numeric range

SELECT
MIN(total),
MAX(total),
AVG(total)
FROM food_delivery_order;

--Data range
SELECT
MIN(order_placed_at),
MAX(order_placed_at)
FROM food_delivery_order;

SELECT
MIN(rider_wait_time_minutes),
MAX(rider_wait_time_minutes)
FROM food_delivery_order;

SELECT
MIN(rating),
MAX(rating)
FROM food_delivery_order;

SELECT
MIN(bill_subtotal),
MAX(bill_subtotal)
FROM food_delivery_order;

--Negative monetary values

select *from food_delivery_order
where bill_subtotal<0;

select *from food_delivery_order
where total<0;

--check duplicates
SELECT
    restaurant_id,
    restaurant_name,
    subzone,
    city,
    order_id,
    order_placed_at,
    order_status,
    delivery,
    distance,
    items_in_order,
    instructions,
    discount_construct,
    bill_subtotal,
    packaging_charges,
    restaurant_discount_promo,
    restaurant_discount_flat_offs,
    gold_discount,
    brand_pack_discount,
    total,
    rating,
    review,
    cancellation_rejection_reason,
    restaurant_compensation_cancellation,
    restaurant_penalty,
    kpt_duration_minutes,
    rider_wait_time_minutes,
    order_ready_marked,
    customer_complaint_tag,
    customer_id,
    COUNT(*) AS duplicate_count
FROM food_delivery_order
GROUP BY
    restaurant_id,
    restaurant_name,
    subzone,
    city,
    order_id,
    order_placed_at,
    order_status,
    delivery,
    distance,
    items_in_order,
    instructions,
    discount_construct,
    bill_subtotal,
    packaging_charges,
    restaurant_discount_promo,
    restaurant_discount_flat_offs,
    gold_discount,
    brand_pack_discount,
    total,
    rating,
    review,
    cancellation_rejection_reason,
    restaurant_compensation_cancellation,
    restaurant_penalty,
    kpt_duration_minutes,
    rider_wait_time_minutes,
    order_ready_marked,
    customer_complaint_tag,
    customer_id
HAVING COUNT(*) > 1;


--FEATURE ENGINNERING

**1.**Total discount:
alter table food_delivery_order
add column total_discount numeric;
update  food_delivery_order
set total_discount= coalesce(restaurant_discount_promo,0)
+coalesce(restaurant_discount_flat_offs,0)
+coalesce(gold_discount,0)
+coalesce(brand_pack_discount,0);

**2.**Discount percentage:
ALTER TABLE food_delivery_order
ADD COLUMN discount_percentage NUMERIC;

UPDATE food_delivery_order
SET discount_percentage =
ROUND(
(total_discount /NULLIF (bill_subtotal,0))
* 100,
2
);

**3.**Distance category:
alter table food_delivery_order
add column distances_categories varchar(25);


UPDATE food_delivery_order
SET distances_categories =
CASE
    WHEN TRIM(LOWER(distance)) IN ('<1km', '<1')
        THEN 'near'
    WHEN CAST(
        REPLACE(REPLACE(LOWER(distance), 'km', ''), ' ', '')
        AS NUMERIC
    ) < 2 THEN 'near'
    WHEN CAST(
        REPLACE(REPLACE(LOWER(distance), 'km', ''), ' ', '')
        AS NUMERIC
    ) BETWEEN 2 AND 5 THEN 'medium'
    ELSE 'far'
END;

**4.**ALTER TABLE food_delivery_order
ADD COLUMN order_value_category VARCHAR(20);

UPDATE food_delivery_order
SET order_value_category =
CASE
When total < 300 THEN 'Low'
When total BETWEEN 300 and 700 THEN 'Medium'
else 'High'
End;


**5.**ALTER TABLE food_delivery_order
ADD COLUMN order_hour INT;

UPDATE food_delivery_order
SET order_hour = EXTRACT(HOUR FROM order_placed_at);


**6.**Alter table food_delivery_order
add column time_slot varchar(25);
update food_delivery_order
set time_slot=
case
WHEN order_hour BETWEEN 6 AND 11 THEN 'Breakfast'
WHEN order_hour BETWEEN 12 AND 15 THEN 'Lunch'
WHEN order_hour BETWEEN 16 AND 18 THEN 'Snacks'
WHEN order_hour BETWEEN 19 AND 23 THEN 'Dinner'
ELSE 'Late Night'
END;

**7.**COMPLAINT FLAG:
ALTER TABLE food_delivery_order
ADD COLUMN complaint_flag VARCHAR(5);

UPDATE food_delivery_order
SET complaint_flag =
CASE
WHEN customer_complaint_tag IS NULL THEN 'No'
ELSE 'Yes'
END;

Business Analysis:
1.Which retaurants have highest average kitchen preparation time(KPT).
 Select
 restaurant_name,
 avg(kpt_duration_minutes)as avg_kpt
 from food_delivery_order
 group by restaurant_name
 order by avg_kpt desc;

 2.Which restaurants have the highest average rider waiting time before pickup?
 Select
 restaurant_name,
 avg(rider_wait_time_minutes)as avg_rider_wait
 from food_delivery_order
 group by restaurant_name
 order by avg_rider_wait desc;


3.Which restaurant contribute  the most revenue?
with revenue_cte as(
select
restaurant_name,
sum(total)as revenue
from food_delivery_order
group by restaurant_name
)
select
dense_rank()over(order by revenue desc)as revenue_rank,
restaurant_name,revenue
from revenue_cte
order by revenue desc limit 1;

4.Which restuarants  have the highest number of correctly marked ready orders?
select
restaurant_name,
count(*)as ready_orders
from food_delivery_order
WHERE LOWER(TRIM(order_ready_marked)) = 'correctly'
group by restaurant_name
order by ready_orders desc;

5.Rank restuarnat based on total revenue generated.
WITH revenue AS
(
SELECT restaurant_name,
       SUM(total) AS revenue
FROM food_delivery_order
GROUP BY restaurant_name
)

SELECT *,
DENSE_RANK() OVER(ORDER BY revenue DESC) AS restaurant_rank
FROM revenue;

6.Restaurant offering highest effective discount.
select
restaurant_name,
ROUND(100.0*SUM(Coalesce(total_discount,0))/nullif(sum(bill_subtotal),0),2)
as effective_discount_pct
from food_delivery_order
group by restaurant_name
order by effective_discount_pct desc;

7.Restaurant receiving customer complaints.
select
restaurant_name,
count(
case
when customer_complaint_tag is not  null then 1
end
) as customer_complaints
from food_delivery_order
group by restaurant_name
order by customer_complaints desc;

8.Restaurant with highest penalty.
select restaurant_name,
sum(coalesce(restaurant_penalty,0))as total_penalty
from food_delivery_order
group by restaurant_name
order by total_penalty desc;

9.Restaurant where rider wait time exceeds 10 minutes.
Select
restaurant_name,
count(*)as order_exceeding_10min
from food_delivery_order
where rider_wait_time_minutes > 10
group by restaurant_name
order by order_exceeding_10min desc;


10.Prepare restaurants level KPT and rider waiting-time metrics for relationship analysis.
select
restaurant_name,
round(avg(kpt_duration_minutes),2)as avg_kpt,
round(avg(rider_wait_time_minutes),2)as avg_rider_wait
from food_delivery_order
group by restaurant_name
order by avg_kpt desc;

11.Which hour of day receives the highest number of orders?
 select
 extract(hour from order_placed_at)as order_hour,
 count(*)as total_orders
 from food_delivery_order
 group by extract(hour from order_placed_at)
 order by total_orders desc;
 
 
12.Prepare discount and order value metrics for relationship analysis.
 
 WITH order_discount AS (
    SELECT
        total,
        COALESCE(restaurant_discount_promo, 0)
        + COALESCE(restaurant_discount_flat_offs, 0)
        + COALESCE(gold_discount, 0)
        + COALESCE(brand_pack_discount, 0) AS total_discount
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
    ROUND(AVG(total), 2) AS avg_order_value
FROM order_discount
GROUP BY discount_band
ORDER BY
    CASE
        WHEN discount_band = 'No discount' THEN 1
        WHEN discount_band = 'Low discount' THEN 2
        WHEN discount_band = 'Medium discount' THEN 3
        ELSE 4
    END;

13. which subzone generates the highest total revenue?
select
subzone,
round(sum(total),2)as
total_revenue
from food_delivery_order
group by subzone
order by total_revenue desc;


14. Determining Monthly order trend.
select
Date_trunc('month' , order_placed_at)as month,
count(*)total_orders
from food_delivery_order
group by Date_trunc('month',order_placed_at)
order by month;

 15.Restaurant performance classification
SELECT
restaurant_name,
ROUND(AVG(rating),2) AS avg_rating,
ROUND(AVG(kpt_duration_minutes),2) AS avg_kpt,
CASE
WHEN AVG(rating)>=4.5
AND AVG(kpt_duration_minutes)<=15
THEN 'Excellent'
WHEN AVG(rating)>=4
AND AVG(KPT_duration_minutes)<=15
THEN 'Good'
ELSE 'Needs Improvement'
END AS performance
FROM food_delivery_order
GROUP BY restaurant_name
ORDER BY avg_rating DESC;

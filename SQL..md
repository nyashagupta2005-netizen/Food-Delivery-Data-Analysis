### **FOOD DELIVERY DATA ANALYSIS**

#### **PostgreSQL ANALYSIS**



create table food\_delivery\_order(

Restaurant\_ID text,

Restaurant\_name text,

Subzone	text,

City text,

Order\_ID text,

Order\_Placed\_At Timestamp,

Order\_Status text,

Delivery text,

Distance text,

Items\_in\_order text,

Instructions text,

Discount\_construct text,

Bill\_subtotal numeric,

Packaging\_charges numeric,

Restaurant\_discount\_Promo	 numeric,

Restaurant\_discount\_Flat\_offs numeric,

Gold\_discount numeric,

Brand\_pack\_discount numeric,

Total numeric,

Rating numeric,

Review text,

Cancellation\_Rejection\_reason text,

Restaurant\_compensation\_Cancellation numeric,

Restaurant\_penalty  numeric,

KPT\_duration\_minutes numeric,

Rider\_wait\_time\_minutes numeric,

Order\_Ready\_Marked	 text,

Customer\_complaint\_tag text,

Customer\_ID text

);

select\*from food\_delivery\_order;



##### DATA CLEANING:



Select Count(\*) As total\_rows

from food\_delivery\_order;



###### \--Duplicate Rows

Select count(\*)as total rows,

count(distinct row(Restaurant\_ID,

Restaurant\_name ,

Subzone	,

City ,

Order\_ID ,

Order\_Status ,

Delivery ,

Distance ,

Items\_in\_order ,

Instructions ,

Discount\_construct ,

Bill\_subtotal ,

Packaging\_charges ,

Restaurant\_discount\_Promo,

Restaurant\_discount\_Flat\_offs ,

Gold\_discount ,

Brand\_pack\_discount ,

Total ,

Rating ,

Review ,

Cancellation\_Rejection\_reason ,

Restaurant\_compensation\_Cancellation ,

Restaurant\_penalty ,

KPT\_duration\_minutes ,

Rider\_wait\_time\_minutes ,

Order\_Ready\_Marked,

Customer\_complaint\_tag ,

Customer\_ID

))as unique\_rows from food\_delivery\_order;







###### \--Unique primary key

select count(\*) as total\_rows,

count(distinct order\_id) as unique\_order\_id

from food\_delivery\_order;



###### \--Null values

SELECT COUNT(\*) FILTER (WHERE Restaurant\_ID IS NULL) AS Restaurant\_ID\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Restaurant\_name IS NULL) AS Restaurant\_name\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Subzone IS NULL) AS Subzone\_nulls,

&#x20;COUNT(\*) FILTER (WHERE City IS NULL) AS City\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Order\_ID IS NULL) AS Order\_ID\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Order\_Placed\_At IS NULL) AS Order\_Placed\_At\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Order\_Status IS NULL) AS Order\_Status\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Delivery IS NULL) AS Delivery\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Distance IS NULL) AS Distance\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Items\_in\_order IS NULL) AS Items\_in\_order\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Instructions IS NULL) AS Instructions\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Discount\_construct IS NULL) AS Discount\_construct\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Bill\_subtotal IS NULL) AS Bill\_subtotal\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Packaging\_charges IS NULL) AS Packaging\_charges\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Restaurant\_discount\_Promo IS NULL) AS Promo\_discount\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Restaurant\_discount\_Flat\_offs IS NULL) AS Flat\_discount\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Gold\_discount IS NULL) AS Gold\_discount\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Brand\_pack\_discount IS NULL) AS Brand\_discount\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Total IS NULL) AS Total\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Rating IS NULL) AS Rating\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Review IS NULL) AS Review\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Cancellation\_Rejection\_reason IS NULL) AS Cancellation\_reason\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Restaurant\_compensation\_Cancellation IS NULL) AS Compensation\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Restaurant\_penalty IS NULL) AS Penalty\_nulls,

&#x20;COUNT(\*) FILTER (WHERE KPT\_duration\_minutes IS NULL) AS KPT\_nulls,

&#x20;COUNT(\*) FILTER (WHERE Rider\_wait\_time\_minutes IS NULL) AS Rider\_wait\_nulls,

&#x20;COUNT(\*) FILTER (WHERE order\_ready\_marked IS NULL) AS order\_ready\_marked\_nulls,

&#x20;COUNT(\*) FILTER (WHERE customer\_complaint\_tag IS NULL) AS customer\_complaint\_tag\_nulls,

&#x20;COUNT(\*) FILTER (WHERE customer\_id IS NULL) AS customer\_id\_nulls

&#x20;FROM food\_delivery\_order;

##### 

###### \--Distinct values



select distinct city

from food\_delivery\_order;



select distinct subzone

from food\_delivery\_order;



select distinct restaurant\_name

from food\_delivery\_order;



select distinct delivery

from food\_delivery\_order;



select distinct customer\_complaint\_tag

from food\_delivery\_order;



###### \--Numeric range



SELECT

MIN(total),

MAX(total),

AVG(total)

FROM food\_delivery\_order;



###### \--Data range

SELECT

MIN(order\_placed\_at),

MAX(order\_placed\_at)

FROM food\_delivery\_order;



SELECT

MIN(rider\_wait\_time\_minutes),

MAX(rider\_wait\_time\_minutes)

FROM food\_delivery\_order;



SELECT

MIN(rating),

MAX(rating)

FROM food\_delivery\_order;



SELECT

MIN(bill\_subtotal),

MAX(bill\_subtotal)

FROM food\_delivery\_order;



###### \--Negative monetary values



select \*from food\_delivery\_order

where bill\_subtotal<0;



select \*from food\_delivery\_order

where total<0;



###### \--check duplicates

SELECT

&#x20;   restaurant\_id,

&#x20;   restaurant\_name,

&#x20;   subzone,

&#x20;   city,

&#x20;   order\_id,

&#x20;   order\_placed\_at,

&#x20;   order\_status,

&#x20;   delivery,

&#x20;   distance,

&#x20;   items\_in\_order,

&#x20;   instructions,

&#x20;   discount\_construct,

&#x20;   bill\_subtotal,

&#x20;   packaging\_charges,

&#x20;   restaurant\_discount\_promo,

&#x20;   restaurant\_discount\_flat\_offs,

&#x20;   gold\_discount,

&#x20;   brand\_pack\_discount,

&#x20;   total,

&#x20;   rating,

&#x20;   review,

&#x20;   cancellation\_rejection\_reason,

&#x20;   restaurant\_compensation\_cancellation,

&#x20;   restaurant\_penalty,

&#x20;   kpt\_duration\_minutes,

&#x20;   rider\_wait\_time\_minutes,

&#x20;   order\_ready\_marked,

&#x20;   customer\_complaint\_tag,

&#x20;   customer\_id,

&#x20;   COUNT(\*) AS duplicate\_count

FROM food\_delivery\_order

GROUP BY

&#x20;   restaurant\_id,

&#x20;   restaurant\_name,

&#x20;   subzone,

&#x20;   city,

&#x20;   order\_id,

&#x20;   order\_placed\_at,

&#x20;   order\_status,

&#x20;   delivery,

&#x20;   distance,

&#x20;   items\_in\_order,

&#x20;   instructions,

&#x20;   discount\_construct,

&#x20;   bill\_subtotal,

&#x20;   packaging\_charges,

&#x20;   restaurant\_discount\_promo,

&#x20;   restaurant\_discount\_flat\_offs,

&#x20;   gold\_discount,

&#x20;   brand\_pack\_discount,

&#x20;   total,

&#x20;   rating,

&#x20;   review,

&#x20;   cancellation\_rejection\_reason,

&#x20;   restaurant\_compensation\_cancellation,

&#x20;   restaurant\_penalty,

&#x20;   kpt\_duration\_minutes,

&#x20;   rider\_wait\_time\_minutes,

&#x20;   order\_ready\_marked,

&#x20;   customer\_complaint\_tag,

&#x20;   customer\_id

HAVING COUNT(\*) > 1;





###### \--FEATURE ENGINNERING



\*\*1.\*\*Total discount:

alter table food\_delivery\_order

add column total\_discount numeric;

update  food\_delivery\_order

set total\_discount= coalesce(restaurant\_discount\_promo,0)

+coalesce(restaurant\_discount\_flat\_offs,0)

+coalesce(gold\_discount,0)

+coalesce(brand\_pack\_discount,0);



\*\*2.\*\*Discount percentage:

ALTER TABLE food\_delivery\_order

ADD COLUMN discount\_percentage NUMERIC;



UPDATE food\_delivery\_order

SET discount\_percentage =

ROUND(

(total\_discount /NULLIF (bill\_subtotal,0))

\* 100,

2

);



\*\*3.\*\*Distance category:

alter table food\_delivery\_order

add column distances\_categories varchar(25);





UPDATE food\_delivery\_order

SET distances\_categories =

CASE

&#x20;   WHEN TRIM(LOWER(distance)) IN ('<1km', '<1')

&#x20;       THEN 'near'

&#x20;   WHEN CAST(

&#x20;       REPLACE(REPLACE(LOWER(distance), 'km', ''), ' ', '')

&#x20;       AS NUMERIC

&#x20;   ) < 2 THEN 'near'

&#x20;   WHEN CAST(

&#x20;       REPLACE(REPLACE(LOWER(distance), 'km', ''), ' ', '')

&#x20;       AS NUMERIC

&#x20;   ) BETWEEN 2 AND 5 THEN 'medium'

&#x20;   ELSE 'far'

END;



\*\*4.\*\*ALTER TABLE food\_delivery\_order

ADD COLUMN order\_value\_category VARCHAR(20);



UPDATE food\_delivery\_order

SET order\_value\_category =

CASE

When total < 300 THEN 'Low'

When total BETWEEN 300 and 700 THEN 'Medium'

else 'High'

End;





\*\*5.\*\*ALTER TABLE food\_delivery\_order

ADD COLUMN order\_hour INT;



UPDATE food\_delivery\_order

SET order\_hour = EXTRACT(HOUR FROM order\_placed\_at);





\*\*6.\*\*Alter table food\_delivery\_order

add column time\_slot varchar(25);

update food\_delivery\_order

set time\_slot=

case

WHEN order\_hour BETWEEN 6 AND 11 THEN 'Breakfast'

WHEN order\_hour BETWEEN 12 AND 15 THEN 'Lunch'

WHEN order\_hour BETWEEN 16 AND 18 THEN 'Snacks'

WHEN order\_hour BETWEEN 19 AND 23 THEN 'Dinner'

ELSE 'Late Night'

END;



\*\*7.\*\*COMPLAINT FLAG:

ALTER TABLE food\_delivery\_order

ADD COLUMN complaint\_flag VARCHAR(5);



UPDATE food\_delivery\_order

SET complaint\_flag =

CASE

WHEN customer\_complaint\_tag IS NULL THEN 'No'

ELSE 'Yes'

END;



##### Business Analysis:

1.Which retaurants have highest average kitchen preparation time(KPT).

&#x20;Select

&#x20;restaurant\_name,

&#x20;avg(kpt\_duration\_minutes)as avg\_kpt

&#x20;from food\_delivery\_order

&#x20;group by restaurant\_name

&#x20;order by avg\_kpt desc;



&#x20;2.Which restaurants have the highest average rider waiting time before pickup?

&#x20;Select

&#x20;restaurant\_name,

&#x20;avg(rider\_wait\_time\_minutes)as avg\_rider\_wait

&#x20;from food\_delivery\_order

&#x20;group by restaurant\_name

&#x20;order by avg\_rider\_wait desc;





3.Which restaurant contribute  the most revenue?

with revenue\_cte as(

select

restaurant\_name,

sum(total)as revenue

from food\_delivery\_order

group by restaurant\_name

)

select

dense\_rank()over(order by revenue desc)as revenue\_rank,

restaurant\_name,revenue

from revenue\_cte

order by revenue desc limit 1;



4.Which restuarants  have the highest number of correctly marked ready orders?

select

restaurant\_name,

count(\*)as ready\_orders

from food\_delivery\_order

WHERE LOWER(TRIM(order\_ready\_marked)) = 'correctly'

group by restaurant\_name

order by ready\_orders desc;



5.Rank restuarnat based on total revenue generated.

WITH revenue AS

(

SELECT restaurant\_name,

&#x20;      SUM(total) AS revenue

FROM food\_delivery\_order

GROUP BY restaurant\_name

)



SELECT \*,

DENSE\_RANK() OVER(ORDER BY revenue DESC) AS restaurant\_rank

FROM revenue;



6.Restaurant offering highest effective discount.

select

restaurant\_name,

ROUND(100.0\*SUM(Coalesce(total\_discount,0))/nullif(sum(bill\_subtotal),0),2)

as effective\_discount\_pct

from food\_delivery\_order

group by restaurant\_name

order by effective\_discount\_pct desc;



7.Restaurant receiving customer complaints.

select

restaurant\_name,

count(

case

when customer\_complaint\_tag is not  null then 1

end

) as customer\_complaints

from food\_delivery\_order

group by restaurant\_name

order by customer\_complaints desc;



8.Restaurant with highest penalty.

select restaurant\_name,

sum(coalesce(restaurant\_penalty,0))as total\_penalty

from food\_delivery\_order

group by restaurant\_name

order by total\_penalty desc;



9.Restaurant where rider wait time exceeds 10 minutes.

Select

restaurant\_name,

count(\*)as order\_exceeding\_10min

from food\_delivery\_order

where rider\_wait\_time\_minutes > 10

group by restaurant\_name

order by order\_exceeding\_10min desc;





10.Prepare restaurants level KPT and rider waiting-time metrics for relationship analysis.

select

restaurant\_name,

round(avg(kpt\_duration\_minutes),2)as avg\_kpt,

round(avg(rider\_wait\_time\_minutes),2)as avg\_rider\_wait

from food\_delivery\_order

group by restaurant\_name

order by avg\_kpt desc;



11.Which hour of day receives the highest number of orders?

&#x20;select

&#x20;extract(hour from order\_placed\_at)as order\_hour,

&#x20;count(\*)as total\_orders

&#x20;from food\_delivery\_order

&#x20;group by extract(hour from order\_placed\_at)

&#x20;order by total\_orders desc;

&#x20;

&#x20;

12.Prepare discount and order value metrics for relationship analysis.

&#x20;

&#x20;WITH order\_discount AS (

&#x20;   SELECT

&#x20;       total,

&#x20;       COALESCE(restaurant\_discount\_promo, 0)

&#x20;       + COALESCE(restaurant\_discount\_flat\_offs, 0)

&#x20;       + COALESCE(gold\_discount, 0)

&#x20;       + COALESCE(brand\_pack\_discount, 0) AS total\_discount

&#x20;   FROM food\_delivery\_order

)

SELECT

&#x20;   CASE

&#x20;       WHEN total\_discount = 0 THEN 'No discount'

&#x20;       WHEN total\_discount < 50 THEN 'Low discount'

&#x20;       WHEN total\_discount < 100 THEN 'Medium discount'

&#x20;       ELSE 'High discount'

&#x20;   END AS discount\_band,

&#x20;   COUNT(\*) AS order\_count,

&#x20;   ROUND(AVG(total\_discount), 2) AS avg\_discount,

&#x20;   ROUND(AVG(total), 2) AS avg\_order\_value

FROM order\_discount

GROUP BY discount\_band

ORDER BY

&#x20;   CASE

&#x20;       WHEN discount\_band = 'No discount' THEN 1

&#x20;       WHEN discount\_band = 'Low discount' THEN 2

&#x20;       WHEN discount\_band = 'Medium discount' THEN 3

&#x20;       ELSE 4

&#x20;   END;



13\. which subzone generates the highest total revenue?

select

subzone,

round(sum(total),2)as

total\_revenue

from food\_delivery\_order

group by subzone

order by total\_revenue desc;





14\. Determining Monthly order trend.

select

Date\_trunc('month' , order\_placed\_at)as month,

count(\*)total\_orders

from food\_delivery\_order

group by Date\_trunc('month',order\_placed\_at)

order by month;



&#x20;15.Restaurant performance classification

SELECT

restaurant\_name,

ROUND(AVG(rating),2) AS avg\_rating,

ROUND(AVG(kpt\_duration\_minutes),2) AS avg\_kpt,

CASE

WHEN AVG(rating)>=4.5

AND AVG(kpt\_duration\_minutes)<=15

THEN 'Excellent'

WHEN AVG(rating)>=4

AND AVG(KPT\_duration\_minutes)<=15

THEN 'Good'

ELSE 'Needs Improvement'

END AS performance

FROM food\_delivery\_order

GROUP BY restaurant\_name

ORDER BY avg\_rating DESC;


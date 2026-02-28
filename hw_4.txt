USE my_db;

WITH sub AS (
    SELECT *
    FROM order_details
    WHERE quantity >10
)

SELECT sub.order_id, AVG(sub.quantity) AS avg_quantity FROM sub
GROUP BY sub.order_id;
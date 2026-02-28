USE my_db;


SELECT 
	sub.order_id, 
    AVG(sub.quantity) AS avg_quantity 
FROM (SELECT * FROM order_details where quantity >10) AS sub
GROUP BY sub.order_id;
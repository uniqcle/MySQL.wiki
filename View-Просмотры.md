```mysql

DROP VIEW IF EXISTS v_table; 

CREATE VIEW v_table AS
SELECT onum, amt*2, salers.sname FROM orders, salers
	WHERE salers.snum = orders.snum; 

SELECT * FROM v_table; 
```
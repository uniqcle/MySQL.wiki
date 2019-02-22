#### SELECT ####
```sql

SELECT DISTINCT column, AGG_FUNC(column_or_expression), …
FROM mytable
    JOIN another_table
      ON mytable.column = another_table.column
    WHERE constraint_expression
    GROUP BY column
    HAVING constraint_expression
    ORDER BY column ASC/DESC
    LIMIT count OFFSET COUNT;

-- Используем БД -- 
use shop;

--Вывести все наименования в таблице Brand
SELECT * 
 FROM brand; 

--Вывод только названия в таблице Category
SELECT name 
 FROM category;

SELECT onum, amt, odate, cnum, snum 
 FROM orders;

-- 3
SELECT amt, odate 
  FROM orders;
```

#### DISTINCT ####
```sql
--Вывести все уникальные значения скидок
SELECT DISTINCT discount 
  FROM category;  

-- 4
SELECT DISTINCT odate 
  FROM orders;
```

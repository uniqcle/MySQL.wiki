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
#### WHERE #### 
| Operator| Condition| SQL Example|  
|----------|---------|-----------|  
|=, !=, < <=, >, >= | Standard numerical operators | col_name != 4 |
| BETWEEN … AND … | Number is within range of two values (inclusive) | col_name BETWEEN 1.5 AND 10.5 |
| NOT BETWEEN … AND … | Number is not within range of two values (inclusive) | col_name NOT BETWEEN 1 AND 10 |
|IN (…) |Number exists in a list | col_name IN (2, 4, 6)|
| NOT IN (…) | Number does not exist in a list | col_name NOT IN (1, 3, 5) |
| = | Case sensitive exact string comparison (notice the single equals) | col_name = "abc" |
|!= or <> |Case sensitive exact string inequality comparison |col_name != "abcd" |
|LIKE | Case insensitive exact string comparison | col_name LIKE "ABC" |
|NOT LIKE | Case insensitive exact string inequality comparison | col_name NOT LIKE "ABCD" |
|% |Used anywhere in a string to match a sequence of zero or more characters (only with LIKE or NOT LIKE) | col_name LIKE "%AT%"(matches "AT", "ATTIC", "CAT" or even "BATS") |
| - | Used anywhere in a string to match a single character (only with LIKE or NOT LIKE) | col_name LIKE "AN_" 
(matches "AND", but not "AN") |

```sql
-- Операции в предложении WHERE

= равенство, <>или != неравенство
> больше чем, < меньше чем
>= больше или равно
<= меньше или равно
```
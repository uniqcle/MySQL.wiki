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

```sql
SELECT id, name 
  FROM category 
  WHERE name ='Мужская одежда'; 

SELECT name 
  FROM category 
  WHERE id = '2';

-- Вывести категории у которых скидка не равна нулю. 
SELECT * 
  FROM category 
  WHERE discount <> 0;

-- Вывести категории у которых скидка больше 5. 
SELECT * 
  FROM category 
  WHERE discount > 5;

-- Вывести категории у которых скидка больше 5 и меньше 15. 
SELECT * 
  FROM category 
  WHERE discount > 5 AND discount < 15;

-- вывести категории у которых скидка меньше 5 или больше или равен 10
SELECT * 
  FROM category 
  WHERE (discount > 5) OR (discount >=10);

-- Вывести покупателей, у кот. Рейтинг ниже 100 и это не Рим.
SELECT * 
  FROM customers 
  WHERE rating <= 100 AND NOT city = 'Rome';

-- 5 
SELECT odate, amt 
  FROM orders 
  WHERE odate = '1990-04-10';

-- 7
SELECT amt 
  FROM orders 
  WHERE amt > 1000;

-- 8
SELECT sname, city 
  FROM salers 
  WHERE city <> 'London';

-- 9
SELECT sname, city 
  FROM salers 
  WHERE sname > 'Motika';

-- AND (И), OR (ИЛИ), NOT (НЕ)

-- 11
SELECT * 
  FROM orders 
  WHERE amt > 1000 AND odate = '1990-06-10';

-- 12
SELECT amt 
  FROM orders 
  WHERE amt > 1000 AND amt < 4000;

-- 13
SELECT * 
  FROM salers 
  WHERE city = 'London' AND comm > 0.11;

-- 14
SELECT * 
  FROM salers 
  WHERE city = 'London' OR comm > 0.11;

-- 15
SELECT * 
  FROM customers 
  WHERE NOT city = 'London';

-- 16
SELECT * 
FROM  orders 
	WHERE NOT ((odate = '1990-03-10' AND snum > 1002) OR amt > 2000.00);
-- инвертированный результат 3003, 3009, 3007, 3010
-- результат без инверсии (без учета NOT) 3001, 3002, 3006, 3005, 3008, 3011

-- Выберите из таблицы заказов (orders) номера всех заказов, их суммы и даты.
SELECT onum, amt, odate 
  FROM orders;

-- Выберет строки из таблицы клиентов (customers), номер продавца которых равен 1001.
SELECT * 
  FROM customers 
  WHERE snum = 1001;

-- Выберите имена клиентов города San Jose и их рейтинг из таблицы клиентов (customers).
SELECT cname, rating 
  FROM customers 
  WHERE city = 'San Jose';

-- Выберите идентификаторы продавцов из таблицы заказов (orders), при этом исключите повторы.
SELECT DISTINCT snum 
  FROM orders;

-- Получите все ряды из таблицы заказов (orders), где сумма заказа больше 1000.
SELECT * 
  FROM orders 
  WHERE amt > 1000;

-- Выберите название города и имена продавцов в Лондоне с размером комиссионных выше 0.11 из таблицы продавцов (salers).
SELECT city, sname 
  FROM salers 
  WHERE city = 'London' AND comm > 0.11;

-- Выберите всех клиентов из таблицы клиентов (customers), у которых рейтинг меньше или равен 100 и они при этом не из Рима. В запросе должен использоваться оператор NOT.
SELECT * 
  FROM customers 
  WHERE rating <= 100 AND NOT city = 'Rome';

-- Упростите запрос: "SELECT * FROM salers WHERE comm < 0.12 OR comm = 0.12;".
SELECT * FROM salers 
  WHERE comm <= 0.12;

-- Подумайте, что будет выбрано в результате следующего запроса: 
"SELECT * FROM orders
        WHERE (amt < 1000 OR NOT (odate = '1990-03-10' AND cnum > 2003));"
-- ряды первой части условия 3001, 3003, 3007
-- ряды второй части условия 3005, 3009, 3008, 3010, 3011
```
#### IN ####
```sql
SELECT sname, city 
  FROM salers 
  WHERE city = 'London' OR city = "NEW YORK" OR city = "Barcelona"; 
-- или
SELECT sname, city 
  FROM salers 
  WHERE city IN ('London', 'New York', 'Barcelona');

-- 2
SELECT * 
  FROM salers 
  WHERE comm IN (0.11, 0.12, 0.13, 0.15);

-- Всех клиентов (таблица customers) продавцов Peel и Motika.
SELECT snum FROM salers WHERE sname IN('Peel', 'Motika');
SELECT cname FROM customers WHERE snum IN(1001, 1004);

SELECT cname 
  FROM customers 
  WHERE snum IN(SELECT snum FROM salers WHERE sname IN('Peel', 'Motika'));
```

#### BETWEEN ####
 (Диапазон) 
```sql
--Диапазон чисел
SELECT * FROM salers WHERE comm BETWEEN 0.11 AND 0.15;

-- Диапазон названий
SELECT * FROM salers WHERE sname BETWEEN 'A' AND 'Z';

-- 5
SELECT * 
  FROM salers 
  WHERE (comm BETWEEN 0.11 AND 0.15) AND comm NOT IN (0.11, 0.15);

Выберет все ряды из таблицы заказов (orders) за март-апрель
SELECT * 
  FROM orders 
  WHERE odate BETWEEN '1990-03-10' AND '1990-04-10'; 

Выведет всех клиентов, чьи имена находятся в диапазоне A-G включительно.
SELECT cname 
  FROM customers 
  WHERE cname BETWEEN 'A' AND 'G'; 
```
#### IS NULL ####

```sql
-- Вывести продавцов у которых нет имен
SELECT * 
  FROM salers 
  WHERE sname IS NULL;

-- 2
SELECT sname 
  FROM salers 
  WHERE sname IS NOT NULL;

-- Задание: Выберите все ряды с NULL-значениями из таблицы продавцов.
SELECT * 
  FROM customers 
  WHERE cname IS NULL;

-- Вывести категории у которых есть названия. Т.е не равно NULL
SELECT * 
  FROM category 
  WHERE name IS NOT NULL;
```
#### LIKE ####
Знак % указывает СУБД принимать все символы после слова и до  независимо от их количества.
```sql
SELECT * FROM `salers` 
  WHERE sname LIKE 'P%l';


-- 9  "%" - любое кол-во любых символов
SELECT * 
  FROM salers 
  WHERE sname LIKE 'Mot%';

-- 10
SELECT * 
  FROM salers 
  WHERE sname LIKE '%kin';

-- 11  "_" - 1 любой символ
SELECT * 
  FROM salers 
  WHERE sname LIKE 'P__l';

SELECT * 
  FROM `salers` 
  WHERE sname NOT LIKE 'P__l';


-- 12
SELECT * 
  FROM salers 
  WHERE sname LIKE '\_';

-- 13
SELECT * 
  FROM salers 
  WHERE sname LIKE '\%';

-- 14
SELECT * 
  FROM salers 
  WHERE sname = 'd\'Artanian';

-- 15
SELECT * 
  FROM salers 
  WHERE sname LIKE '%fk%';

-- 16
SELECT * 
  FROM salers 
  WHERE sname NOT LIKE '%fk%';

-- Всех представителей, чьи имена начинаются с латинской литеры "C".
SELECT * 
  FROM customers 
  WHERE cname LIKE 'C%'; 

-- Выберите всех представителей, чьи имена начинаются на латинскую литеру "D" и при этом заканчиваются  на латинскую литеру "n". Выборка проведите 2-мя различными способами (2 различных запроса, дающих одинаковый результат).

SELECT * 
  FROM customers 
  WHERE cname  LIKE 'D%s';

-- Выберите всех представителей, чьи имена заканчиваются на латинскую литеру "n", но при этом не начинаются на латинскую литеру "D".
SELECT * 
  FROM customers 
  WHERE cname LIKE '%n' AND NOT LIKE 'D%';
```
#### GROUP BY ####
```sql
-- 9
SELECT snum, MAX(amt), odate 
  FROM orders 
  GROUP BY snum;

-- 10
SELECT snum, odate, MAX(amt) 
  FROM orders 
  GROUP BY snum 
  ORDER BY 3;

-- 11
SELECT * 
  FROM salers 
  LIMIT 2;

-- 12
SELECT * 
  FROM salers 
  LIMIT 0, 2;

-- 13
SELECT snum, MAX(amt) 
  FROM orders 
  GROUP BY snum;

-- 14
SELECT snum, MAX(amt) AS res 
  FROM orders 
  GROUP BY snum 
  HAVING res > 2000;

-- 15
SELECT snum, MAX(amt) 
  FROM orders 
  GROUP BY snum 
  HAVING COUNT(snum) > 2;

-- Получите список городов (без повторов) и максимальный рейтинг для каждого из них из таблицы customers.
SELECT ccity, MAX(DISTINCT `rating`) 
  FROM customers 
  GROUP BY `ccity`;


-- Получите список городов (без повторов) и минимальный размер комиссионных для каждого из них из таблицы salers.
SELECT `sname`, MIN(`comm`) 
FROM `salers` 
GROUP BY `sname
```
#### ORDER BY #### 
```sql
-- Выборка и сортировака по имени
SELECT * 
  FROM category 
  ORDER BY name;

-- Вывести все категории товаров и отсортировать их по размеру скидки. Восходящая + Можно добавить ASC
SELECT * 
  FROM category 
  ORDER BY discount; 

-- Вывести все категории товаров и отсортировать их по размеру скидки. Нисходящая
SELECT * 
  FROM category 
  ORDER BY discount DESC;

-- Вывести все категории с ненулевой скидкой, и отсортировать их по размеру скидки в обратном порядке
SELECT * 
  FROM category 
  WHERE discount <> 0 
  ORDER BY discount DESC;

-- 4
SELECT * 
  FROM orders 
  ORDER BY onum;

-- 5
SELECT * 
  FROM salers 
  ORDER BY sname ASC;

-- 6
SELECT * 
  FROM salers 
  ORDER BY sname DESC;

-- 7
SELECT snum, amt, odate 
  FROM orders 
  ORDER BY snum, amt;

-- 8
SELECT snum, amt, odate 
  FROM orders 
  ORDER BY snum DESC, amt DESC;

--Выберите все заказы за 1990-03-10 из таблицы orders, упорядочив их по сумме в порядке возрастания
SELECT onum as 'Номер', amt 
	FROM orders 
	WHERE odate = '1990-03-10' 
	ORDER BY amt ASC; 
```
#### LIMIT #### 
```sql
-- Вывести первые 2 категории товаров
SELECT * 
  FROM category 
  LIMIT 2; 

-- Вывести первые 2 категории товаров по имени
SELECT * 
  FROM category 
  ORDER BY name 
  LIMIT 2;

-- Вывести первые 2 категории со скидкой не равной 0
SELECT * FROM category 
  WHERE discount <>0 LIMIT 2;

-- 3
SELECT sname, comm*100, '%' 
  FROM salers;

-- Выберите 2 последних заказа из таблицы orders
SELECT * 
	FROM orders
    	ORDER BY odate DESC
    	LIMIT 2 ; 

-- 13
SELECT * 
  FROM salers 
  ORDER BY snum DESC 
  LIMIT 1;
```

#### OFFSET ####
Смещение
```sql
SELECT * FROM `product` WHERE status = 1 ORDER BY id LIMIT 6 OFFSET 6;
```

#### INSERT ####
```sql
-- 3 вида вставок
INSERT INTO table2 
	VALUES (12, 'нзвание товара', 234.23); 

INSERT INTO table2 (name, price)
	VALUES ('название товара', 523.23);

INSERT INTO table2
	VALUES (NULL, 'название товара', 62.22);

INSERT INTO table2 (name, price) VALUES 
('товар1',3244.2),
('товар2',2314.2),
('товар3',2354.2),
('товар4',987.2),
('товар5',564.2),
('товар6',467.2),
('товар7',2.2);

INSERT INTO table2 (name, price)
	SELECT title, price FROM webformyself.salers;

-- Загрузка данных из файла
LOAD DATA
	INFILE 'D:/222.txt'
	INTO TABLE table4
	FIELDS TERMINATED BY '\t'
	LINES TERMINATED BY '\r\n';


INSERT INTO `customers` (`cnum`, `cname`, `city`, `rating`, `snum`) VALUES
(2001, 'Hoffman', 'London', 100, 1001),
(2002, 'Giovanni', 'Rome', 200, 1003),
(2003, 'Liu', 'San Jose', 200, 1002),
(2004, 'Grass', 'Berlin', 300, 1002),
(2006, 'Clemens', 'London', 100, 1001),
(2008, 'Cisneros', 'San Jose', 300, 1007),
(2007, 'Pereira', 'Rome', 100, 1004),
(2010, 'Dickens', 'LA', NULL, 1001);
----------------------------------------

INSERT INTO `orders` (`onum`, `amt`, `odate`, `cnum`, `snum`) VALUES
(3001, 18.69, '1990-03-10', 2008, 1007),
(3003, 767.19, '1990-03-10', 2001, 1001),
(3002, 1900.10, '1990-03-10', 2007, 1004),
(3005, 5160.45, '1990-03-10', 2003, 1002),
(3006, 1098.16, '1990-03-10', 2008, 1007),
(3009, 1713.23, '1990-04-10', 2002, 1003),
(3007, 75.75, '1990-04-10', 2004, 1002),
(3008, 4723.00, '1990-05-10', 2006, 1001),
(3010, 1309.95, '1990-06-10', 2004, 1002),
(3011, 9891.88, '1990-06-10', 2006, 1001);
----------------------------------------

INSERT INTO `salers` (`snum`, `sname`, `city`, `comm`) VALUES
(1001, 'Peel', 'London', 0.12),
(1002, 'Serres', 'San Jose', 0.13),
(1004, 'Motika', 'London', 0.11),
(1007, 'Rifkin', 'Barcelona', 0.15),
(1003, 'Axelrod', 'New York', 0.10);

--А также такая запись
INSERT INTO customers2 
  SET cname='Вася Пупкин', city='Васюки', rating=150, snum=1002, text='Какой-то текст';
```


#### Обновление UPDATE #### 
```sql
UPDATE table2
	SET 
	   name = CONCAT(name,' *'),
	   price = price*2.4
	WHERE id BETWEEN 15 AND 20;

UPDATE customers2 
SET 
   cname='John Doe', 
   city='LA' 
WHERE cnum=2013;

--Установить скидку 5% для id = 3 и 4.
UPDATE category 
SET 
   cat_alias = 5 
WHERE cat_id IN (3,4);
```

#### Удаление DELETE #### 

```sql
DELETE FROM category 
  WHERE id = 7;

DELETE FROM customers2 
  WHERE cname='вася пупкин';

DROP TABLE [IF EXISTS] `tbl_name`;
DROP DATABASE [IF EXISTS] `db_name`;

--Очистка таблицы
TRUNCATE TABLE income_o;  
```
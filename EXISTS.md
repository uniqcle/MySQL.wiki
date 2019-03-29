Оценивает подзапрос в предикате, что-то типа логического оператора if.
```mysql
# Выборка из таблицы продавцов только в случае, если есть клиенты с рейтингом больше 100
SELECT * FROM salers  WHERE EXISTS 
    	(SELECT * FROM customers WHERE rating > 100);

# Выборка продавцов из Сан-Хосе только в том случае, если есть клиенты с рейтингом больше 100
SELECT sname FROM salers WHERE city = 'San Jose' AND EXISTS (SELECT * FROM customers WHERE rating > 100);

# EXISTS с соотнесенным подзапросом... получаем продавцов, у которых есть клиенты
SELECT * FROM salers s WHERE EXISTS (
	SELECT * FROM customers c WHERE s.snum = c.snum
);

# Используя оператор EXISTS получите идентификаторы и имена продавцов, имеющих продажи с суммой более 2000
SELECT s.snum, s.sname FROM salers s WHERE EXISTS (
	SELECT o.snum FROM orders o WHERE amt > 2000 AND s.snum = o.snum
);
```
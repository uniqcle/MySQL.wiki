^ Начало строки

$ Конец строки

. Любой символ

a* Символ а может быть, а может не быть. 

а+ Символ а должен быть хотя бы 1 раз.

[abc] Диапазон (или А или B или С)

[^abc] Диапазон (не А или не B или не С)

```mysql
# Осуществляет поиск с помощью регулярных выражений. Возвращает 0 или 1.
SELECT 'a' REGEXP 'a';  // Вернет 1

SELECT 'a' REGEXP 'b'; // Вернет 0

# Выборираем ряды, где имена указаны только латиницей. 
SELECT * 
  FROM salers
  WHERE sname REGEXP '[A-Z]';

# Выбираем ряды, где имена указаны только кириллией. 
SELECT * 
  FROM salers
  WHERE sname REGEXP '[А-Я]';

# Выбираем ряды, где имена указаны как латиницей, так и кириллией. 
SELECT * 
  FROM salers
  WHERE sname REGEXP '[A-ZА-Я]';

# Выбираем имена продавцов, которые начинаются на S
SELECT * 
  FROM salers
  WHERE sname REGEXP '^s';

# Выбираем имена, кот. Заканчиваются на n
SELECT * 
  FROM salers
  WHERE sname REGEXP 'n$';

# Выводим имена, кот. Не начинаются с p или n
SELECT * 
  FROM salers
  WHERE sname REGEXP '^[^pn]';

# В имени не должна присутствовать буква S
SELECT * 
  FROM salers
  WHERE sname REGEXP '^[^s]*$';

# Из таблицы orders выберите все суммы до 1000.  
SELECT *
  FROM orders
  WHERE amt REGEXP '^.{1,6}$'; 

SELECT * 
  FROM orders
  WHERE amt REGEXP '^[0-9]{1,3}\.[0-9]{2}$'; 
 
# Из таблицы salers выберите все города, состоящие из двух слов.
SELECT *
  FROM salers
  WHERE city REGEXP ' '; 

# Из таблицы salers получите все ряды, где имена продавцов и названия городов не превышают 6 символов
SELECT *
  FROM salers
  WHERE CHAR_LENGTH(sname) >=6;

SELECT *
  FROM salers
  WHERE sname REGEXP '^.{1,6}$' AND city REGEXP '^.{1,6}$';

SELECT *
  FROM salers
  WHERE sname REGEXP '^([a-z]{1,6}|[а-яА-я]{1,12})$' and city REGEXP '^([a-z]{1,6}|[а-яА-я]{1,12})$';
```

```php
#Создание БД
CREATE DATABASE IF NOT EXISTS `sql2` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;

#Удаление БД
DROP DATABASE IF EXISTS `sql2`;

#Создание таблиц
CREATE TABLE IF NOT EXISTS `table2`(
id INT unsigned NOT NULL AUTO_INCREMENT COMMENT 'Код товара',
name VARCHAR(50) DEFAULT '' COMMENT 'название товара',
price FLOAT DEFAULT 0 COMMENT 'цена товара',
PRIMARY KEY(id)
)ENGINE=INNODB COMMENT 'таблица товаров с первичным ключом';

#Создание копии таблицы
CREATE TABLE customers2 SELECT * FROM customers;

#Создание таблице по структуре
CREATE TABLE IF NOT EXISTS `test4`
LIKE webformyself.salers;

#Просмотр структуры таблицы
DESCRIBE `tbl_name`;
DESC `tbl_name`;

#Показывает каким запросом создавалась таблица
SHOW CREATE TABLE table5;
```
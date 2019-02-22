```sql
-- Переименование таблицы
ALTER TABLE table1 
  RENAME table2; 

-- Изменяет тип данных колонки
ALTER TABLE table2 
  MODIFY user VARCHAR(40) NOT NULL;  

-- Изменение название колонки и ее тип
ALTER TABLE table1 
  CHANGE user_new user_old VARCHAR(20);

-- Добавление новой колонки
ALTER TABLE user2 
  ADD title VARCHAR(20);

-- Добавление колонки после определенной колонки
ALTER TABLE user2 
  ADD COLUMN id INT AFTER user1;

-- Удаление колонки
ALTER TABLE user2 
  DROP COLUMN title; 

ALTER TABLE `ships`
  DROP `class_ship`;

-- Добавление поля
ALTER TABLE user2 
  ADD id INT UNSIGNED NOT NULL AUTO_INCREMENT, 
  ADD PRIMARY KEY (id);

--Удаление индекса
`ALTER TABLE ``ships`` 
  DROP INDEX ``class_ship``;`
```

#### Создание индекса, Ключей
```sql
-- Создание индекса на колонку 
ALTER TABLE db.table ADD INDEX (column);

ALTER TABLE `ships` ADD INDEX(`class_ship`);

--Удаление индекса 
`ALTER TABLE ``ships`` DROP INDEX ``class_ship``;`

--Добавление Foreign Key
ALTER TABLE books
  ADD FOREIGN KEY (author_id)
  REFERENCES authors(id);
```

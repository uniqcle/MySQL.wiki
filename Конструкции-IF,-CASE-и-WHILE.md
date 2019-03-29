#### Конструкция IF
```mysql
IF condition1 THEN
   {...statements to execute when condition1 is TRUE...}

[ ELSEIF condition2 THEN
   {...statements to execute when condition2 is TRUE...} ]

[ ELSE
   {...statements to execute when both condition1 and condition2 are FALSE...} ]

END IF;
```
Пример
```mysql
DROP procedure IF EXISTS p2; 
DELIMITER //
CREATE PROCEDURE `p2`(
	IN var1 INT(2)
)
BEGIN 
DECLARE var2 INT; 

    IF var1 = 0 THEN 
		SET var2 = 0;
        SELECT 'Переменная var2 = '+var2; 
	ELSEIF var1 = 1 THEN 
		SET var2 = 1;
        SELECT 'Переменная var2' +var2;
	ELSEIF var1 = 2 THEN
		SET var2 = 2;
		SELECT 'Переменная равна var2'+var2; 
	END IF; 
    
END//
DELIMITER ;

CALL p2(2);
```
Пример 2
```mysql
DROP PROCEDURE IF EXISTS GetCustomerLevel; 
DELIMITER //
CREATE PROCEDURE GetCustomerLevel(
IN customerIncome INT(10)
)
BEGIN 
    IF customerIncome < 30000 THEN
		SELECT 'very low income'; 
	ELSEIF (customerIncome > 30000 AND customerIncome < 100000) THEN
		SELECT 'middle income'; 
	ELSEIF customerIncome > 100000 THEN 
		SELECT 'high income'; 
	END IF; 
END//
DELIMITER ; 

CALL GetCustomerLevel(50000);
```

#### Конструкции CASE

CASE - это еще один метод проверки условий и выбора подходящего решения. Это отличный способ замены множества конструкций IF. Конструкцию можно описать двумя способами, предоставляя гибкость в управлении множеством условных выражений. 
```mysql
CASE expression

   WHEN value_1 THEN 
     {...statements to execute when expression equals value_1...}
  [ WHEN value_2 THEN
     {...statements to execute when expression equals value_2...} ]
  [ WHEN value_n THEN result_n
     {...statements to execute when expression equals value_n...} ]

  [ ELSE 
     {...statements to execute when no values matched...} ]

END CASE;

Или

CASE

   WHEN condition_1 THEN 
     {...statements to execute when condition_1 is TRUE...}
 [ WHEN condition_2 THEN
     {...statements to execute when condition_2 is TRUE...} ]
 [ WHEN condition_n THEN
     {...statements to execute when condition_n is TRUE...} ]

 [  ELSE
     {...statements to execute when all conditions were FALSE...} ]

END CASE;
```

Пример1
```mysql
DROP PROCEDURE IF EXISTS test2; 
DELIMITER //
CREATE PROCEDURE test2(
	IN userIncome INT
)
BEGIN
	CASE 
		WHEN userIncome < 1000 THEN
			SELECT 'your income is very low';
		WHEN userIncome < 1000 AND userIncome > 2000 THEN 
			SELECT 'your income is middle';
		WHEN userIncome > 2000 THEN 
			SELECT 'you are rich';
	END CASE; 

END//
DELIMITER ; 
CALL test2(200);
```
Пример2
```mysql
DROP PROCEDURE IF EXISTS test2; 
DELIMITER //
CREATE PROCEDURE test2(
	IN userIncome INT
)
BEGIN 
CASE userIncome
	WHEN 1000 THEN 
		SELECT 'Доход '+userIncome; 
	WHEN 2000 THEN 
		SELECT 'Доход '+userIncome; 
	WHEN 3000 THEN 
		SELECT 'Доход '+userIncome; 
	ELSE 
		SELECT 'Доход хороший'; 
END CASE; 

END//
DELIMITER ; 
CALL test2(2000);
```

#### Конструкция While
```mysql
[ label_name: ] WHILE condition DO
   {...statements...}
END WHILE [ label_name ];
```
Пример1
```mysql
DROP FUNCTION IF EXISTS test2; 
DELIMITER //
CREATE FUNCTION test2 ( var1 INT )
RETURNS INT

BEGIN 
	DECLARE var2 INT; 
    SET var2 = 0; 
label1: WHILE var1 <= 10 DO
	SET var2 = var2 + var1; 
END WHILE label1; 

RETURN var2; 
END;//
DELIMITER ;


REPEAT
[ label_name: ] REPEAT
   {...statements...}
UNTIL condition
END REPEAT [ label_name ];
```
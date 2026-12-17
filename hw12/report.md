## Работаем на виртуальной машине Ubuntu 26.04 c postgresql 18


### Cоздаем тестовую среду и инициализируем

Создаем БД, схему и 3 таблицы.  
```sh
hw12=# DROP SCHEMA IF EXISTS pract_functions CASCADE;
CREATE SCHEMA pract_functions;
SET search_path = pract_functions, public;
NOTICE:  schema "pract_functions" does not exist, skipping
DROP SCHEMA
CREATE SCHEMA
SET
hw12=# CREATE TABLE goods
(
    goods_id    integer PRIMARY KEY,
    good_name   varchar(63) NOT NULL,
    good_price  numeric(12, 2) NOT NULL CHECK (good_price > 0.0)
);
INSERT INTO goods (goods_id, good_name, good_price)
VALUES  (1, 'Спички хозайственные', .50),
                (2, 'Автомобиль Ferrari FXX K', 185000000.01);
CREATE TABLE
INSERT 0 2
hw12=# CREATE TABLE sales
(
    sales_id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    good_id     integer REFERENCES goods (goods_id),
    sales_time  timestamp with time zone DEFAULT now(),
    sales_qty   integer CHECK (sales_qty > 0)
);
INSERT INTO sales (good_id, sales_qty) VALUES (1, 10), (1, 1), (1, 120), (2, 1);
CREATE TABLE
INSERT 0 4
hw12=# CREATE TABLE good_sum_mart
(
        good_name   varchar(63) NOT NULL,
        sum_sale        numeric(16, 2)NOT NULL
);
CREATE TABLE
hw12=# \dt
                   List of tables
     Schema      |     Name      | Type  |  Owner
-----------------+---------------+-------+----------
 pract_functions | good_sum_mart | table | postgres
 pract_functions | goods         | table | postgres
 pract_functions | sales         | table | postgres
(3 rows)

```

Выполним запрос для отчета и наполним таблицу good_sum_mart данными (инициализация).
```sh
hw12=# SELECT G.good_name, sum(G.good_price * S.sales_qty)
FROM goods G
INNER JOIN sales S ON S.good_id = G.goods_id
GROUP BY G.good_name;
        good_name         |     sum
--------------------------+--------------
 Автомобиль Ferrari FXX K | 185000000.01
 Спички хозайственные     |        65.50
(2 rows)

hw12=# INSERT INTO good_sum_mart
SELECT G.good_name, sum(G.good_price * S.sales_qty)
FROM goods G
INNER JOIN sales S ON S.good_id = G.goods_id
GROUP BY G.good_name;
INSERT 0 2
hw12=# select * from good_sum_mart;
        good_name         |   sum_sale
--------------------------+--------------
 Автомобиль Ferrari FXX K | 185000000.01
 Спички хозайственные     |        65.50
(2 rows)

hw12=#
```

### Cоздаем триггеры и тестируем

Примем некоторые соглашения для правильного функционирования триггеров.  
1) В таблице sales могут меняться только поля sales_time и sales_qty.  
2) Если указан неверный товар, то нужно удалить данную строку и добавить новую с верным товаром.  
   Но такое можно делать только до изменения цены, иначе вычтенная сумма будет неверной.  

Создаем обобщенную триггерную функцию.
```sh
hw12=# CREATE OR REPLACE FUNCTION pract_functions.changed_sales() RETURNS TRIGGER
AS $$
DECLARE
    l_good_id    integer;
    l_good_name  varchar(63);
    l_good_price numeric(12, 2);
    l_sum_sale   numeric(12, 2);
BEGIN
    IF TG_OP = 'DELETE' THEN
        l_good_id = OLD.good_id;
    ELSE
        l_good_id = NEW.good_id;
    END IF;

    select good_name, good_price from pract_functions.goods
    where goods_id = l_good_id into l_good_name, l_good_price;

    IF TG_OP = 'INSERT' THEN
        l_sum_sale = l_good_price * NEW.sales_qty; -- Вычисляем сумму продажи
    ELSIF TG_OP = 'UPDATE' AND OLD.good_id <> NEW.good_id THEN -- Запрет обновления good_id
        RAISE EXCEPTION 'Обновить ссылку на товар нельзя, используйте DELETE';
    ELSIF TG_OP = 'UPDATE' AND OLD.sales_qty <> NEW.sales_qty THEN
        l_sum_sale = l_good_price * (NEW.sales_qty - OLD.sales_qty); -- Вычисляем разницу сумм продаж
    ELSIF TG_OP = 'DELETE' THEN
        l_sum_sale = - l_good_price * OLD.sales_qty; -- Сумма продаж которую нужно вычесть
    ELSE
        RETURN NEW; -- Если произошло обновление но не количества
    END IF;

    update pract_functions.good_sum_mart set sum_sale = sum_sale + l_sum_sale
    where good_name = l_good_name;

    IF NOT FOUND AND TG_OP = 'INSERT' THEN -- Вставляем запись только при отсутствии товара в таблице для INSERT
        insert into pract_functions.good_sum_mart (good_name, sum_sale)
        values (l_good_name, l_good_price * NEW.sales_qty);
    END IF;

    IF TG_OP = 'DELETE' THEN
        RETURN OLD;
    ELSE
        RETURN NEW;
    END IF;
END;
$$
LANGUAGE plpgsql;
CREATE FUNCTION
hw12=#
```

Создаем триггеры.
```sh
hw12=# CREATE OR REPLACE TRIGGER changed_sales_before_insert
BEFORE INSERT ON pract_functions.sales
FOR EACH ROW
EXECUTE FUNCTION pract_functions.changed_sales();
CREATE TRIGGER

hw12=# CREATE OR REPLACE TRIGGER changed_sales_before_update
BEFORE UPDATE ON pract_functions.sales
FOR EACH ROW
EXECUTE FUNCTION pract_functions.changed_sales();
CREATE TRIGGER

hw12=# CREATE OR REPLACE TRIGGER changed_sales_before_delete
BEFORE DELETE ON pract_functions.sales
FOR EACH ROW
EXECUTE FUNCTION pract_functions.changed_sales();
CREATE TRIGGER
hw12=#
```

Вставим новую строчку продаж 'Спичек' в количестве 100.
```sh
hw12=# INSERT INTO sales (good_id, sales_qty) VALUES (1, 100);
INSERT 0 1
hw12=# select * from good_sum_mart;
        good_name         |   sum_sale
--------------------------+--------------
 Автомобиль Ferrari FXX K | 185000000.01
 Спички хозайственные     |       115.50
(2 rows)
```

Обновим запись
```sh
hw12=# UPDATE sales set good_id = 1 where sales_id = 6;
UPDATE 1
hw12=# UPDATE sales set sales_time = now() where sales_id = 6;
UPDATE 1
hw12=# UPDATE sales set good_id = 2 where sales_id = 6;
ERROR:  Обновить ссылку на товар нельзя, используйте DELETE
CONTEXT:  PL/pgSQL function changed_sales() line 20 at RAISE
hw12=# UPDATE sales set sales_qty = 50 where sales_id = 6;
UPDATE 1
hw12=# select * from good_sum_mart;
        good_name         |   sum_sale
--------------------------+--------------
 Автомобиль Ferrari FXX K | 185000000.01
 Спички хозайственные     |        90.50
(2 rows)
```

Удалим запись
```sh
hw12=# delete from sales where sales_id = 6;
DELETE 1
hw12=# select * from good_sum_mart;
        good_name         |   sum_sale
--------------------------+--------------
 Автомобиль Ferrari FXX K | 185000000.01
 Спички хозайственные     |        65.50
(2 rows)
```
Все работает.  

Ответ на вопрос: Чем такая схема (витрина+триггер) предпочтительнее отчета, создаваемого "по требованию" ?  
Если изменится цена, то отчет будет брать новую цену и соответственно суммы реальных продаж не совпадут с суммами в отчете.  
Нужно добавлять в схему таблицу изменения цен на товары по времени, чтобы соотносить цены с датой продаж (или денормализовать БД и добавить в таблицу sales либо текущую цену, либо всю сумму).  
Триггер же фиксирует сумму продаж по факту события, цена уже не влияет.
Но есть одно исключение, как я выше написал, если цену изменили и удалили строчку из продаж, тогда пересчет будет неверным.
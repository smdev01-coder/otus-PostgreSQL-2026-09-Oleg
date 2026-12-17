## Работаем на виртуальной машине Ubuntu 26.04 c postgresql 18


### Cоздаем тестовую среду и инициализируем

Будем работать с таблицей bookings.tickets из демонстрационной базы Postgres Pro c данными за год.  
Проверяем enable_partition_pruning и размеры таблиц.
```sh
demo=# SHOW enable_partition_pruning;
 enable_partition_pruning
--------------------------
 on
(1 row)

demo=# \dt+
                                                         List of tables
  Schema  |      Name       | Type  |  Owner   | Persistence | Access method |  Size   |              Description
----------+-----------------+-------+----------+-------------+---------------+---------+----------------------------------------
 bookings | airplanes_data  | table | postgres | permanent   | heap          | 16 kB   | Airplanes (internal multilingual data)
 bookings | airports_data   | table | postgres | permanent   | heap          | 1280 kB | Airports (internal multilingual data)
 bookings | boarding_passes | table | postgres | permanent   | heap          | 832 MB  | Boarding passes
 bookings | bookings        | table | postgres | permanent   | heap          | 244 MB  | Bookings
 bookings | flights         | table | postgres | permanent   | heap          | 5928 kB | Flights
 bookings | routes          | table | postgres | permanent   | heap          | 552 kB  | Routes
 bookings | seats           | table | postgres | permanent   | heap          | 120 kB  | Seats
 bookings | segments        | table | postgres | permanent   | heap          | 926 MB  | Flight segment (leg)
 bookings | tickets         | table | postgres | permanent   | heap          | 874 MB  | Tickets
(9 rows)

demo=# select count(1) from bookings;
  count
---------
 4905238
(1 row)
demo=# select min(book_date), max(book_date) from bookings.bookings;
              min              |              max
-------------------------------+-------------------------------
 2025-09-01 00:00:06.265219+00 | 2026-08-31 23:59:58.283465+00
(1 row)
```

Будем секционировать таблицу бронирований bookings по диапазону дат бронирования по месяцам (book_date).  
От 2025-09 до 2026-08 включительно.  
  
При бронировании всегда будут добавляться 'новые' даты.  
Старые записи становятся неактуальными со временем.  
Таблица будет разрастаться, выборка актуальных данных по диапазону будет замедляться, но после секционирования выборка будет идти только по партициям входящим в диапазон дат.  
Плюс секцию со старыми записями можно безопасно отключить и сделать бэкап.  

Создадим копию таблицы bookings.bookings и включим book_date в PK.  
```sh
demo=# create schema if not exists bookings_copy;
CREATE SCHEMA
demo=# create table if not exists bookings_copy.bookings
(
    book_ref character(6) not null,
    book_date timestamp with time zone not null,
    total_amount numeric(10,2) not null,
    constraint bookings_pkey primary key (book_ref, book_date)
) partition by range (book_date);
CREATE TABLE
```

Создадим 12 основных секций для существующих данных и одну (default) секцию для данных, которые не попадут в основные секции.
```sh
demo=# DO $$
DECLARE
  start_part_date date := date '2025-09-01';
  end_part_date date;
  query text;
BEGIN
  FOR i IN 1..12 LOOP
    end_part_date := start_part_date + interval '1 month';

    query := format(
      'CREATE TABLE bookings_copy.bookings_%s PARTITION OF bookings_copy.bookings FOR VALUES FROM (%L) TO (%L)',
      to_char(start_part_date, 'yyyy_mm'),
      start_part_date::date,
      end_part_date::date
    );
    EXECUTE query;

    start_part_date := end_part_date;
  END LOOP;

  query := 'CREATE TABLE bookings_copy.bookings_other PARTITION OF bookings_copy.bookings DEFAULT';
  EXECUTE query;
END $$;
DO

demo=# \dt bookings_copy.*
                         List of tables
    Schema     |       Name       |       Type        |  Owner
---------------+------------------+-------------------+----------
 bookings_copy | bookings         | partitioned table | postgres
 bookings_copy | bookings_2025_09 | table             | postgres
 bookings_copy | bookings_2025_10 | table             | postgres
 bookings_copy | bookings_2025_11 | table             | postgres
 bookings_copy | bookings_2025_12 | table             | postgres
 bookings_copy | bookings_2026_01 | table             | postgres
 bookings_copy | bookings_2026_02 | table             | postgres
 bookings_copy | bookings_2026_03 | table             | postgres
 bookings_copy | bookings_2026_04 | table             | postgres
 bookings_copy | bookings_2026_05 | table             | postgres
 bookings_copy | bookings_2026_06 | table             | postgres
 bookings_copy | bookings_2026_07 | table             | postgres
 bookings_copy | bookings_2026_08 | table             | postgres
 bookings_copy | bookings_other   | table             | postgres
(14 rows)
```

Заполним данными нашу таблицу.  
Делать это будем по частям, чтобы избежать долгоживущих транзакций.  

```sh 
demo=# DO $$
DECLARE
  start_part_date date := date '2025-09-01';
  end_part_date date;
  query text;
  cnt integer := 0;
  gcnt integer := 0;
  txid bigint;
BEGIN
  FOR i IN 1..12 LOOP
    end_part_date := start_part_date + interval '1 month';

    query := format(
      'insert into bookings_copy.bookings select * from bookings.bookings where book_date >= (%L) and book_date < (%L)',
      start_part_date::date,
      end_part_date::date
    );
    txid := pg_current_xact_id();
    EXECUTE query;
    GET DIAGNOSTICS cnt = ROW_COUNT;
    RAISE NOTICE 'Transaction ID: %. Inserted: % ', txid, cnt;
    gcnt = gcnt + cnt;
    COMMIT;

    start_part_date := end_part_date;
  END LOOP;
  RAISE NOTICE 'Total inserted: % ', gcnt;
END $$;
NOTICE:  Transaction ID: 950. Inserted: 448064
NOTICE:  Transaction ID: 951. Inserted: 434159
NOTICE:  Transaction ID: 952. Inserted: 410670
NOTICE:  Transaction ID: 953. Inserted: 410796
NOTICE:  Transaction ID: 954. Inserted: 412036
NOTICE:  Transaction ID: 955. Inserted: 370985
NOTICE:  Transaction ID: 956. Inserted: 408667
NOTICE:  Transaction ID: 957. Inserted: 383124
NOTICE:  Transaction ID: 958. Inserted: 399596
NOTICE:  Transaction ID: 959. Inserted: 403237
NOTICE:  Transaction ID: 960. Inserted: 411392
NOTICE:  Transaction ID: 961. Inserted: 412512
NOTICE:  Total inserted: 4905238
DO
demo=# VACUUM ANALYZE bookings_copy.bookings;
VACUUM
```

Убеждаемся что все данные правильно распределены по секциям.  
```sh
demo=# DO $$
DECLARE
  start_part_date date := date '2025-09-01';
  end_part_date date;
  part text;
  query text;
  cnt integer;
  min_date date;
  max_date date;
BEGIN
  FOR i IN 1..12 LOOP
    part = to_char(start_part_date, 'yyyy_mm');
    query := format(
      'select count(1), min(book_date), max(book_date) from bookings_copy.bookings_%s',
      part
    );
    EXECUTE query into cnt, min_date, max_date;
    RAISE NOTICE 'Partiton: %. Count: %. Min date: %. Max date %', part, cnt, min_date, max_date;
    start_part_date := start_part_date + interval '1 month';
  END LOOP;

  select count(1), min(book_date), max(book_date) from bookings_copy.bookings_other into cnt, min_date, max_date;
  RAISE NOTICE 'Partiton: other. Count: %. Min date: %. Max date %', cnt, min_date, max_date;
END $$;
NOTICE:  Partiton: 2025_09. Count: 448064. Min date: 2025-09-01. Max date 2025-09-30
NOTICE:  Partiton: 2025_10. Count: 434159. Min date: 2025-10-01. Max date 2025-10-31
NOTICE:  Partiton: 2025_11. Count: 410670. Min date: 2025-11-01. Max date 2025-11-30
NOTICE:  Partiton: 2025_12. Count: 410796. Min date: 2025-12-01. Max date 2025-12-31
NOTICE:  Partiton: 2026_01. Count: 412036. Min date: 2026-01-01. Max date 2026-01-31
NOTICE:  Partiton: 2026_02. Count: 370985. Min date: 2026-02-01. Max date 2026-02-28
NOTICE:  Partiton: 2026_03. Count: 408667. Min date: 2026-03-01. Max date 2026-03-31
NOTICE:  Partiton: 2026_04. Count: 383124. Min date: 2026-04-01. Max date 2026-04-30
NOTICE:  Partiton: 2026_05. Count: 399596. Min date: 2026-05-01. Max date 2026-05-31
NOTICE:  Partiton: 2026_06. Count: 403237. Min date: 2026-06-01. Max date 2026-06-30
NOTICE:  Partiton: 2026_07. Count: 411392. Min date: 2026-07-01. Max date 2026-07-31
NOTICE:  Partiton: 2026_08. Count: 412512. Min date: 2026-08-01. Max date 2026-08-31
NOTICE:  Partiton: other. Count: 0. Min date: <NULL>. Max date <NULL>
DO
demo=#
```

### Выборка данных и тесты запросов

Построим планы выполнения запросов для исходной таблицы bookings.bookings.  
```sh
demo=# EXPLAIN ANALYZE
SELECT * FROM bookings.bookings WHERE book_date BETWEEN '2026-07-01' AND '2026-07-30';
                                                                        QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------------------------------------
 Gather  (cost=1000.00..100501.38 rows=375621 width=21) (actual time=86.229..166.028 rows=386061.00 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   Buffers: shared hit=658 read=30622
   ->  Parallel Seq Scan on bookings  (cost=0.00..61939.28 rows=156509 width=21) (actual time=56.858..130.003 rows=128687.00 loops=3)
         Filter: ((book_date >= '2026-07-01 00:00:00+00'::timestamp with time zone) AND (book_date <= '2026-07-30 00:00:00+00'::timestamp with time zone))
         Rows Removed by Filter: 1506392
         Buffers: shared hit=658 read=30622
 Planning Time: 0.088 ms
 JIT:
   Functions: 6
   Options: Inlining false, Optimization false, Expressions true, Deforming true
   Timing: Generation 0.607 ms (Deform 0.144 ms), Inlining 0.000 ms, Optimization 0.953 ms, Emission 8.190 ms, Total 9.750 ms
 Execution Time: 182.431 ms
(14 rows)

demo=# EXPLAIN ANALYZE
SELECT * FROM bookings.bookings WHERE book_date BETWEEN '2025-12-02' AND '2026-01-10';
                                                                     QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------------------------------
 Seq Scan on bookings  (cost=0.00..104862.27 rows=523632 width=21) (actual time=12.358..355.462 rows=521420.00 loops=1)
   Filter: ((book_date >= '2025-12-02 00:00:00+00'::timestamp with time zone) AND (book_date <= '2026-01-10 00:00:00+00'::timestamp with time zone))
   Rows Removed by Filter: 4383818
   Buffers: shared hit=564 read=30716
 Planning:
   Buffers: shared hit=23 read=2
 Planning Time: 0.279 ms
 JIT:
   Functions: 2
   Options: Inlining false, Optimization false, Expressions true, Deforming true
   Timing: Generation 0.573 ms (Deform 0.148 ms), Inlining 0.000 ms, Optimization 1.171 ms, Emission 10.547 ms, Total 12.290 ms
 Execution Time: 430.030 ms
(12 rows)

demo=# \timing on
Timing is on.
demo=# SELECT count(1) FROM bookings.bookings WHERE book_date BETWEEN '2025-12-02' AND '2026-01-10';
 count
--------
 521420
(1 row)

Time: 172.050 ms
demo=#
```
Время выполнения  182.431 ms, 430.030 ms  
И время запроса количества 172.050 ms  


Построим планы выполнения тех же запросов для секционированной таблицы bookings_copy.bookings.  
```sh
demo=# EXPLAIN ANALYZE
SELECT * FROM bookings_copy.bookings WHERE book_date BETWEEN '2026-07-01' AND '2026-07-30';
                                                                     QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------------------------------
 Seq Scan on bookings_2026_07 bookings  (cost=0.00..8791.88 rows=385687 width=21) (actual time=0.011..24.249 rows=386061.00 loops=1)
   Filter: ((book_date >= '2026-07-01 00:00:00+00'::timestamp with time zone) AND (book_date <= '2026-07-30 00:00:00+00'::timestamp with time zone))
   Rows Removed by Filter: 25331
   Buffers: shared hit=2621
 Planning:
   Buffers: shared hit=71 read=7
 Planning Time: 0.355 ms
 Execution Time: 34.839 ms
(8 rows)

demo=# EXPLAIN ANALYZE
SELECT * FROM bookings_copy.bookings WHERE book_date BETWEEN '2025-12-02' AND '2026-01-10';
                                                                        QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------------------------------------
 Append  (cost=0.00..20188.98 rows=520900 width=21) (actual time=0.620..99.728 rows=521420.00 loops=1)
   Buffers: shared hit=484 read=4758
   ->  Seq Scan on bookings_2025_12 bookings_1  (cost=0.00..8778.94 rows=398167 width=21) (actual time=0.619..36.672 rows=397820.00 loops=1)
         Filter: ((book_date >= '2025-12-02 00:00:00+00'::timestamp with time zone) AND (book_date <= '2026-01-10 00:00:00+00'::timestamp with time zone))
         Rows Removed by Filter: 12976
         Buffers: shared hit=484 read=2133
   ->  Seq Scan on bookings_2026_01 bookings_2  (cost=0.00..8805.54 rows=122733 width=21) (actual time=0.294..34.741 rows=123600.00 loops=1)
         Filter: ((book_date >= '2025-12-02 00:00:00+00'::timestamp with time zone) AND (book_date <= '2026-01-10 00:00:00+00'::timestamp with time zone))
         Rows Removed by Filter: 288436
         Buffers: shared read=2625
 Planning:
   Buffers: shared hit=26
 Planning Time: 0.178 ms
 Execution Time: 114.771 ms
(14 rows)

demo=# \timing on
Timing is on.
demo=# SELECT count(1) FROM bookings_copy.bookings WHERE book_date BETWEEN '2025-12-02' AND '2026-01-10';
 count
--------
 521420
(1 row)

Time: 38.229 ms
```

Время выполнения  34.839 ms, 114.771 ms  
И время запроса количества 38.229 ms  
Это реально меньше чем в исходной таблице, также видим что идет последовательное сканирование только нужных секций.

Добавим индекс и повторим запрос.  
```sh
demo=# create index if not exists ix_book_date on bookings_copy.bookings(book_date);
CREATE INDEX
demo=# EXPLAIN ANALYZE
SELECT * FROM bookings_copy.bookings WHERE book_date BETWEEN '2025-12-02' AND '2026-01-10';
                                                                                     QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Append  (cost=0.00..16675.20 rows=520983 width=21) (actual time=0.358..89.756 rows=521420.00 loops=1)
   Buffers: shared hit=116309 read=3793
   ->  Seq Scan on bookings_2025_12 bookings_1  (cost=0.00..8778.94 rows=398208 width=21) (actual time=0.358..37.952 rows=397820.00 loops=1)
         Filter: ((book_date >= '2025-12-02 00:00:00+00'::timestamp with time zone) AND (book_date <= '2026-01-10 00:00:00+00'::timestamp with time zone))
         Rows Removed by Filter: 12976
         Buffers: shared read=2617
   ->  Index Scan using bookings_2026_01_book_date_idx on bookings_2026_01 bookings_2  (cost=0.42..5291.34 rows=122775 width=21) (actual time=0.043..22.770 rows=123600.00 loops=1)
         Index Cond: ((book_date >= '2025-12-02 00:00:00+00'::timestamp with time zone) AND (book_date <= '2026-01-10 00:00:00+00'::timestamp with time zone))
         Index Searches: 1
         Buffers: shared hit=116309 read=1176
 Planning:
   Buffers: shared hit=69 read=8
 Planning Time: 0.563 ms
 Execution Time: 105.457 ms
(14 rows)
```
Время выборки уменьшилось с 114.771 ms до 105.457 ms, также идет сканирование по индексу в партиции bookings_2026_01.

Выборку мы проверили.  
Проверим операции вставки, изменения и удаления.  
```sh
demo=# select count(1) from bookings_copy.bookings where book_ref in ('XXXXXX', 'YYYYYY', 'ZZZZZZ');
 count
-------
     0
(1 row)

demo=# insert into bookings_copy.bookings(book_ref, book_date, total_amount) values
('XXXXXX', '2026-03-16 20:20:20.000000', 10000.00),
('YYYYYY', '2026-05-10 20:20:20.000000', 10000.00),
('ZZZZZZ', now(), 10000.00);
INSERT 0 3
demo=#
demo=# select * from bookings_copy.bookings_2026_03 where book_ref = 'XXXXXX';
 book_ref |       book_date        | total_amount
----------+------------------------+--------------
 XXXXXX   | 2026-03-16 20:20:20+00 |     10000.00
(1 row)
demo=# select * from bookings_copy.bookings_2026_05 where book_ref = 'YYYYYY';
 book_ref |       book_date        | total_amount
----------+------------------------+--------------
 YYYYYY   | 2026-05-10 20:20:20+00 |     10000.00
(1 row)

demo=# select * from bookings_copy.bookings_other where book_ref = 'ZZZZZZ';
 book_ref |           book_date           | total_amount
----------+-------------------------------+--------------
 ZZZZZZ   | 2026-12-17 21:04:16.344472+00 |     10000.00
(1 row)
```
Вставили 3 записи и проверили что они попали в свои партиции.

Отредактируем запись так, чтобы она сменила партицию.  
```sh
demo=# update bookings_copy.bookings set book_date = now() where book_ref = 'YYYYYY';
UPDATE 1
demo=# select * from bookings_copy.bookings_2026_05 where book_ref = 'YYYYYY';
 book_ref | book_date | total_amount
----------+-----------+--------------
(0 rows)

demo=# select * from bookings_copy.bookings_other;
 book_ref |           book_date           | total_amount
----------+-------------------------------+--------------
 ZZZZZZ   | 2026-12-17 21:04:16.344472+00 |     10000.00
 YYYYYY   | 2026-12-17 21:09:21.642819+00 |     10000.00
(2 rows)
```
Видим что запись перешла в партицию bookings_copy.bookings_other.  

Удалим вставленные записи и убедимся в результате.  
```sh
demo=# select count(1) from bookings_copy.bookings where book_ref in ('XXXXXX', 'YYYYYY', 'ZZZZZZ');
 count
-------
     3
(1 row)

demo=# delete from bookings_copy.bookings where book_ref in ('XXXXXX', 'YYYYYY', 'ZZZZZZ');
DELETE 3
demo=# select count(1) from bookings_copy.bookings where book_ref in ('XXXXXX', 'YYYYYY', 'ZZZZZZ');
 count
-------
     0
(1 row)
```
Секционирование реально улучшает время выполнения запроса при условии, что в фильтрах использульзуется условие по полю секционирования.  

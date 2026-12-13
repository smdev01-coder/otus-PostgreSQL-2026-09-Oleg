## Работаем на виртуальной машине Ubuntu 26.04 c postgresql 18


### Cоздаем тестовую среду и инициализируем

Будем работать с таблицей bookings.tickets из демонстрационной базы Postgres Pro.  
Первоначально на ней нет наших специфических индексов.  

```sh
user@ubuntu01:~$ sudo -u postgres psql
[sudo: authenticate] Password:
psql (18.7 (Ubuntu 18.7-0ubuntu0.26.04.1))
Type "help" for help.

postgres=# \c demo
You are now connected to database "demo" as user "postgres".

demo=# analyze bookings.tickets;
ANALYZE
demo=# select count(1) from bookings.tickets;
  count
---------
 2973937
(1 row)

```


### Cоздаем и используем индексы

Посмотрим на план выполнения запроса 
```sh
demo=# explain analyze
select * from tickets where passenger_name='Claudio Gonzalez';
                                                        QUERY PLAN
--------------------------------------------------------------------------------------------------------------------------
 Gather  (cost=1000.00..43737.71 rows=20 width=52) (actual time=0.616..76.264 rows=7.00 loops=1)
   Workers Planned: 3
   Workers Launched: 3
   Buffers: shared hit=1020 read=29724
   ->  Parallel Seq Scan on tickets  (cost=0.00..42735.71 rows=6 width=52) (actual time=32.586..68.426 rows=1.75 loops=4)
         Filter: (passenger_name = 'Claudio Gonzalez'::text)
         Rows Removed by Filter: 743482
         Buffers: shared hit=1020 read=29724
 Planning:
   Buffers: shared hit=28 dirtied=2
 Planning Time: 0.123 ms
 Execution Time: 76.289 ms
(12 rows)

demo=#
select * from tickets where passenger_name='Claudio Gonzalez';
   ticket_no   | book_ref |   passenger_id   |  passenger_name  | outbound
---------------+----------+------------------+------------------+----------
 0005432000001 | 2EW1SQ   | CL 7793846138778 | Claudio Gonzalez | t
 0005433457417 | WVSZP6   | CL 4177069534051 | Claudio Gonzalez | t
 0005433457418 | WVSZP6   | CL 4177069534051 | Claudio Gonzalez | f
 0005434805369 | IRCP19   | CL 7139727511111 | Claudio Gonzalez | t
 0005434805374 | IRCP19   | CL 7139727511111 | Claudio Gonzalez | f
 0005433107894 | 6YCAV0   | CL 4110428429827 | Claudio Gonzalez | t
 0005433107899 | 6YCAV0   | CL 4110428429827 | Claudio Gonzalez | f
(7 rows)

```
Идет последовательное сканирование, время выполнения 76.289 ms

Создадим btree индекс на поле passenger_name
```sh
demo=# create index if not exists ix_passenger_name on bookings.tickets(passenger_name);
CREATE INDEX
demo=# \d bookings.tickets
                    Table "bookings.tickets"
     Column     |     Type     | Collation | Nullable | Default
----------------+--------------+-----------+----------+---------
 ticket_no      | text         |           | not null |
 book_ref       | character(6) |           | not null |
 passenger_id   | text         |           | not null |
 passenger_name | text         |           | not null |
 outbound       | boolean      |           | not null |
Indexes:
    "tickets_pkey" PRIMARY KEY, btree (ticket_no)
    "ix_passenger_name" btree (passenger_name)
    "tickets_book_ref_passenger_id_outbound_key" UNIQUE CONSTRAINT, btree (book_ref, passenger_id, outbound)
Foreign-key constraints:
    "tickets_book_ref_fkey" FOREIGN KEY (book_ref) REFERENCES bookings(book_ref)
Referenced by:
    TABLE "segments" CONSTRAINT "segments_ticket_no_fkey" FOREIGN KEY (ticket_no) REFERENCES tickets(ticket_no)
```


Посмотрим на план выполнения запроса
```sh
demo=# explain analyze
select * from tickets where passenger_name='Claudio Gonzalez';
                                                           QUERY PLAN
---------------------------------------------------------------------------------------------------------------------------------
 Index Scan using ix_passenger_name on tickets  (cost=0.43..23.88 rows=20 width=52) (actual time=0.059..0.086 rows=7.00 loops=1)
   Index Cond: (passenger_name = 'Claudio Gonzalez'::text)
   Index Searches: 1
   Buffers: shared hit=2 read=5
 Planning:
   Buffers: shared hit=10 read=1
 Planning Time: 0.418 ms
 Execution Time: 0.100 ms
(8 rows)
```
Видим что сканирование идет по индексу. Время выполнения 0.100 ms, это гораздо быстрее чем 76.289 ms.

Сделаем индекс (Generalized Inverted Index) для полнотекстового поиска по полю passenger_name
```sh
demo=# create index ix_fulltext_passenger_name on bookings.tickets using gin (to_tsvector('english', passenger_name));
CREATE INDEX
demo=# \d ix_fulltext_passenger_name
                  Index "bookings.ix_fulltext_passenger_name"
   Column    | Type | Key? |                    Definition
-------------+------+------+---------------------------------------------------
 to_tsvector | text | yes  | to_tsvector('english'::regconfig, passenger_name)
gin, for table "bookings.tickets"
```

Сделаем выборку и посмотрим на план запроса
```sh
demo=# select * from tickets where to_tsvector('english', passenger_name) @@ to_tsquery('english', 'Gill') limit 10;
   ticket_no   | book_ref |   passenger_id   | passenger_name  | outbound
---------------+----------+------------------+-----------------+----------
 0005432000079 | 9KTPZS   | GB 9918485214605 | Stacey Gill     | t
 0005432000294 | GC5FSB   | CA 3263109102583 | Bernard Gill    | t
 0005432000298 | GC5FSB   | CA 3263109102583 | Bernard Gill    | f
 0005432001451 | S7ZWEO   | CA 4705698147944 | Gilles Adams    | t
 0005432001457 | S7ZWEO   | CA 4705698147944 | Gilles Adams    | f
 0005432001035 | UK86F6   | CA 6944566485192 | Gilles Watson   | t
 0005432001038 | UK86F6   | CA 6944566485192 | Gilles Watson   | f
 0005432005237 | GIUBHD   | CA 3963522127420 | Gilles Dennis   | t
 0005432005239 | GIUBHD   | CA 3963522127420 | Gilles Dennis   | f
 0005432006108 | CW3YM5   | CA 5549546185127 | Gilles Campbell | t
(10 rows)

demo=# explain analyze
select * from tickets where to_tsvector('english', passenger_name) @@ to_tsquery('english', 'Gill') limit 10;
                                                                     QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------------------------
 Limit  (cost=89.66..100.64 rows=10 width=52) (actual time=0.416..0.425 rows=10.00 loops=1)
   Buffers: shared hit=12
   ->  Bitmap Heap Scan on tickets  (cost=89.66..16418.17 rows=14870 width=52) (actual time=0.415..0.423 rows=10.00 loops=1)
         Recheck Cond: (to_tsvector('english'::regconfig, passenger_name) @@ '''gill'''::tsquery)
         Heap Blocks: exact=6
         Buffers: shared hit=12
         ->  Bitmap Index Scan on ix_fulltext_passenger_name  (cost=0.00..85.95 rows=14870 width=0) (actual time=0.256..0.256 rows=1928.00 loops=1)
               Index Cond: (to_tsvector('english'::regconfig, passenger_name) @@ '''gill'''::tsquery)
               Index Searches: 1
               Buffers: shared hit=5
 Planning:
   Buffers: shared hit=1
 Planning Time: 0.124 ms
 Execution Time: 0.442 ms
(14 rows)

```
Видим использование нашего индекса (Bitmap Index Scan on ix_fulltext_passenger_name)

Создадим индекс на часть таблицы (для прямых рейсов)
```sh
demo=# create index ix_passenger_name_outbound on bookings.tickets (passenger_name) where outbound = true;
CREATE INDEX
demo=# \d ix_passenger_name_outbound
  Index "bookings.ix_passenger_name_outbound"
     Column     | Type | Key? |   Definition
----------------+------+------+----------------
 passenger_name | text | yes  | passenger_name
btree, for table "bookings.tickets", predicate (outbound = true)

```

Делаем выборку и смотрим план запроса

```sh
demo=# select * from tickets where outbound = true and passenger_name = 'Claudio Gonzalez';
   ticket_no   | book_ref |   passenger_id   |  passenger_name  | outbound
---------------+----------+------------------+------------------+----------
 0005432000001 | 2EW1SQ   | CL 7793846138778 | Claudio Gonzalez | t
 0005433107894 | 6YCAV0   | CL 4110428429827 | Claudio Gonzalez | t
 0005433457417 | WVSZP6   | CL 4177069534051 | Claudio Gonzalez | t
 0005434805369 | IRCP19   | CL 7139727511111 | Claudio Gonzalez | t
(4 rows)

demo=# explain analyze
select * from tickets where outbound = true and passenger_name = 'Claudio Gonzalez';
                                                                QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------------------
 Index Scan using ix_passenger_name_outbound on tickets  (cost=0.43..14.97 rows=12 width=52) (actual time=0.036..0.044 rows=4.00 loops=1)
   Index Cond: (passenger_name = 'Claudio Gonzalez'::text)
   Filter: (passenger_name ~~ 'Claudio Gonzalez'::text)
   Index Searches: 1
   Buffers: shared hit=7
 Planning Time: 0.143 ms
 Execution Time: 0.061 ms
(7 rows)
```
Видим использование частичного индекса. Время выполнения 0.061 ms.

Создадим индекс на функцию lower()

```sh
demo=# create index ix_passenger_name_lower on bookings.tickets (lower(passenger_name));
CREATE INDEX
demo=# \d ix_passenger_name_lower
   Index "bookings.ix_passenger_name_lower"
 Column | Type | Key? |      Definition
--------+------+------+-----------------------
 lower  | text | yes  | lower(passenger_name)
btree, for table "bookings.tickets"
```

Выборка и план
```sh
demo=# select * from tickets where lower(passenger_name)='claudio gonzalez';
   ticket_no   | book_ref |   passenger_id   |  passenger_name  | outbound
---------------+----------+------------------+------------------+----------
 0005432000001 | 2EW1SQ   | CL 7793846138778 | Claudio Gonzalez | t
 0005433107894 | 6YCAV0   | CL 4110428429827 | Claudio Gonzalez | t
 0005433107899 | 6YCAV0   | CL 4110428429827 | Claudio Gonzalez | f
 0005433457417 | WVSZP6   | CL 4177069534051 | Claudio Gonzalez | t
 0005433457418 | WVSZP6   | CL 4177069534051 | Claudio Gonzalez | f
 0005434805369 | IRCP19   | CL 7139727511111 | Claudio Gonzalez | t
 0005434805374 | IRCP19   | CL 7139727511111 | Claudio Gonzalez | f
(7 rows)

demo=# explain analyze
select * from tickets where lower(passenger_name)='claudio gonzalez';
                                                               QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on tickets  (cost=146.47..12794.66 rows=14870 width=52) (actual time=0.044..0.048 rows=7.00 loops=1)
   Recheck Cond: (lower(passenger_name) = 'claudio gonzalez'::text)
   Heap Blocks: exact=4
   Buffers: shared hit=7
   ->  Bitmap Index Scan on ix_passenger_name_lower  (cost=0.00..142.75 rows=14870 width=0) (actual time=0.031..0.031 rows=7.00 loops=1)
         Index Cond: (lower(passenger_name) = 'claudio gonzalez'::text)
         Index Searches: 1
         Buffers: shared hit=3
 Planning Time: 0.101 ms
 Execution Time: 0.068 ms
(10 rows)
```
Есть использование фукционального индекса. Время выполнения 0.068 ms.

Создадим индекс на 2 поля book_ref и passenger_name
```sh
demo=# create index ix_passenger_name_book_ref on bookings.tickets (book_ref, passenger_name);
CREATE INDEX
demo=# \d ix_passenger_name_book_ref
      Index "bookings.ix_passenger_name_book_ref"
     Column     |     Type     | Key? |   Definition
----------------+--------------+------+----------------
 book_ref       | character(6) | yes  | book_ref
 passenger_name | text         | yes  | passenger_name
btree, for table "bookings.tickets"
```

Делаем выборку и план.  
Перед выборкой удалим индекс ix_passenger_name, если этого не сделать, то Postgres будет строить план на основании него. 

```sh
demo=# drop index ix_passenger_name;
DROP INDEX
demo=# select * from tickets where passenger_name = 'Claudio Gonzalez' and book_ref like 'W%';
   ticket_no   | book_ref |   passenger_id   |  passenger_name  | outbound
---------------+----------+------------------+------------------+----------
 0005433457417 | WVSZP6   | CL 4177069534051 | Claudio Gonzalez | t
 0005433457418 | WVSZP6   | CL 4177069534051 | Claudio Gonzalez | f
(2 rows)

demo=# explain analyze
select * from tickets where passenger_name = 'Claudio Gonzalez' and book_ref like 'W%';
                                                                  QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------------------
 Index Scan using ix_passenger_name_book_ref on tickets  (cost=0.43..38506.01 rows=1 width=52) (actual time=66.776..72.789 rows=2.00 loops=1)
   Index Cond: (passenger_name = 'Claudio Gonzalez'::text)
   Filter: (book_ref ~~ 'W%'::text)
   Rows Removed by Filter: 5
   Index Searches: 1
   Buffers: shared hit=14628
 Planning Time: 0.288 ms
 Execution Time: 72.807 ms
(8 rows)
```
Используется ix_passenger_name_book_ref, даже если поля в условии переданы не в том порядке, в каком определены в индексе.
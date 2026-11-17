## Работаем на виртуальной машине Ubuntu 26.04 c postgresql 18


### Cоздаем тестовую среду и инициализируем

Настраиваем postgres так, чтобы в журнал сообщений записывались ожидания блокировок дольше 200 мс  
```sh
root@ubuntu01:~# sudo -u postgres psql
psql (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))
Type "help" for help.

postgres=# show log_lock_waits;
 log_lock_waits
----------------
 off
(1 row)

postgres=# show deadlock_timeout;
 deadlock_timeout
------------------
 1s
(1 row)

postgres=# alter system set log_lock_waits=on;
ALTER SYSTEM
postgres=# alter system set deadlock_timeout=200;
ALTER SYSTEM
postgres=# select pg_reload_conf();
 pg_reload_conf
----------------
 t
(1 row)

postgres=# show deadlock_timeout;
 deadlock_timeout
------------------
 200ms
(1 row)

postgres=# show log_lock_waits;
 log_lock_waits
----------------
 on
(1 row)

postgres=#
```

Создаем тестовую БД и таблицу 
```sh
postgres=# create database hw08;
CREATE DATABASE
postgres=# \c hw08
You are now connected to database "hw08" as user "postgres".
hw08=# create table test(id int, updated_ts timestamptz);
CREATE TABLE
hw08=#
```

Проверим что есть сообщения о блокировке

Первая сессия
```sh
hw08=# insert into test values(1, now());
INSERT 0 1
hw08=# begin;
BEGIN
hw08=*# update test set updated_ts=now() where id = 1;
UPDATE 1
```

Вторая сессия 
```sh
hw08=# select * from test where id = 1 for update;
```

Видим сообщения в логе
```sh
2026-11-16 22:58:08.552 UTC [20904] postgres@hw08 LOG:  process 20904 still waiting for ShareLock on transaction 2077326 after 201.987 ms
2026-11-16 22:58:08.552 UTC [20904] postgres@hw08 DETAIL:  Process holding the lock: 4362. Wait queue: 20904.
2026-11-16 22:58:08.552 UTC [20904] postgres@hw08 CONTEXT:  while locking tuple (0,2) in relation "test"
2026-11-16 22:58:08.552 UTC [20904] postgres@hw08 STATEMENT:  select * from test where id = 1 for update;
```

Соответственно после commit в первой сессии
```sh
2026-11-16 22:58:50.591 UTC [20904] postgres@hw08 LOG:  process 20904 acquired ShareLock on transaction 2077326 after 42240.452 ms
2026-11-16 22:58:50.591 UTC [20904] postgres@hw08 CONTEXT:  while locking tuple (0,2) in relation "test"
2026-11-16 22:58:50.591 UTC [20904] postgres@hw08 STATEMENT:  select * from test where id = 1 for update;
```

### Блокировка 3х сессий

Открываем 3 сессии и выполняем запрос update

в первой сессии
```sh
hw08=# begin; update test set updated_ts=now() where id = 1;
BEGIN
UPDATE 1
hw08=*#
```

в двух других сессиях
```sh 
hw08=# update test set updated_ts=now() where id = 1;
```

Логи 
```sh 
2026-11-16 23:25:52.263 UTC [20904] postgres@hw08 LOG:  process 20904 still waiting for ShareLock on transaction 2077334 after 225.787 ms
2026-11-16 23:25:52.263 UTC [20904] postgres@hw08 DETAIL:  Process holding the lock: 4362. Wait queue: 20904.
2026-11-16 23:25:52.263 UTC [20904] postgres@hw08 CONTEXT:  while updating tuple (0,9) in relation "test"
2026-11-16 23:25:52.263 UTC [20904] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 1;
2026-11-16 23:25:59.565 UTC [21252] postgres@hw08 LOG:  process 21252 still waiting for ExclusiveLock on tuple (0,9) of relation 73776 of database 73775 after 200.454 ms
2026-11-16 23:25:59.565 UTC [21252] postgres@hw08 DETAIL:  Process holding the lock: 20904. Wait queue: 21252.
2026-11-16 23:25:59.565 UTC [21252] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 1;
2026-11-16 23:26:00.660 UTC [1876] LOG:  checkpoint starting: time
2026-11-16 23:26:00.780 UTC [1876] LOG:  checkpoint complete: wrote 1 buffers (0.0%), wrote 0 SLRU buffers; 0 WAL file(s) added, 0 removed, 0 recycled; write=0.102 s, sync=0.004 s, total=0.120 s; sync files=1, longest=0.004 s, average=0.004 s; distance=0 kB, estimate=1008 kB; lsn=4/7EE3B250, redo lsn=4/7EE3B1F0
2026-11-16 23:26:37.508 UTC [20904] postgres@hw08 LOG:  process 20904 acquired ShareLock on transaction 2077334 after 45470.655 ms
2026-11-16 23:26:37.508 UTC [20904] postgres@hw08 CONTEXT:  while updating tuple (0,9) in relation "test"
2026-11-16 23:26:37.508 UTC [20904] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 1;
2026-11-16 23:26:37.508 UTC [21252] postgres@hw08 LOG:  process 21252 acquired ExclusiveLock on tuple (0,9) of relation 73776 of database 73775 after 38143.218 ms
2026-11-16 23:26:37.508 UTC [21252] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 1;
2026-11-16 23:27:00.815 UTC [1876] LOG:  checkpoint starting: time
2026-11-16 23:27:00.956 UTC [1876] LOG:  checkpoint complete: wrote 1 buffers (0.0%), wrote 1 SLRU buffers; 0 WAL file(s) added, 0 removed, 0 recycled; write=0.125 s, sync=0.005 s, total=0.141 s; sync files=2, longest=0.003 s, average=0.003 s; distance=1 kB, estimate=907 kB; lsn=4/7EE3B6F8, redo lsn=4/7EE3B6A0
2026-11-16 23:33:18.290 UTC [20904] postgres@hw08 LOG:  process 20904 still waiting for ShareLock on transaction 2077337 after 227.258 ms
2026-11-16 23:33:18.290 UTC [20904] postgres@hw08 DETAIL:  Process holding the lock: 4362. Wait queue: 20904.
2026-11-16 23:33:18.290 UTC [20904] postgres@hw08 CONTEXT:  while updating tuple (0,12) in relation "test"
2026-11-16 23:33:18.290 UTC [20904] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 1;
2026-11-16 23:33:22.400 UTC [21252] postgres@hw08 LOG:  process 21252 still waiting for ExclusiveLock on tuple (0,12) of relation 73776 of database 73775 after 217.053 ms
2026-11-16 23:33:22.400 UTC [21252] postgres@hw08 DETAIL:  Process holding the lock: 20904. Wait queue: 21252.
2026-11-16 23:33:22.400 UTC [21252] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 1;
2026-11-16 23:33:31.377 UTC [1876] LOG:  checkpoint starting: time
2026-11-16 23:33:31.505 UTC [1876] LOG:  checkpoint complete: wrote 1 buffers (0.0%), wrote 0 SLRU buffers; 0 WAL file(s) added, 0 removed, 0 recycled; write=0.103 s, sync=0.004 s, total=0.128 s; sync files=1, longest=0.004 s, average=0.004 s; distance=0 kB, estimate=817 kB; lsn=4/7EE3BAF0, redo lsn=4/7EE3BA90
```

в четвертой сессии читаем таблицу pg_locks
```sh
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction |  pid  |       mode       | granted | fastpath |           waitstart
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-------+------------------+---------+----------+-------------------------------
 relation      |    73775 |    73776 |      |       |            |               |         |       |          | 6/14               |  4362 | RowExclusiveLock | t       | t        |
 virtualxid    |          |          |      |       | 6/14       |               |         |       |          | 6/14               |  4362 | ExclusiveLock    | t       | t        |
 relation      |    73775 |    73776 |      |       |            |               |         |       |          | 20/10              | 20904 | RowExclusiveLock | t       | t        |
 virtualxid    |          |          |      |       | 20/10      |               |         |       |          | 20/10              | 20904 | ExclusiveLock    | t       | t        |
 relation      |    73775 |    73776 |      |       |            |               |         |       |          | 22/5               | 21252 | RowExclusiveLock | t       | t        |
 virtualxid    |          |          |      |       | 22/5       |               |         |       |          | 22/5               | 21252 | ExclusiveLock    | t       | t        |
 relation      |    73775 |    12073 |      |       |            |               |         |       |          | 24/7               | 21396 | AccessShareLock  | t       | t        |
 virtualxid    |          |          |      |       | 24/7       |               |         |       |          | 24/7               | 21396 | ExclusiveLock    | t       | t        |
 tuple         |    73775 |    73776 |    0 |    12 |            |               |         |       |          | 22/5               | 21252 | ExclusiveLock    | f       | f        | 2026-11-16 23:33:22.183298+00
 transactionid |          |          |      |       |            |       2077337 |         |       |          | 20/10              | 20904 | ShareLock        | f       | f        | 2026-11-16 23:33:18.063389+00
 transactionid |          |          |      |       |            |       2077338 |         |       |          | 20/10              | 20904 | ExclusiveLock    | t       | f        |
 transactionid |          |          |      |       |            |       2077337 |         |       |          | 6/14               |  4362 | ExclusiveLock    | t       | f        |
 tuple         |    73775 |    73776 |    0 |    12 |            |               |         |       |          | 20/10              | 20904 | ExclusiveLock    | t       | f        |
 transactionid |          |          |      |       |            |       2077339 |         |       |          | 22/5               | 21252 | ExclusiveLock    | t       | f        |
(14 rows)

```

Через SELECT pg_backend_pid(); можно узнать pid каждой сессии  
1 сессия - 4362  
2 сессия - 20904  
3 сессия - 21252  
4 сессия (select from pg_locks) - 21396  
  
73775 (hw08)  
73776 (test table)  
12073 (pg_locks)  

Видим 4 записи для virtualxid, каждый процесс получил свою эксклюзивную блокировку виртуальной транзакции.    
virtualxid - виртуальный идентификатор транзакции, используется для отслеживания и управления транзакциями, которые не выполняют запись в базу данных.  
```sh
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction |  pid  |       mode       | granted | fastpath |           waitstart
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-------+------------------+---------+----------+-------------------------------
 virtualxid    |          |          |      |       | 6/14       |               |         |       |          | 6/14               |  4362 | ExclusiveLock    | t       | t        |
 virtualxid    |          |          |      |       | 20/10      |               |         |       |          | 20/10              | 20904 | ExclusiveLock    | t       | t        |
 virtualxid    |          |          |      |       | 22/5       |               |         |       |          | 22/5               | 21252 | ExclusiveLock    | t       | t        |
 virtualxid    |          |          |      |       | 24/7       |               |         |       |          | 24/7               | 21396 | ExclusiveLock    | t       | t        |
```

Также видим 3 ExclusiveLock блокировки на каждую транзакцию, своя для каждой сессии. 
```sh
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction |  pid  |       mode       | granted | fastpath |           waitstart
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-------+------------------+---------+----------+-------------------------------
 transactionid |          |          |      |       |            |       2077338 |         |       |          | 20/10              | 20904 | ExclusiveLock    | t       | f        |
 transactionid |          |          |      |       |            |       2077337 |         |       |          | 6/14               |  4362 | ExclusiveLock    | t       | f        |
 transactionid |          |          |      |       |            |       2077339 |         |       |          | 22/5               | 21252 | ExclusiveLock    | t       | f        |
```

И еще получены 3 RowExclusiveLock блокировки для каждого процесса. Как раз для 3х update в каждой сессии.  
RowExclusiveLock - режим блокировки, который обеспечивает исключительный доступ на уровне строк к таблице во время её изменения.  
```sh
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction |  pid  |       mode       | granted | fastpath |           waitstart
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-------+------------------+---------+----------+-------------------------------
 relation      |    73775 |    73776 |      |       |            |               |         |       |          | 6/14               |  4362 | RowExclusiveLock | t       | t        |
 relation      |    73775 |    73776 |      |       |            |               |         |       |          | 20/10              | 20904 | RowExclusiveLock | t       | t        |
 relation      |    73775 |    73776 |      |       |            |               |         |       |          | 22/5               | 21252 | RowExclusiveLock | t       | t        |
```

Для 4 сесии видим одну AccessShareLock для таблицы - это как раз select from pg_locks
```sh
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction |  pid  |       mode       | granted | fastpath |           waitstart
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-------+------------------+---------+----------+-------------------------------
 relation      |    73775 |    12073 |      |       |            |               |         |       |          | 24/7               | 21396 | AccessShareLock  | t       | t        |
```

Видим что первая сессия получила RowExclusiveLock на таблицу
```sh
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction |  pid  |       mode       | granted | fastpath |           waitstart
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-------+------------------+---------+----------+-------------------------------
 relation      |    73775 |    73776 |      |       |            |               |         |       |          | 6/14               |  4362 | RowExclusiveLock | t       | t        |
```

Вторая сессия захватила ExclusiveLock на кортеж (tuple) в нашей таблице и ждет (granted=f) когда транзакция 2077337 первого процесса завершится (ShareLock)
```sh
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction |  pid  |       mode       | granted | fastpath |           waitstart
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-------+------------------+---------+----------+-------------------------------
 transactionid |          |          |      |       |            |       2077337 |         |       |          | 20/10              | 20904 | ShareLock        | f       | f        | 2026-11-16 23:33:18.063389+00
 tuple         |    73775 |    73776 |    0 |    12 |            |               |         |       |          | 20/10              | 20904 | ExclusiveLock    | t       | f        |
```

Третья сессия ждет захвата ExclusiveLock на изменяемый кортеж, но пока он захвачен второй сессией
```sh
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction |  pid  |       mode       | granted | fastpath |           waitstart
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-------+------------------+---------+----------+-------------------------------
 tuple         |    73775 |    73776 |    0 |    12 |            |               |         |       |          | 22/5               | 21252 | ExclusiveLock    | f       | f        | 2026-11-16 23:33:22.183298+00
```

### Взаимоблокировка 3х транзакций

Добавим еще 2 записи
```sh
hw08=# insert into test values(2, now());
INSERT 0 1
hw08=# insert into test values(3, now());
INSERT 0 1
```

В первой сессии выполним 
```sh
begin;
update test set updated_ts=now() where id = 2;
select pg_sleep(20);
update test set updated_ts=now() where id = 3;
commit;
```

Во второй сессии выполним
```sh
begin;
update test set updated_ts=now() where id = 3;
select pg_sleep(20);
update test set updated_ts=now() where id = 1;
commit;
```

В третьей сессии
```sh
begin;
update test set updated_ts=now() where id = 1;
select pg_sleep(20);
update test set updated_ts=now() where id = 2;
commit;
```
Получаем ошибку 

```sh
ERROR:  deadlock detected
DETAIL:  Process 21252 waits for ShareLock on transaction 2077347; blocked by process 4362.
Process 4362 waits for ShareLock on transaction 2077348; blocked by process 20904.
Process 20904 waits for ShareLock on transaction 2077349; blocked by process 21252.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,25) in relation "test"
ROLLBACK
```

Журнал содержит более полную информацию (включая текст запроса), поэтому изучая его можно разобраться что случилось постфактум
```sh
2026-11-17 00:43:20.355 UTC [4362] postgres@hw08 LOG:  process 4362 still waiting for ShareLock on transaction 2077348 after 200.733 ms
2026-11-17 00:43:20.355 UTC [4362] postgres@hw08 DETAIL:  Process holding the lock: 20904. Wait queue: 4362.
2026-11-17 00:43:20.355 UTC [4362] postgres@hw08 CONTEXT:  while updating tuple (0,23) in relation "test"
2026-11-17 00:43:20.355 UTC [4362] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 3;
2026-11-17 00:43:25.909 UTC [20904] postgres@hw08 LOG:  process 20904 still waiting for ShareLock on transaction 2077349 after 207.080 ms
2026-11-17 00:43:25.909 UTC [20904] postgres@hw08 DETAIL:  Process holding the lock: 21252. Wait queue: 20904.
2026-11-17 00:43:25.909 UTC [20904] postgres@hw08 CONTEXT:  while updating tuple (0,24) in relation "test"
2026-11-17 00:43:25.909 UTC [20904] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 1;
2026-11-17 00:43:31.843 UTC [21252] postgres@hw08 LOG:  process 21252 detected deadlock while waiting for ShareLock on transaction 2077347 after 210.460 ms
2026-11-17 00:43:31.843 UTC [21252] postgres@hw08 DETAIL:  Process holding the lock: 4362. Wait queue: .
2026-11-17 00:43:31.843 UTC [21252] postgres@hw08 CONTEXT:  while updating tuple (0,25) in relation "test"
2026-11-17 00:43:31.843 UTC [21252] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 2;
2026-11-17 00:43:31.844 UTC [21252] postgres@hw08 ERROR:  deadlock detected
2026-11-17 00:43:31.844 UTC [21252] postgres@hw08 DETAIL:  Process 21252 waits for ShareLock on transaction 2077347; blocked by process 4362.
	Process 4362 waits for ShareLock on transaction 2077348; blocked by process 20904.
	Process 20904 waits for ShareLock on transaction 2077349; blocked by process 21252.
	Process 21252: update test set updated_ts=now() where id = 2;
	Process 4362: update test set updated_ts=now() where id = 3;
	Process 20904: update test set updated_ts=now() where id = 1;
2026-11-17 00:43:31.844 UTC [21252] postgres@hw08 HINT:  See server log for query details.
2026-11-17 00:43:31.844 UTC [21252] postgres@hw08 CONTEXT:  while updating tuple (0,25) in relation "test"
2026-11-17 00:43:31.844 UTC [21252] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 2;
2026-11-17 00:43:31.845 UTC [20904] postgres@hw08 LOG:  process 20904 acquired ShareLock on transaction 2077349 after 6142.449 ms
2026-11-17 00:43:31.845 UTC [20904] postgres@hw08 CONTEXT:  while updating tuple (0,24) in relation "test"
2026-11-17 00:43:31.845 UTC [20904] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 1;
2026-11-17 00:43:31.850 UTC [4362] postgres@hw08 LOG:  process 4362 acquired ShareLock on transaction 2077348 after 11695.080 ms
2026-11-17 00:43:31.850 UTC [4362] postgres@hw08 CONTEXT:  while updating tuple (0,23) in relation "test"
2026-11-17 00:43:31.850 UTC [4362] postgres@hw08 STATEMENT:  update test set updated_ts=now() where id = 3;
```

### Взаимоблокировка в 2х транзакциях без where

Взаимоблокировка возможна, все дело в порядке обхода строк, т.е какой план построит Postgres.
Для команды UPDATE нет ключевого выражения order by и как это воспроизвести одной лишь командой update (и без where с подзапросами и без курсоров) мне неизвестно.

Но вот воспроизвести deadlock через select for update можно при условии что запросы запустятся одновременно.

```sh
select id from test order by id asc for update; -- в первой сессии 
select id from test order by id desc for update; -- во второй сесии
```
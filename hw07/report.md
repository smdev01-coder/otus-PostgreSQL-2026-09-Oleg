## Работаем на виртуальной машине Ubuntu 26.04 c postgresql 18


### Cоздаем тестовую среду и инициализируем

Настраиваем выполнение контрольной точки раз в 30 секунд и проверяем что включено логирование контрольных точек  
```sh
root@ubuntu01:~# sudo -u postgres psql
psql (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))
Type "help" for help.

postgres=# SHOW logging_collector;
 logging_collector
-------------------
 on
(1 row)

postgres=# show checkpoint_timeout;
 checkpoint_timeout
--------------------
 5min
(1 row)

postgres=# show log_checkpoints;
 log_checkpoints
-----------------
 on
(1 row)

postgres=# ALTER SYSTEM SET checkpoint_timeout = '30 s';
ALTER SYSTEM
postgres=# select pg_reload_conf();
 pg_reload_conf
----------------
 t
(1 row)

postgres=# show log_checkpoints;
 log_checkpoints
-----------------
 on
(1 row)

postgres=# show checkpoint_timeout;
 checkpoint_timeout
--------------------
 30s
(1 row)
```

Зафиксируем начальные значения статистики контрольных точек и WAL  
Завершенных контрольных точек 3 (pg_stat_checkpointer.num_done)  
Запрошенных системой 2 (pg_stat_checkpointer.num_requested)  
Размер wal 5747 байт (pg_stat_wal.wal_bytes)  
```sh
postgres=# SELECT * FROM pg_stat_checkpointer;
 num_timed | num_requested | num_done | restartpoints_timed | restartpoints_req | restartpoints_done | write_time | sync_time | buffers_written | slru_written |          stats_reset
-----------+---------------+----------+---------------------+-------------------+--------------------+------------+-----------+-----------------+--------------+-------------------------------
        16 |             2 |        3 |                   0 |                 0 |                  0 |        121 |        12 |               2 |            4 | 2026-11-04 21:22:36.613285+00
(1 row)

postgres=# SELECT * FROM pg_stat_wal;
 wal_records | wal_fpi | wal_bytes | wal_buffers_full |          stats_reset
-------------+---------+-----------+------------------+-------------------------------
          15 |       1 |      5747 |                0 | 2026-11-04 21:22:36.613285+00
(1 row)

2026-11-04 21:30:36.035 UTC [1883] LOG:  checkpoint starting: immediate force wait
2026-11-04 21:30:36.054 UTC [1883] LOG:  checkpoint complete: wrote 1 buffers (0.0%), wrote 0 SLRU buffers; 0 WAL file(s) added, 0 removed, 0 recycled; write=0.002 s, sync=0.003 s, total=0.019 s; sync files=1, longest=0.003 s, average=0.003 s; distance=4 kB, estimate=4 kB; lsn=1/C5840F68, redo lsn=1/C5840F10
2026-11-04 21:31:06.090 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:31:06.220 UTC [1883] LOG:  checkpoint complete: wrote 1 buffers (0.0%), wrote 1 SLRU buffers; 0 WAL file(s) added, 0 removed, 0 recycled; write=0.112 s, sync=0.005 s, total=0.130 s; sync files=2, longest=0.004 s, average=0.003 s; distance=5 kB, estimate=5 kB; lsn=1/C5842418, redo lsn=1/C58423C0
```

Создаем тестовую БД hw07 и прогоняем pgbench  
```sh
postgres=# create database hw07;
CREATE DATABASE
postgres=# \q
root@ubuntu01:~# sudo -u postgres pgbench -i -s 100 -d hw07
dropping old tables...
NOTICE:  table "pgbench_accounts" does not exist, skipping
NOTICE:  table "pgbench_branches" does not exist, skipping
NOTICE:  table "pgbench_history" does not exist, skipping
NOTICE:  table "pgbench_tellers" does not exist, skipping
creating tables...
generating data (client-side)...
vacuuming...
creating primary keys...
done in 35.54 s (drop tables 0.00 s, create tables 0.01 s, client-side generate 30.35 s, vacuum 1.19 s, primary keys 4.00 s).

root@ubuntu01:~# sudo -u postgres pgbench -P 30 -T 600 hw07
pgbench (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))
starting vacuum...end.
progress: 30.0 s, 273.3 tps, lat 3.658 ms stddev 2.366, 0 failed
progress: 60.0 s, 252.7 tps, lat 3.957 ms stddev 3.112, 0 failed
progress: 90.0 s, 247.2 tps, lat 4.046 ms stddev 3.312, 0 failed
progress: 120.0 s, 248.5 tps, lat 4.024 ms stddev 3.157, 0 failed
progress: 150.0 s, 244.2 tps, lat 4.095 ms stddev 4.092, 0 failed
progress: 180.0 s, 242.8 tps, lat 4.118 ms stddev 5.309, 0 failed
progress: 210.0 s, 243.3 tps, lat 4.108 ms stddev 2.760, 0 failed
progress: 240.0 s, 249.3 tps, lat 4.012 ms stddev 2.997, 0 failed
progress: 270.0 s, 41.9 tps, lat 23.884 ms stddev 35.713, 0 failed
progress: 300.0 s, 27.8 tps, lat 35.925 ms stddev 37.816, 0 failed
progress: 330.0 s, 32.0 tps, lat 31.265 ms stddev 36.385, 0 failed
progress: 360.0 s, 27.9 tps, lat 35.898 ms stddev 37.228, 0 failed
progress: 390.0 s, 30.0 tps, lat 33.353 ms stddev 35.799, 0 failed
progress: 420.0 s, 29.7 tps, lat 33.615 ms stddev 35.967, 0 failed
progress: 450.0 s, 32.1 tps, lat 31.195 ms stddev 35.029, 0 failed
progress: 480.0 s, 30.5 tps, lat 32.713 ms stddev 35.435, 0 failed
progress: 510.0 s, 31.3 tps, lat 31.851 ms stddev 35.667, 0 failed
progress: 540.0 s, 30.9 tps, lat 32.471 ms stddev 35.598, 0 failed
progress: 570.0 s, 30.0 tps, lat 33.351 ms stddev 35.507, 0 failed
progress: 600.0 s, 28.8 tps, lat 34.748 ms stddev 37.183, 0 failed
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 100
query mode: simple
number of clients: 1
number of threads: 1
maximum number of tries: 1
duration: 600 s
number of transactions actually processed: 71224
number of failed transactions: 0 (0.000%)
latency average = 8.424 ms
latency stddev = 17.932 ms
initial connection time = 3.119 ms
tps = 118.694484 (without initial connection time)
```

Зафиксируем конечные значения статистики контрольных точек и WAL  
Завершенных контрольных точек 25 (pg_stat_checkpointer.num_done)  
Запрошенных системой 3 (pg_stat_checkpointer.num_requested)  
Размер wal 2258168011 байт (pg_stat_wal.wal_bytes)  
```sh
root@ubuntu01:~# sudo -u postgres psql
psql (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))
Type "help" for help.

postgres=# SELECT * FROM pg_stat_checkpointer;
 num_timed | num_requested | num_done | restartpoints_timed | restartpoints_req | restartpoints_done | write_time | sync_time | buffers_written | slru_written |          stats_reset
-----------+---------------+----------+---------------------+-------------------+--------------------+------------+-----------+-----------------+--------------+-------------------------------
        46 |             3 |       25 |                   0 |                 0 |                  0 |     570329 |     14822 |           99930 |           46 | 2026-11-04 21:22:36.613285+00
(1 row)

postgres=# SELECT * FROM pg_stat_wal;
 wal_records | wal_fpi | wal_bytes  | wal_buffers_full |          stats_reset
-------------+---------+------------+------------------+-------------------------------
      849257 |  147937 | 2258168011 |           116992 | 2026-11-04 21:22:36.613285+00
(1 row)

```

Логи postgres
```sh
2026-11-04 21:33:06.869 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:33:28.439 UTC [1883] LOG:  checkpoint complete: wrote 967 buffers (5.9%), wrote 1 SLRU buffers; 0 WAL file(s) added, 1 removed, 29 recycled; write=11.104 s, sync=10.259 s, total=21.570 s; sync files=314, longest=8.303 s, average=0.033 s; distance=484148 kB, estimate=484148 kB; lsn=2/4409848, redo lsn=1/E310F4F0
2026-11-04 21:33:28.439 UTC [1883] LOG:  checkpoints are occurring too frequently (22 seconds apart)
2026-11-04 21:33:28.439 UTC [1883] HINT:  Consider increasing the configuration parameter "max_wal_size".
2026-11-04 21:33:28.440 UTC [1883] LOG:  checkpoint starting: wal
2026-11-04 21:33:56.429 UTC [1883] LOG:  checkpoint complete: wrote 37 buffers (0.2%), wrote 0 SLRU buffers; 0 WAL file(s) added, 0 removed, 33 recycled; write=26.629 s, sync=1.239 s, total=27.990 s; sync files=8, longest=1.055 s, average=0.155 s; distance=552609 kB, estimate=552609 kB; lsn=2/1281AC10, redo lsn=2/4CB7C80
2026-11-04 21:35:59.084 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:36:26.248 UTC [1883] LOG:  checkpoint complete: wrote 9990 buffers (61.0%), wrote 4 SLRU buffers; 0 WAL file(s) added, 0 removed, 17 recycled; write=26.900 s, sync=0.143 s, total=27.165 s; sync files=40, longest=0.081 s, average=0.004 s; distance=267304 kB, estimate=524079 kB; lsn=2/1B3AE808, redo lsn=2/151C1E40
2026-11-04 21:36:29.254 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:36:56.110 UTC [1883] LOG:  checkpoint complete: wrote 9787 buffers (59.7%), wrote 3 SLRU buffers; 0 WAL file(s) added, 0 removed, 6 recycled; write=26.763 s, sync=0.037 s, total=26.857 s; sync files=16, longest=0.016 s, average=0.003 s; distance=111566 kB, estimate=482828 kB; lsn=2/21912E68, redo lsn=2/1BEB5668
2026-11-04 21:36:59.113 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:37:26.089 UTC [1883] LOG:  checkpoint complete: wrote 9409 buffers (57.4%), wrote 2 SLRU buffers; 0 WAL file(s) added, 4 removed, 3 recycled; write=26.869 s, sync=0.041 s, total=26.976 s; sync files=11, longest=0.016 s, average=0.004 s; distance=104040 kB, estimate=444949 kB; lsn=2/280D7BE8, redo lsn=2/2244F8A8
2026-11-04 21:37:29.100 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:37:56.158 UTC [1883] LOG:  checkpoint complete: wrote 9358 buffers (57.1%), wrote 3 SLRU buffers; 0 WAL file(s) added, 4 removed, 2 recycled; write=26.931 s, sync=0.070 s, total=27.059 s; sync files=15, longest=0.029 s, average=0.005 s; distance=105402 kB, estimate=410994 kB; lsn=2/2E4A8308, redo lsn=2/28B3E478
2026-11-04 21:37:59.164 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:38:26.290 UTC [1883] LOG:  checkpoint complete: wrote 9225 buffers (56.3%), wrote 2 SLRU buffers; 0 WAL file(s) added, 4 removed, 2 recycled; write=26.862 s, sync=0.202 s, total=27.126 s; sync files=9, longest=0.174 s, average=0.023 s; distance=102728 kB, estimate=380168 kB; lsn=2/34738EC0, redo lsn=2/2EF90858
2026-11-04 21:38:29.294 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:38:56.146 UTC [1883] LOG:  checkpoint complete: wrote 9324 buffers (56.9%), wrote 4 SLRU buffers; 0 WAL file(s) added, 4 removed, 3 recycled; write=26.730 s, sync=0.062 s, total=26.852 s; sync files=16, longest=0.039 s, average=0.004 s; distance=100050 kB, estimate=352156 kB; lsn=2/3A694188, redo lsn=2/351452C0
2026-11-04 21:38:59.151 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:39:26.166 UTC [1883] LOG:  checkpoint complete: wrote 9040 buffers (55.2%), wrote 2 SLRU buffers; 0 WAL file(s) added, 4 removed, 2 recycled; write=26.900 s, sync=0.036 s, total=27.016 s; sync files=9, longest=0.011 s, average=0.004 s; distance=98048 kB, estimate=326745 kB; lsn=2/405D5828, redo lsn=2/3B105358
2026-11-04 21:39:29.205 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:39:56.726 UTC [1883] LOG:  checkpoint complete: wrote 9398 buffers (57.4%), wrote 2 SLRU buffers; 0 WAL file(s) added, 3 removed, 3 recycled; write=26.811 s, sync=0.178 s, total=27.521 s; sync files=18, longest=0.140 s, average=0.010 s; distance=97774 kB, estimate=303848 kB; lsn=2/4419BE68, redo lsn=2/41080E78
2026-11-04 21:39:59.729 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:40:26.442 UTC [1883] LOG:  checkpoint complete: wrote 6138 buffers (37.5%), wrote 2 SLRU buffers; 0 WAL file(s) added, 3 removed, 0 recycled; write=26.268 s, sync=0.078 s, total=26.713 s; sync files=9, longest=0.049 s, average=0.009 s; distance=51641 kB, estimate=278627 kB; lsn=2/44CF02D0, redo lsn=2/442EF3E8
2026-11-04 21:40:29.447 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:40:56.309 UTC [1883] LOG:  checkpoint complete: wrote 1384 buffers (8.4%), wrote 1 SLRU buffers; 0 WAL file(s) added, 0 removed, 0 recycled; write=26.461 s, sync=0.176 s, total=26.863 s; sync files=16, longest=0.099 s, average=0.011 s; distance=11382 kB, estimate=251903 kB; lsn=2/4598E768, redo lsn=2/44E0CC98
2026-11-04 21:40:59.329 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:41:26.607 UTC [1883] LOG:  checkpoint complete: wrote 1672 buffers (10.2%), wrote 2 SLRU buffers; 0 WAL file(s) added, 1 removed, 0 recycled; write=26.613 s, sync=0.278 s, total=27.278 s; sync files=9, longest=0.132 s, average=0.031 s; distance=13217 kB, estimate=228034 kB; lsn=2/46516C00, redo lsn=2/45AF5270
2026-11-04 21:41:29.633 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:41:56.332 UTC [1883] LOG:  checkpoint complete: wrote 1471 buffers (9.0%), wrote 1 SLRU buffers; 0 WAL file(s) added, 1 removed, 0 recycled; write=26.233 s, sync=0.273 s, total=26.700 s; sync files=11, longest=0.061 s, average=0.025 s; distance=11656 kB, estimate=206396 kB; lsn=2/4708C3E0, redo lsn=2/46657430
2026-11-04 21:41:59.334 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:42:26.246 UTC [1883] LOG:  checkpoint complete: wrote 1507 buffers (9.2%), wrote 2 SLRU buffers; 0 WAL file(s) added, 1 removed, 0 recycled; write=26.476 s, sync=0.181 s, total=26.912 s; sync files=9, longest=0.111 s, average=0.021 s; distance=11967 kB, estimate=186953 kB; lsn=2/47C4E438, redo lsn=2/472070B0
2026-11-04 21:42:29.325 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:42:56.190 UTC [1883] LOG:  checkpoint complete: wrote 1469 buffers (9.0%), wrote 1 SLRU buffers; 0 WAL file(s) added, 0 removed, 0 recycled; write=26.747 s, sync=0.069 s, total=26.866 s; sync files=12, longest=0.050 s, average=0.006 s; distance=11686 kB, estimate=169427 kB; lsn=2/4885BC30, redo lsn=2/47D70960
2026-11-04 21:42:59.192 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:43:26.653 UTC [1883] LOG:  checkpoint complete: wrote 1591 buffers (9.7%), wrote 1 SLRU buffers; 0 WAL file(s) added, 1 removed, 0 recycled; write=26.763 s, sync=0.354 s, total=27.461 s; sync files=9, longest=0.126 s, average=0.040 s; distance=12618 kB, estimate=153746 kB; lsn=2/494F2B40, redo lsn=2/489C3498
2026-11-04 21:43:29.659 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:43:56.297 UTC [1883] LOG:  checkpoint complete: wrote 1621 buffers (9.9%), wrote 2 SLRU buffers; 0 WAL file(s) added, 1 removed, 0 recycled; write=26.343 s, sync=0.166 s, total=26.638 s; sync files=11, longest=0.088 s, average=0.016 s; distance=12855 kB, estimate=139657 kB; lsn=2/4A0DD988, redo lsn=2/49651130
2026-11-04 21:43:59.302 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:44:26.716 UTC [1883] LOG:  checkpoint complete: wrote 1518 buffers (9.3%), wrote 1 SLRU buffers; 0 WAL file(s) added, 1 removed, 0 recycled; write=26.791 s, sync=0.459 s, total=27.414 s; sync files=9, longest=0.261 s, average=0.051 s; distance=12099 kB, estimate=126901 kB; lsn=2/4ADAFD28, redo lsn=2/4A222020
2026-11-04 21:44:29.724 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:44:56.379 UTC [1883] LOG:  checkpoint complete: wrote 1657 buffers (10.1%), wrote 2 SLRU buffers; 0 WAL file(s) added, 0 removed, 0 recycled; write=25.983 s, sync=0.293 s, total=26.655 s; sync files=12, longest=0.109 s, average=0.025 s; distance=13114 kB, estimate=115522 kB; lsn=2/4B9366C0, redo lsn=2/4AEF0B78
2026-11-04 21:44:59.405 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:45:26.392 UTC [1883] LOG:  checkpoint complete: wrote 1472 buffers (9.0%), wrote 1 SLRU buffers; 0 WAL file(s) added, 1 removed, 0 recycled; write=26.603 s, sync=0.191 s, total=26.988 s; sync files=9, longest=0.073 s, average=0.022 s; distance=11756 kB, estimate=105146 kB; lsn=2/4C500A68, redo lsn=2/4BA6BC08
2026-11-04 21:45:29.393 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:45:56.137 UTC [1883] LOG:  checkpoint complete: wrote 1517 buffers (9.3%), wrote 2 SLRU buffers; 0 WAL file(s) added, 1 removed, 0 recycled; write=26.428 s, sync=0.025 s, total=26.745 s; sync files=11, longest=0.012 s, average=0.003 s; distance=12002 kB, estimate=95831 kB; lsn=2/4CAE4A68, redo lsn=2/4C624580
2026-11-04 21:46:29.626 UTC [1883] LOG:  checkpoint starting: time
2026-11-04 21:46:56.091 UTC [1883] LOG:  checkpoint complete: wrote 597 buffers (3.6%), wrote 1 SLRU buffers; 0 WAL file(s) added, 0 removed, 0 recycled; write=26.391 s, sync=0.034 s, total=26.465 s; sync files=9, longest=0.028 s, average=0.004 s; distance=4878 kB, estimate=86736 kB; lsn=2/4CAE7F60, redo lsn=2/4CAE7ED0

```

Объём WAL за 10 минут. Ориентируемся на данные в pg_stat_wal.wal_bytes (разница между значениями в снимках до и после)
~2.1 GB
```sh
postgres=# select pg_size_pretty(2258168011 - 5747);
 pg_size_pretty
----------------
 2154 MB
(1 row)
```

Cредний объём WAL на одну контрольную точку. Ориентируемся на данные pg_stat_checkpointer.num_done (разница между значениями в снимках до и после)
~98 MB
```sh
postgres=# select pg_size_pretty((2258168011 - 5747) / (25 - 3));
 pg_size_pretty
----------------
 98 MB
(1 row)
```

В логах можно обнаружить запись о том что чекпоинт выполнялся не по времени, а по достижению max_wal_size (1GB). Это произошло на этапе инициализации тестовой базы для pgbench.
pg_stat_checkpointer.num_requested (3-2 = 1)
Параметр max_wal_size задаёт максимальный объём WAL-файлов, который может накопиться до принудительной контрольной точки.  
Дана рекомендация по увеличению max_wal_size.

```sh
2026-11-04 21:33:28.439 UTC [1883] LOG:  checkpoints are occurring too frequently (22 seconds apart)
2026-11-04 21:33:28.439 UTC [1883] HINT:  Consider increasing the configuration parameter "max_wal_size".
2026-11-04 21:33:28.440 UTC [1883] LOG:  checkpoint starting: wal
2026-11-04 21:33:56.429 UTC [1883] LOG:  checkpoint complete: wrote 37 buffers (0.2%), wrote 0 SLRU buffers; 0 WAL file(s) added, 0 removed, 33 recycled; write=26.629 s, sync=1.239 s, total=27.990 s; sync files=8, longest=1.055 s, average=0.155 s; distance=552609 kB, estimate=552609 kB; lsn=2/1281AC10, redo lsn=2/4CB7C80
```

Отключаем synchronous_commit
```sh
postgres=# show synchronous_commit;
 synchronous_commit
--------------------
 on
(1 row)

postgres=# alter system set synchronous_commit=off;
ALTER SYSTEM
postgres=# select pg_reload_conf();
 pg_reload_conf
----------------
 t
(1 row)

postgres=# show synchronous_commit;
 synchronous_commit
--------------------
 off
(1 row)
```

Запуск pgbench для synchronous_commit=off  
```sh
root@ubuntu01:~# sudo -u postgres pgbench -P 30 -T 600 hw07
pgbench (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))
starting vacuum...end.
progress: 30.0 s, 457.7 tps, lat 2.184 ms stddev 0.471, 0 failed
progress: 60.0 s, 448.3 tps, lat 2.230 ms stddev 0.609, 0 failed
progress: 90.0 s, 452.3 tps, lat 2.210 ms stddev 0.659, 0 failed
progress: 120.0 s, 451.5 tps, lat 2.215 ms stddev 0.596, 0 failed
progress: 150.0 s, 446.1 tps, lat 2.241 ms stddev 0.731, 0 failed
progress: 180.0 s, 442.3 tps, lat 2.260 ms stddev 0.813, 0 failed
progress: 210.0 s, 453.2 tps, lat 2.206 ms stddev 0.499, 0 failed
progress: 240.0 s, 448.3 tps, lat 2.230 ms stddev 0.570, 0 failed
progress: 270.0 s, 455.2 tps, lat 2.197 ms stddev 1.097, 0 failed
progress: 300.0 s, 454.7 tps, lat 2.199 ms stddev 0.684, 0 failed
progress: 330.0 s, 446.7 tps, lat 2.238 ms stddev 1.358, 0 failed
progress: 360.0 s, 447.2 tps, lat 2.236 ms stddev 0.630, 0 failed
progress: 390.0 s, 449.0 tps, lat 2.227 ms stddev 2.174, 0 failed
progress: 420.0 s, 448.4 tps, lat 2.230 ms stddev 0.439, 0 failed
progress: 450.0 s, 445.1 tps, lat 2.246 ms stddev 0.736, 0 failed
progress: 480.0 s, 439.8 tps, lat 2.273 ms stddev 0.681, 0 failed
progress: 510.0 s, 446.1 tps, lat 2.241 ms stddev 0.555, 0 failed
progress: 540.0 s, 448.7 tps, lat 2.228 ms stddev 0.548, 0 failed
progress: 570.0 s, 451.4 tps, lat 2.215 ms stddev 0.652, 0 failed
progress: 600.0 s, 450.9 tps, lat 2.218 ms stddev 0.504, 0 failed
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 100
query mode: simple
number of clients: 1
number of threads: 1
maximum number of tries: 1
duration: 600 s
number of transactions actually processed: 269493
number of failed transactions: 0 (0.000%)
latency average = 2.226 ms
latency stddev = 0.845 ms
initial connection time = 4.750 ms
tps = 449.155316 (without initial connection time)
```
TPS_sync ~119  
TPS_async ~449  
Асинхронный режим быстрее. Сервер сразу возвращает подтверждение клиенту, не дожидаясь записи WAL на диск.

## Создание второго кластера

Создаем второй кластер 18 версии postgres 
```sh
root@ubuntu01:~# sudo pg_createcluster 18 second --port 5433
Creating new PostgreSQL cluster 18/second ...
/usr/lib/postgresql/18/bin/initdb -D /var/lib/postgresql/18/second --auth-local peer --auth-host scram-sha-256 --no-instructions
The files belonging to this database system will be owned by user "postgres".
This user must also own the server process.

The database cluster will be initialized with locale "en_US.UTF-8".
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are enabled.

fixing permissions on existing directory /var/lib/postgresql/18/second ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... posix
selecting default "max_connections" ... 100
selecting default "shared_buffers" ... 128MB
selecting default time zone ... Etc/UTC
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok
Ver Cluster Port Status Owner    Data directory                Log file
18  second  5433 down   postgres /var/lib/postgresql/18/second /var/log/postgresql/postgresql-18-second.log
root@ubuntu01:~# sudo pg_ctlcluster start 18 second
root@ubuntu01:~# pg_lsclusters
Ver Cluster Port Status Owner    Data directory                Log file
18  main    5432 online postgres /mnt/data/main                log/postgresql-%Y-%m-%d_%H%M%S.log
18  second  5433 online postgres /var/lib/postgresql/18/second /var/log/postgresql/postgresql-18-second.log
```

В 18 версии контрольные суммы данных (data checksums) включены по умолчанию.
```sh
root@ubuntu01:~# sudo -u postgres psql -p 5433
psql (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))
Type "help" for help.

postgres=# show data_directory;
        data_directory
-------------------------------
 /var/lib/postgresql/18/second
(1 row)

postgres=# SHOW data_checksums;
 data_checksums
----------------
 on
(1 row)
```

Создаем БД и тестовую таблицу. Наполняем данными.
Узнаем путь к таблице и делаем принудительный checkpoint.
```
postgres=# create database hw07;
CREATE DATABASE
postgres=# \c hw07
You are now connected to database "hw07" as user "postgres".
hw07=# create table test (
    id serial primary key,
    data text
);
CREATE TABLE
hw07=# insert into test (data)
select 'Some data for checksum ' || g
from generate_series(1, 1000) g;
INSERT 0 1000
hw07=# select pg_relation_filepath('test');
 pg_relation_filepath
----------------------
 base/16388/16390
(1 row)
hw07=# checkpoint;
CHECKPOINT
```

Имитируем повреждение файла (записываем мусор)
```sh
root@ubuntu01:~# sudo -u postgres dd if=/dev/urandom of="/var/lib/postgresql/18/second/base/16388/16390" bs=1 count=10 seek=500 conv=notrunc
10+0 records in
10+0 records out
10 bytes copied, 0.000449095 s, 10 kB/s
```

Делаем рестарт кластера, чтобы гарантировано очистить кэш и заставить обратиться к странице на диске.  
Видим ошибку ERROR:  invalid page in block 0 of relation "base/16388/16390"  
```sh
root@ubuntu01:~# sudo pg_ctlcluster restart 18 second
root@ubuntu01:~# sudo -u postgres psql -p 5433
psql (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))
Type "help" for help.

postgres=# \c hw07
You are now connected to database "hw07" as user "postgres".
hw07=# select * from test;
ERROR:  invalid page in block 0 of relation "base/16388/16390"
hw07=#
```

Для извлечения неповрежденных данных можно выставить ignore_checksum_failure = on; 
Для поврежденной страницы будет выдано предупреждение WARNING:  ignoring checksum failure in block 0 of relation "base/16388/16390"   
А данные которые удалось прочитать можно записать в новую таблицу  
```sh
hw07=# SET ignore_checksum_failure = on;
SET
hw07=# select * from test;
...
WARNING:  ignoring checksum failure in block 0 of relation "base/16388/16390"
hw07=# select * from test limit 10;
 id |           data
----+---------------------------
  1 | Some data for checksum 1
  2 | Some data for checksum 2
  3 | Some data for checksum 3
  4 | Some data for checksum 4
  5 | Some data for checksum 5
  6 | Some data for checksum 6
  7 | Some data for checksum 7
  8 | Some data for checksum 8
  9 | Some data for checksum 9
 10 | Some data for checksum 10
(10 rows)

hw07=# select * from test limit 100;
hw07=# select count(*) from test;
 count
-------
   997
(1 row)
```

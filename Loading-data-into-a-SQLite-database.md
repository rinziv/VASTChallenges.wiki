Create a new db from SQLite.
 ```SQL
sqlite3 vast2015_mc1.db
SQLite version 3.8.5 2014-08-15 22:37:57
Enter ".help" for usage hints.
sqlite> create table movements(ts text, id integer, tag text,x integer, y integer);
sqlite> .separator ","
sqlite> .import park-movement-Fri.csv movements
sqlite> .import park-movement-Sat.csv movements
sqlite> .import park-movement-Sun.csv movements
```

The `.import` command appends new rows read from the CSV file to the existing table. If called more than once on the same file may create duplicate rows.
All the rows are mapped to the corresponding ordinal column. We should remove the headers loaded from the files

```SQL
sqlite> delete from movements where ts="Timestamp";
```
Convert the `ts` field from `text` to `datetime` using date and time functions from SQLite. We create a new table with the new set of columns. We change the format of `ts` field to add padding zero to month, to match standard formatting for timestamps.

```SQL
sqlite> create table movs as select id, datetime(replace(ts,'-6-','-06-')) as ts, x, y, tag from movements ;
sqlite> drop table movements;
sqlite> VACUUM;
```
Create indexes on the table to improve efficiency on the access to the data

```
sqlite> .indices
sqlite> create index if not exists idx_movs_id on movs(id);
sqlite> create index if not exists idx_movs_ts on movs(ts);
```
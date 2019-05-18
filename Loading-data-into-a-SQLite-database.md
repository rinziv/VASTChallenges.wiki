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
Convert the `dt` field from `text` to `datetime` using string concatenation and date time functions from SQLite. We create a new table with the new set of columns. We change the format of `dt` field to add separators for year, month, day, hour and minutes, to match standard formatting for timestamps.

```SQL
sqlite> create table callrecords as select f, t, datetime(substr(dt, 1,4)||'-'||substr(dt,5,2)||'-'||substr(dt,7,2)||' '||substr(dt,10,2)||':'||substr(dt,11,2)||':00') as ts, duration, cid from calls;
sqlite> drop table calls;
sqlite> VACUUM;
```
Create indexes on the table to improve efficiency on the access to the data

```
sqlite> .indices
sqlite> create index if not exists idx_calls_f on callrecords(f);
sqlite> create index if not exists idx_calls_t on callrecords(t);
```
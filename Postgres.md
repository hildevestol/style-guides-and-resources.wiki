## Installation

http://exponential.io/blog/2015/02/21/install-postgresql-on-mac-os-x-via-brew/

## Update

Update via homebrew: brew upgrade postgresql

Blog I followed to upgrade from 9.4 to 9.5
https://kkob.us/2016/01/09/homebrew-and-postgresql-9-5/


## start and stop manually on OSX

- `pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start`
- `pg_ctl -D /usr/local/var/postgres stop -s -m fast`
- http://stackoverflow.com/questions/7975556/how-to-start-postgresql-server-on-mac-os-x

## Cheat sheet

- `\l ?` help
- `\l+` list databases
- `\c dbname` select database
- `\dt` list tables in database
- `\d+ table_name` info about table
- `SELECT COUNT(*) FROM pg_stat_activity;` PG activity
- `SELECT pid, datname, backend_type FROM pg_stat_activity;` More fine grained PG acticity
- `drop schema public cascade;` drop all tables in db
- `DELETE FROM table_name;` deletes all records in table

### List all tables in database with count

```
SELECT 
  nspname AS schemaname,relname,reltuples
FROM pg_class C
LEFT JOIN pg_namespace N ON (N.oid = C.relnamespace)
WHERE 
  nspname NOT IN ('pg_catalog', 'information_schema') AND
  relkind='r' 
ORDER BY reltuples DESC;
```

### See indexes

```
SELECT
    tablename,
    indexname,
    indexdef
FROM
    pg_indexes
WHERE
    schemaname = 'public'
ORDER BY
    tablename,
    indexname;
```
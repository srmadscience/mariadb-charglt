# mariadb-charglt
MariaDB implementation of [Charglt](https://github.com/srmadscience/voltdb-charglt), ported from [mysql-charglt](https://github.com/srmadscience/mysql-charglt).

It has the same basic functionality of charglt, but may be missing stuff - see TODO.

Far more documentation is available at the link above.

## See Also:

* [aerospike-charglt](https://github.com/srmadscience/aerospike-charglt)
* [lakebase-charglt](https://github.com/srmadscience/lakebase-charglt)
* [mongodb-charglt](https://github.com/srmadscience/mongodb-charglt)
* [mysql-charglt](https://github.com/srmadscience/mysql-charglt)
* [oracle-charglt](https://github.com/srmadscience/oracle-charglt)
* [postgres-charglt](https://github.com/srmadscience/postgres-charglt)
* [redis-charglt](https://github.com/srmadscience/redis-charglt)
* [s2-charglt](https://github.com/srmadscience/s2-charglt)
* [voltdb-charglt](https://github.com/srmadscience/voltdb-charglt)

## Requirements

* MariaDB 10.11 or later (tested on 11.4 LTS)
* Java 21 and Maven

To try it locally with Docker:

```
docker run -d --name charglt-mariadb -e MARIADB_ROOT_PASSWORD=charglt -p 3306:3306 mariadb:11.4
```

## Installation

1. Run [create_db.sql](ddl/create_db.sql). It creates the 'charglt' database, tables and views.
2. Run [create_procs.sql](ddl/create_procs.sql)
```
mariadb -h 127.0.0.1 -u root -p < ddl/create_db.sql
mariadb -h 127.0.0.1 -u root -p < ddl/create_procs.sql
```
3. Create 'X' users by running CreateChargingDemoData with:
```
127.0.0.1 100000 10 1000 root charglt
```
   ... which is hostname, usercount, transactions-per-ms, max initial credit, user, password

4. Then run ChargingDemoTransactions with:

```
127.0.0.1 100000 10 120 30 root charglt 4
```
   ... which is hostname, usercount, transactions-per-ms, duration seconds, query seconds, user, password, workercount

   (It exits with status 1 if it reaches less than 90% of the requested TPS.)

5. ...or the Key Value store demo (ChargingDemoKVStore) with:
```
127.0.0.1 100 1 60 15 100 50 root charglt 4
```
   ... which is hostname, usercount, transactions-per-ms, duration seconds, query seconds, JSON size, delta proportion (%), user, password, workercount

[remove_db.sql](ddl/remove_db.sql) drops everything again.

### Connection settings

These environment variables override the command line arguments:

| Variable      | Meaning                     |
|---------------|-----------------------------|
| `DB_HOST`     | hostname                    |
| `DB_PORT`     | port, defaults to 3306      |
| `DB_USER`     | user                        |
| `DB_PASSWORD` | password                    |

### Tests

`DDLTest` calls each stored procedure and checks its status codes. It needs the `charglt` schema and
connects to `127.0.0.1` as `root`/`charglt` unless the variables above are set:

```
DB_PORT=3306 mvn test
```

**`DDLTest` deletes every row in `user_table`, `user_usage_table` and `user_recent_transactions`**, so
reload users with `CreateChargingDemoData` after running it.

## Differences from mysql-charglt

* Uses MariaDB Connector/J (`org.mariadb.jdbc:mariadb-java-client`) and `jdbc:mariadb://` URLs.
* `UpsertUser` uses `ON DUPLICATE KEY UPDATE col = VALUES(col)`. MariaDB doesn't support MySQL 8's
  `INSERT ... AS alias` row alias syntax.
* In MariaDB, `JSON` is an alias for `LONGTEXT` with a `JSON_VALID` check constraint. JSON documents are
  stored as the text they were given, not in a binary format, so `JSON_SET` delta updates rewrite the whole
  value.
* The deadlock retry checks for error 1213 / SQLState 40001 as well as `SQLTransactionRollbackException`,
  so it doesn't depend on how the driver maps the error.

Everything else carries over from mysql-charglt:

* The procedures lock the user's row with `SELECT ... FOR UPDATE` before checking it, so two
  sessions can't both act on the same user at once.
* The procedures run at READ COMMITTED. Under the default REPEATABLE READ, gap locks from the range
  deletes deadlock sessions working on different users. Workers retry a call up to 3 times if it is picked
  as a deadlock victim, and log and count any other failure instead of dying.
* Requests are spread across workers by user id.
* `user_json_cardid` is a stored generated `BIGINT` column, extracted from
  `user_json_object.loyaltySchemeNumber` and indexed.
* MariaDB can't write to Kafka from SQL, so `SendToKafka` is a stub that does nothing and there is no
  `send_to_kafka.sql`. To stream transactions to Kafka, use change data capture (for example Debezium)
  on `user_recent_transactions`.

## TODO

* I have yet to implement [ShowCurrentAllocations__promBL](https://github.com/srmadscience/voltdb-charglt/blob/master/ddl/create_db.sql#L144), which is used for running totals.
* Sample results.

## Status

While this is fine to play with, it's not a fair representation of MariaDB at the moment.

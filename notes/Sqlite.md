Exit : `.exit`

Format output : `.mode line`
> mode should be one of: ascii box column csv html insert json line list markdown qbox quote table tabs tcl

See details about the current database : `.databases`

See all tables : `.tables`

See details about a table : `.schema <table_name>`

Convert timestamp to datetime : `SELECT datetime(available_at, 'unixepoch') FROM jobs;`

WAL mode :
- Turn on : `pragma journal_mode=wal;`
- Turn off : `pragma journal_mode=delete;`
- Dump the WAL into the database : `pragma wal_checkpoint(truncate);`

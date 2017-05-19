#  code structure

/client: HTTP client

/cmd: command binary

/coordinator: to be decided

/influxql: influxdb sql-like dsl processing

/models: implement objects used for all stack, like points and rows

/pkg: useful library

/services: some functionality defined in config

/tsdb: tsm store engine and store structure

# data structure

/wal wal file according to rp/db

/meta **cluster information**

/data tsm file according to rp/db 
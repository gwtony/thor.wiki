# Terminology

1. Architecture
![](https://github.com/gwtony/thor/blob/master/doc/thor_arch.jpg)

2. Schema
  * database: A collection of several measurements 
  * measurement: Same as sql table, indicates the topic of records, like "cpu", "mem" and etc.
  * time: timestamp of A record
  * tag: A key-value format, several records may have same tag, indicates the property of records, like "host=alice", "location=beijing" and etc. Also tag is indexed.
  * series: primary key of a record, measurement + tag = series.
  * fields: A key-value format, different records have different field, indicates the concrete value of records, like "cpu_idle=0.9", "mem_free=1024k", and etc.

3. Store Structure
* retention policy: describes how long InfluxDB keeps data (DURATION) and how many copies of those data are stored in the cluster (REPLICATION). The (SHARD DURATION) determines the time range covered by a shard group.
* shard group: A logical container. contains all shards with data for the time interval covered by it. organized by time.
* shard: A physical container. contains the actual encoded and compressed data, and is represented by a TSM file on disk.  Each shard contains a specific set of series. All points falling on a given series in a given shard group will be stored in the same shard (TSM file) on disk.

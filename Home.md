# Terminology

1. Architecture
![](https://github.com/gwtony/thor/blob/master/doc/thor_arch.jpg)

2. Schema
  * database: A collection of several measurements 
  * measurement: Same as sql table, indicates the topic of points, like "cpu", "mem" and etc.
  * point: a line of record
  * time: timestamp of A point
  * tag: A key-value format, several points may have same tag, indicates the property of point, like "host=alice", "location=beijing" and etc. Also tag is indexed.
  * series: primary key of a point, measurement + tag + retention policy (time policy) = series.
  * fields: A key-value format, different points have its own field, indicates the concrete value of points, like "cpu_idle=0.9", "mem_free=1024k", and etc.

3. Store Structure
![](https://github.com/gwtony/thor/blob/master/doc/structure.jpg)

* retention policy: describes how long InfluxDB keeps data (DURATION) and how many copies of those data are stored in the cluster (REPLICATION). The (SHARD DURATION) determines the time range covered by a shard group.

  Retention Policy’s DURATION | Shard Group Duration
  ----------------------------|---------------------
   < 2 days |	1 hour
   \>= 2 days and <= 6 months | 1 day
   \> 6 months | 7 days

* shard group: A logical container. contains all shards with data for the same time interval covered by it. organized by time. If (SHARD DURATION) is set to 1m, then shard group contains points within one month.
* shard: A physical container. contains the actual encoded and compressed data, is represented by a TSM file on disk.  Each shard contains a specific set of series. All points falling on a given series in a given shard group will be stored in the same shard (TSM file) on disk.

4. Compare with Hbase
![](https://github.com/gwtony/thor/blob/master/doc/draft.jpg)
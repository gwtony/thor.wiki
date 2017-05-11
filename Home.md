# Architecture
![](https://github.com/gwtony/thor/blob/master/doc/thor_arch.jpg)

# Terminology

* database: A collection of several measurements 
* measurement: Same as sql table, indicates the topic of records, like "cpu", "mem" and etc.
* time: timestamp of A record
* tag: A key-value format, several records may have same tag, indicates the property of records, like "host=alice", "location=beijing" and etc. Also tag is indexed.
* series: primary key of a record, measurement + tag = series.
* fields: A key-value format, different records have different field, indicates the concrete value of records, like "cpu_idle=0.9", "mem_free=1024k", and etc.
* shard group: 


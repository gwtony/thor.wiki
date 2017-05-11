# Table in Consul
* /thor/datanode/$ip
* /thor/metanode/$ip
* /thor/config/metanode {...}
* /thor/config/datanode {...}
* /thor/group/$groupkey {"series": $series, "timerange": {"begin": $time, "end": $time}, "nodes": [$ip, ... ]}
* /thor/series/$series {"measurement": "$measurement", "tag": $tag, "policy": $policy}
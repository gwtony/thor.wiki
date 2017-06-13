## Influxd start
* cmd/influxd/main.go:Run -> cmd/influxd/run/command.go:Run -> cmd/influxd/run/server.go:NewServer && cmd/influxd/run/server.go:Server.Open

* cmd/influxd/run/server.go:Server.Open start all service
```
    // Start profiling, if set.
    startProfile(s.CPUProfile, s.MemProfile)

    // Open shared TCP connection.
    ln, err := net.Listen("tcp", s.BindAddress)
    if err != nil {
        return fmt.Errorf("listen: %s", err)
    }
    s.Listener = ln

    // Multiplex listener.
    mux := tcp.NewMux()
    go mux.Serve(ln)

    // Append services.
    s.appendMonitorService()
    s.appendPrecreatorService(s.config.Precreator)
    s.appendSnapshotterService()
    s.appendAdminService(s.config.Admin)
    s.appendContinuousQueryService(s.config.ContinuousQuery)
    s.appendHTTPDService(s.config.HTTPD)
    s.appendRetentionPolicyService(s.config.Retention)
    for _, i := range s.config.GraphiteInputs {
        if err := s.appendGraphiteService(i); err != nil {
            return err
        }
    }
    for _, i := range s.config.CollectdInputs {
        s.appendCollectdService(i)
    }
    for _, i := range s.config.OpenTSDBInputs {
        if err := s.appendOpenTSDBService(i); err != nil {
            return err
        }
    }
    for _, i := range s.config.UDPInputs {
        s.appendUDPService(i)
    }
	
    s.Subscriber.MetaClient = s.MetaClient
    s.Subscriber.MetaClient = s.MetaClient
    s.PointsWriter.MetaClient = s.MetaClient
    s.Monitor.MetaClient = s.MetaClient

    s.SnapshotterService.Listener = mux.Listen(snapshotter.MuxHeader)

    // Configure logging for all services and clients.
    if s.config.Meta.LoggingEnabled {
        s.MetaClient.WithLogger(s.Logger)
    }
    s.TSDBStore.WithLogger(s.Logger)
    if s.config.Data.QueryLogEnabled {
        s.QueryExecutor.WithLogger(s.Logger)
    }
    s.PointsWriter.WithLogger(s.Logger)
    s.Subscriber.WithLogger(s.Logger)
    for _, svc := range s.Services {
        svc.WithLogger(s.Logger)
    }
    s.SnapshotterService.WithLogger(s.Logger)
    s.Monitor.WithLogger(s.Logger)

    // Open TSDB store.
    if err := s.TSDBStore.Open(); err != nil {
        return fmt.Errorf("open tsdb store: %s", err)
    }

    // Open the subcriber service
    if err := s.Subscriber.Open(); err != nil {
        return fmt.Errorf("open subscriber: %s", err)
    }

    // Open the points writer service
    if err := s.PointsWriter.Open(); err != nil {
        return fmt.Errorf("open points writer: %s", err)
    }

    for _, service := range s.Services {
        if err := service.Open(); err != nil {
            return fmt.Errorf("open service: %s", err)
        }
    }

    // Start the reporting service, if not disabled.
    if !s.reportingDisabled {
        go s.startServerReporting()
    }
```

* cmd/influxd/run/server.go:NewServer
```
    s := &Server{
        Logger: zap.New(
            ...
        ),

        MetaClient: meta.NewClient(c.Meta),
        ...
        httpAPIAddr: c.HTTPD.BindAddress,
        httpUseTLS:  c.HTTPD.HTTPSEnabled,
        tcpAddr:     bind,

        config: c,
    }
    s.Monitor = monitor.New(s, c.Monitor)
    ...

    if err := s.MetaClient.Open(); err != nil {
        return nil, err
    }

    s.TSDBStore = tsdb.NewStore(c.Data.Dir)
    ...
    s.Subscriber = subscriber.NewService(c.Subscriber)
    ...
    s.PointsWriter = coordinator.NewPointsWriter()
    s.PointsWriter.TSDBStore = s.TSDBStore
    ...
    s.QueryExecutor = influxql.NewQueryExecutor()
}
```
## Some core data struct
### PointsWriter
* All db read and write with points writer struct
```
PointsWriter -> Store |-> DatabaseIndex |-> Measurement -> field
                      |                 |-> Series -> tag
                      |-> Shard |-> database，retentionPolicy
                                |-> engine
```

```
type PointsWriter struct {
    mu           sync.RWMutex
    closing      chan struct{}
    WriteTimeout time.Duration
    Logger       zap.Logger

    Node *influxdb.Node

    MetaClient interface {
        Database(name string) (di *meta.DatabaseInfo)
        RetentionPolicy(database, policy string) (*meta.RetentionPolicyInfo, error)
        CreateShardGroup(database, policy string, timestamp time.Time) (*meta.ShardGroupInfo, error)
    }

    TSDBStore interface {
        CreateShard(database, retentionPolicy string, shardID uint64, enabled bool) error
        WriteToShard(shardID uint64, points []models.Point) error
    }

    Subscriber interface {
        Points() chan<- *WritePointsRequest
    }
    subPoints chan<- *WritePointsRequest

    stats *WriteStatistics
}


type Store struct {
    mu   sync.RWMutex
    path string

    databaseIndexes map[string]*DatabaseIndex

    // shards is a map of shard IDs to the associated Shard.
    shards map[uint64]*Shard //all shard in all rp in db

    EngineOptions EngineOptions
    baseLogger    zap.Logger
    Logger        zap.Logger

    closing chan struct{}
    wg      sync.WaitGroup
    opened  bool
}

type DatabaseIndex struct {
    // in memory metadata index, built on load and updated when new series come in
    mu           sync.RWMutex
    measurements map[string]*Measurement // measurement name to object and index
    series       map[string]*Series      // map series key to the Series object
    lastID       uint64                  // last used series ID. They're in memory only for this shard

    name string // name of the database represented by this index

    stats       *IndexStatistics
    defaultTags models.StatisticTags
}

// Shard represents a self-contained time series database. An inverted index of
// the measurement and tag data is kept along with the raw time series data.
// Data can be split across many shards. The query engine in TSDB is responsible
// for combining the output of many shards into a single query result.
type Shard struct {
    index   *DatabaseIndex
    path    string
    walPath string
    id      uint64

    database        string
    retentionPolicy string

    options EngineOptions

    mu      sync.RWMutex
    engine  Engine
    closing chan struct{}
    enabled bool

    // expvar-based stats.
    stats       *ShardStatistics
    defaultTags models.StatisticTags

    baseLogger zap.Logger
    logger     zap.Logger

    EnableOnOpen bool
}
```

* DatabaseIndex contains Series and Measurement
```
// Series belong to a Measurement and represent unique time series in a database.
type Series struct {
    mu          sync.RWMutex
    Key         string
    tags        models.Tags
    ID          uint64
    measurement *Measurement
    shardIDs    []uint64 // shards that have this series defined
}

type Measurement struct {
    mu         sync.RWMutex
    Name       string `json:"name,omitempty"`
    fieldNames map[string]struct{}

    // in-memory index fields
    seriesByID          map[uint64]*Series              // lookup table for series by their id
    seriesByTagKeyValue map[string]map[string]SeriesIDs // map from tag key to value to sorted set of series ids
    seriesIDs           SeriesIDs                       // sorted list of series IDs in this measurement
}
```

* shard->engine defines how to deal data, register tsm1 when init
```
// Engine represents a swappable storage engine for the shard.
type Engine interface {
    Open() error
    Close() error

    WithLogger(zap.Logger)
    LoadMetadataIndex(shardID uint64, index *DatabaseIndex) error

    Backup(w io.Writer, basePath string, since time.Time) error
    Restore(r io.Reader, basePath string) error

    CreateIterator(measurement string, opt influxql.IteratorOptions) (influxql.Iterator, error)
    WritePoints(points []models.Point) error
    ContainsSeries(keys []string) (map[string]bool, error)
    DeleteSeries(keys []string) error
    DeleteSeriesRange(keys []string, min, max int64) error
    DeleteMeasurement(name string, seriesKeys []string) error
    SeriesCount() (n int, err error)
    MeasurementFields(measurement string) *MeasurementFields
    CreateSnapshot() (string, error)
    SetEnabled(enabled bool)

    // Format will return the format for the engine
    Format() EngineFormat

    // Statistics will return statistics relevant to this engine.
    Statistics(tags map[string]string) []models.Statistic
    LastModified() time.Time

    io.WriterTo
}
```

* Each engine register itself to global map when init
```
var newEngineFuncs = make(map[string]NewEngineFunc)
tsdb/engine/tsm1/engine.go:init
    tsdb.RegisterEngine("tsm1", NewEngine)
```

### MetaClient

* MetaClient is in service/meta/client.go
* MetaClient is database cache meta struct, it is persisted with snapshot
MetaClient does not care how data store, but only manage to cache meta
* Any high level struct want to operate database needs to contain this two struct:
```
    MetaClient interface { ... }
    PointsWriter interface { ... }
```
* MetaClient struct
```
// Client is used to execute commands on and read data from
// a meta service cluster.
type Client struct {
    logger zap.Logger

    mu        sync.RWMutex
    closing   chan struct{}
    changed   chan struct{}
    cacheData *Data

    // Authentication cache.
    authCache map[string]authUser

    path string

    retentionAutoCreate bool
}
```
```
type Data struct {
    Term      uint64 // associated raft term
    Index     uint64 // associated raft index
    ClusterID uint64
    Databases []DatabaseInfo
    Users     []UserInfo

    // adminUserExists provides a constant time mechanism for determining
    // if there is at least one admin user.
    adminUserExists bool

    MaxShardGroupID uint64
    MaxShardID      uint64
}
```
```
type DatabaseInfo struct {
    Name                   string
    DefaultRetentionPolicy string
    RetentionPolicies      []RetentionPolicyInfo
    ContinuousQueries      []ContinuousQueryInfo
}
```
```
type RetentionPolicyInfo struct {
    Name               string
    ReplicaN           int
    Duration           time.Duration
    ShardGroupDuration time.Duration
    ShardGroups        []ShardGroupInfo
    Subscriptions      []SubscriptionInfo
}
```
```
type ShardGroupInfo struct {
    ID          uint64
    StartTime   time.Time
    EndTime     time.Time
    DeletedAt   time.Time
    Shards      []ShardInfo
    TruncatedAt time.Time
}
```
```
type ShardGroupInfo struct {
    ID          uint64
    StartTime   time.Time
    EndTime     time.Time
    DeletedAt   time.Time
    Shards      []ShardInfo
    TruncatedAt time.Time
}
```
```
type ShardInfo struct {
    ID     uint64
    Owners []ShardOwner
}
```
```
type ShardOwner struct {
    NodeID uint64
}
```
* Now ContinuousQueryInfo
```
type ContinuousQueryInfo struct {
    Name  string
    Query string
}
```
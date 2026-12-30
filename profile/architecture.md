# OpenRec deployment diagrams

[Project overview](README.md) · [Component contracts](https://github.com/open-rec/openrec/blob/master/docs/architecture.md)

Both modes expose the same item and user APIs. Run commands from the distribution
root after [checking out matching components](https://github.com/open-rec/openrec#quick-start).
The `deploy/` commands below apply to v0.2.7 and later. On an older tag,
follow its [deployment guide](https://github.com/open-rec/openrec/blob/master/docs/deployment.md).
Use one mode at a time on a host. Stop the old checkout before switching versions.

[Standalone](#standalone-architecture) · [Cluster](#cluster-architecture) · [Application replicas](#optional-application-replicas) · [Console tour](../docs/tour.md)

## Standalone architecture

Standalone mode is the smallest complete recommendation chain. It is intended for local
development, algorithm verification, and integration testing on one machine.

```mermaid
flowchart LR
    App["Web Demo · SDK"] -->|recommend · push| API
    subgraph Local["Standalone · one instance per service"]
      API["rec-server · 13579<br/>Item and user DAGs"]
      Console["rec-console · 8095<br/>Experiments and diagnostics"]
      Console -->|publish| API
      Console --- Meta[("SQLite<br/>Console metadata")]
      API --- State[("SQLite<br/>Runtime snapshots")]
    end
    API <-->|entities · behavior · filters| Redis[(Redis)]
    API -->|recall · Hot · New| ES[("Elasticsearch<br/>Published snapshots")]
    Source["Sample or application data"] --> Loader["Local algorithms<br/>and import"]
    Loader --> Redis
    Loader --> ES
    Monitor["Prometheus · Grafana"] -. metrics .-> API
    classDef app fill:#dcf1ff,stroke:#267a9a,color:#133452
    classDef state fill:#e2f5eb,stroke:#278565,color:#104532
    class API,Console app
    class Meta,State,Redis,ES state
```

- The server and console recover from separate SQLite volumes. The server warms both DAGs
  before admitting traffic. Diagnostic A/B observations live in memory until restart.
- `rec-server` writes pushed data directly to Redis.
- `rec-algorithm` local mode turns entity and event data into recall datasets. The loader imports
  source entities and behavior into Redis and recall datasets into Elasticsearch.
- Hot, New, i2i and embedding recall read Elasticsearch snapshots. An eligible new item
  enters New on the next snapshot refresh. Standalone has no Kafka consumer.
- Redis retains online entities, behavior, blacklist, and exposure-filter state.
- `rec-console` provides monitoring, entity diagnostics, A/B experiments and serving graph management. Recall-index
  management, data analysis, Airflow automation and ranking models remain visible but are
  disabled as cluster-only modules.
- Prometheus collects rec-server metrics and Grafana provides the dashboard embedded by rec-console.
- Ranking runs in bypass mode; `rank-engine` is not required.
- Kafka, distributed processing, and Airflow are not required.

Start the standalone deployment.

```shell
./deploy/start.sh standalone
```

Open the [demo](http://127.0.0.1:12345) and [console](http://127.0.0.1:8095) on the host.
Check [recommendation readiness](http://127.0.0.1:13579/ready) before sending traffic.
Use `./deploy/stop.sh standalone --with-storage` to stop the applications and
infrastructure while keeping the volumes. [Standalone data path](https://github.com/open-rec/openrec/blob/master/docs/architecture.md#standalone-data-path)

## Serving graphs in both modes

The console reads the [component catalog](https://github.com/open-rec/rec-console/blob/master/docs/api.md)
from rec-server. A graph can use the same retrieval component several times with
different tables, limits and channel names. Port contracts restrict dependencies.
The server validates the graph before publication and warms it before use.
Item and user recommendations have separate graphs and version histories.

An [online experiment](https://github.com/open-rec/openrec/blob/master/docs/online-experiments.md)
pins published item graphs for eligible For you traffic. A demo preview runs a chosen
group without changing traffic assignment or writing feedback.

## Cluster architecture

Cluster adds two paths to the online graph. Streaming jobs apply incoming changes to
serving data. Scheduled Spark jobs read history to build new indexes and models.

```mermaid
flowchart TB
    Client["Web Demo · SDK"] -->|recommend · push| API["rec-server · 13579<br/>Local serving DAGs"]
    Console["rec-console · 8095<br/>Releases and experiments"] -->|publish| API
    Console --- PG[("PostgreSQL<br/>Control metadata and runtime revisions")]
    API -. synchronize .-> PG
    API -->|score| Rank["rank-engine · 8123"]
    Rank -. model revisions .-> PG
    Rank --> Models[("Model artifacts<br/>and feature files")]
    Console -->|activate| Rank
    API -->|retrieve| ES[("Elasticsearch<br/>Aliases and live New index")]
    API -->|entities · filters| Redis[(Redis)]
    Rank -->|features| Redis
    API -->|mutations| Kafka[(Kafka)]
    API --> Outbox[("Local SQLite<br/>Experiment outbox")]
    Outbox -->|decisions · outcomes| Kafka
    Kafka --> Stream["data-processor<br/>Spark streaming or Flink"]
    Stream -->|features| Redis
    Stream -->|item changes| ES
    Stream --> History[("Hive · HDFS · HBase<br/>History and experiment facts")]
    History --> Jobs["Spark jobs<br/>Recall · training · attribution"]
    Scheduler["Airflow · algorithm runner"] -->|scheduled jobs| Jobs
    Jobs -->|staging| ES
    Jobs -->|artifacts| Models
    Console -->|switch alias| ES
    classDef app fill:#dcf1ff,stroke:#267a9a,color:#133452
    classDef state fill:#e2f5eb,stroke:#278565,color:#104532
    classDef job fill:#fff2d6,stroke:#bb8234,color:#6b4616
    class API,Console,Rank app
    class PG,Models,Redis,ES,Kafka,Outbox,History state
    class Stream,Jobs,Scheduler job
```

The default Cluster starts one instance of each application. A dedicated PostgreSQL
database stores graph and model revisions, publication history and experiment definitions.
The [catalog and publication APIs](https://github.com/open-rec/rec-console/blob/master/docs/api.md)
expose version history and pending operations.
The serving path reads a verified local snapshot. Database polling and publication
run outside the recommendation request. Each server persists pending experiment
facts on its own volume before delivery to Kafka.

The following sequence shows how a new index becomes active while requests continue to use the same alias.

```mermaid
sequenceDiagram
    participant A as Airflow
    participant R as rec-algorithm runner
    participant S as Spark recall job
    participant C as rec-console
    participant E as Elasticsearch
    participant O as rec-server

    A->>R: Submit daily hot, new, or i2i job
    R->>S: spark-submit with business date and revision
    S->>C: Prepare versioned staging index
    C->>E: Create mapping and physical index
    S->>E: Bulk-write recall documents
    S->>C: Activate with expected document count
    C->>E: Refresh and validate count
    C->>E: Atomically switch active alias
    O->>E: Continue querying the stable active alias
    C->>E: Retain active and rollback versions
```

- The Spark or Flink data-processor consumes Kafka mutations and updates Redis, HBase
  and Hive/HDFS partitions. It also projects live item changes into Elasticsearch.
  New merges the published snapshot and live changes, honoring deletions and expiry.
  Rolling back the snapshot leaves the live index in place.
- Airflow owns bootstrap, recall, rank-training, and rollback orchestration without managing Docker
  containers. The rec-algorithm runner turns those requests into Spark submissions.
  The DAGs and [Airflow controls](https://github.com/open-rec/rec-console/blob/master/docs/airflow.md) share a workflow catalog.
  The console keeps independent publication histories for daily item and user recall.
- Spark reads cumulative Hive partitions for hot/new/i2i recall, rank training and evaluation, and
  on-demand business analytics.
- `rec-console` manages Airflow, recall-index releases, model activation and rollback, A/B experiments and serving graphs,
  entity diagnostics, analytics, and the embedded monitoring dashboard.
- [rank-engine](https://github.com/open-rec/rank-engine) scores candidate items or users.
  It starts from configured defaults and synchronizes active model revisions through PostgreSQL.
  Replicas also need access to the matching artifacts and feature files.
- Prometheus scrapes service metrics. The embedded Grafana dashboard refreshes every
  10 seconds over HTTP. See the [monitoring guide](https://github.com/open-rec/rec-console/blob/master/docs/monitoring.md).
- The default recall retention policy keeps the active version plus one rollback version.

### Optional application replicas

```mermaid
flowchart LR
    Client["Demo · SDK · operators"] --> Gateway
    Tasks["Airflow · algorithm runner"] --> Gateway
    Gateway["HAProxy<br/>openrec-gateway"] -->|13579| Serving
    Gateway -->|8095| Control
    Gateway -->|8123| Inference
    subgraph Serving["Recommendation"]
      S1["rec-server"] --- O1[("Outbox 1")]
      S2["rec-server-peer"] --- O2[("Outbox 2")]
    end
    subgraph Control["Management"]
      C1["rec-console"]
      C2["rec-console-peer"]
    end
    subgraph Inference["Ranking"]
      R1["rank-engine"]
      R2["rank-engine-peer"]
    end
    Control -->|metadata · locks| PG[("PostgreSQL")]
    Serving -. revisions .-> PG
    O1 --> K[(Kafka)]
    O2 --> K
    Inference -. model revisions .-> PG
    Inference --> M[("Model artifacts<br/>and feature files")]
    classDef app fill:#dcf1ff,stroke:#267a9a,color:#133452
    classDef state fill:#e2f5eb,stroke:#278565,color:#104532
    class S1,S2,C1,C2,R1,R2 app
    class O1,O2,K,PG,M state
```

The three ports stay unchanged. The gateway checks recommendation readiness on
`/ready`, keeps runtime operations on a primary with a backup via `/ready/runtime`,
and balances scoring across healthy rank engines. Console and server calls to other
replicated services also use the gateway. Each server replays its own outbox.
Prometheus scrapes each server and ranker directly so one healthy replica cannot
hide a failed peer. The example uses one Docker host, one ingress and one
application database. Infrastructure redundancy remains a deployment decision.

To enable this topology, run `OPENREC_HA=true ./deploy/start.sh cluster` on a fresh deployment.
See the [recovery guide](https://github.com/open-rec/openrec/blob/master/docs/reliability.md).

## Run the default Cluster

Start the services and run the startup checks.

```shell
./deploy/start.sh cluster
```

The following ports are published on the host.

| Service | Endpoint |
|---|---|
| Web Demo | `http://<host>:12345` |
| rec-server | `http://<host>:13579` |
| rank-engine | `http://<host>:8123` |
| rec-console | `http://<host>:8095` |
| Airflow | `http://<host>:8091` |
| Spark | `http://<host>:8083` |
| Flink | `http://<host>:8087` |

Run `./deploy/stop.sh cluster` to stop the applications and infrastructure while
retaining the volumes. Add `--keep-platform` to keep the infrastructure running.
[Cluster data and control paths](https://github.com/open-rec/openrec/blob/master/docs/architecture.md#cluster-data-and-control-paths) · [Deployment guide](https://github.com/open-rec/openrec/blob/master/docs/deployment.md)

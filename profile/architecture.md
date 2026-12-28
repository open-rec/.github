# OpenRec deployment diagrams

[Project overview](README.md) · [Component contracts](https://github.com/open-rec/openrec/blob/master/docs/architecture.md)

The diagrams follow a request from the client through the serving graph and show how data reaches
each store. Run the commands from the workspace directory that contains the `openrec/` checkout.
Use a separate environment for each mode.

## Standalone architecture

Standalone mode is the smallest complete recommendation chain. It is intended for local
development, algorithm verification, and integration testing on one machine.

```mermaid
flowchart LR
    User[User or application] --> Web[Web Demo or SDK]
    Web --> API[rec-server<br/>standalone profile]

    subgraph Storage[bigdata-platform standalone]
        Redis[(Redis<br/>entities · events · exposure filters)]
        ES[(Elasticsearch<br/>recall and vector indexes)]
        Prometheus[(Prometheus)]
        Grafana[Grafana]
    end

    Operator[Operator] --> Console[rec-console<br/>standalone mode]

    API <-->|entities · behavior · filters| Redis
    API -->|recall · vector queries| ES
    API -->|recommendations| Web
    Prometheus -->|scrape API metrics| API
    Grafana -->|query metrics| Prometheus
    Source[Entity and event data] --> Algorithm[rec-algorithm<br/>local mode]
    Source -->|online entities and behavior| Redis
    Algorithm --> Dataset[Recall datasets]
    Dataset --> ES

    Console -->|entity diagnostics · A/B experiments and serving graphs| API
    Console -->|embedded monitoring dashboard| Grafana
```

- `rec-server` writes pushed data directly to Redis.
- `rec-algorithm` local mode turns entity and event data into recall datasets. The loader imports
  source entities and behavior into Redis and recall datasets into Elasticsearch.
- Hot, New, i2i and embedding recall read Elasticsearch snapshots. An eligible new item
  enters New on the next snapshot refresh. Standalone has no Kafka consumer.
- Redis retains online entities, behavior, blacklist, and exposure-filter state.
- `rec-console` provides monitoring, entity diagnostics, and A/B experiments and serving graphs management. Recall-index
  management, data analysis, Airflow automation and Rank Model remain visible but are
  disabled as cluster-only modules.
- Prometheus collects rec-server metrics and Grafana provides the dashboard embedded by rec-console.
- Ranking runs in bypass mode; `rank-engine` is not required.
- Kafka, distributed processing, and Airflow are not required.

The internal recall, filtering, combination, and operation flow is defined by the configurable
serving DAG in [rec-server](https://github.com/open-rec/rec-server) and is intentionally omitted
from this deployment-level diagram.

Start the standalone deployment.

```shell
./openrec/standalone/start.sh
```

See the [standalone guide](https://github.com/open-rec/openrec/tree/master/standalone) for
prerequisites, endpoints, smoke verification, and troubleshooting.

## Cluster architecture

Cluster mode is the composition root for the complete recommendation lifecycle. It combines
online serving, real-time ingestion, distributed offline computation, scheduled publishing, model
inference, observability, analytics, and control-plane operations.

```mermaid
flowchart TB
    Client[User · Web Demo · SDK] --> RecServer[rec-server<br/>cluster profile]
    Operator[Operator] --> Console[rec-console<br/>cluster mode]

    subgraph Online[Online recommendation path]
        direction TB
        RecallDAG[Serving DAG<br/>recall · filter · combine]
        RecallDAG --> Rank[rank-engine<br/>model inference]
        Rank --> Response[Ranked response]
    end

    subgraph Streaming[Real-time ingestion and feature path]
        direction TB
        Kafka[(Kafka)]
        Kafka --> Processor[Spark or Flink data-processor]
    end

    subgraph Storage[Serving and analytical storage]
        direction TB
        Redis[(Redis<br/>features · behavior · filters)]
        HBase[(HBase<br/>raw entity archive)]
        Hive[(Hive on HDFS<br/>entities, events and experiment history)]
        ES[(Elasticsearch<br/>versioned recall indexes)]
        Models[(Versioned model artifacts)]
    end

    subgraph Offline[Scheduled and on-demand computation]
        direction TB
        Airflow[Airflow<br/>bootstrap · recall · rank DAGs]
        Runner[rec-algorithm runner]
        Spark[Spark cluster<br/>recall · rank · analytics jobs]
        Airflow -->|submit jobs| Runner
        Runner -->|spark-submit| Spark
    end

    subgraph Observability[Observability]
        direction LR
        Prometheus[(Prometheus)]
        Grafana[Grafana]
        Grafana -->|query metrics| Prometheus
    end

    RecServer -->|recommend request| RecallDAG
    Response --> Client
    RecServer -->|push API| Kafka

    RecallDAG -->|online state| Redis
    RecallDAG -->|active aliases and live New updates| ES
    Processor -->|serving projection| Redis
    Processor -->|live New updates| ES
    Processor -->|unaltered entities| HBase
    Processor -->|daily partitions| Hive

    Hive <-->|cumulative training and analysis data| Spark
    Spark -->|bulk-write staging index| ES
    Spark -->|train · evaluate · retain| Models
    Console -->|create · validate · switch · retain · rollback| ES
    Console <-->|DAG control · config · run state| Airflow
    Console -->|business analytics| Runner
    Console -->|entity diagnostics · board previews · A/B experiments and serving graphs| RecServer
    Console -->|activate · rollback model| Rank
    Models -->|load active version| Rank

    Prometheus -->|scrape API metrics| RecServer
    Console -->|embedded dashboard| Grafana
```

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
  The DAGs and console share a [workflow catalog](https://github.com/open-rec/openrec/blob/master/cluster/airflow/README.md#workflow-catalog).
  The console keeps independent publication histories for daily item and user recall.
- Spark reads cumulative Hive partitions for hot/new/i2i recall, rank training and evaluation, and
  on-demand business analytics.
- `rec-console` manages Airflow, recall-index releases, model activation and rollback, A/B experiments and serving graphs,
  entity diagnostics, analytics, and the embedded monitoring dashboard.
- `rank-engine` loads only evaluated model artifacts activated through rec-console.
- Prometheus collects rec-server API metrics and Grafana supplies the console monitoring dashboard.
- The default recall retention policy keeps the active version plus one rollback version.

Start the cluster and run its startup checks.

```shell
./openrec/cluster/start.sh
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

See the [cluster guide](https://github.com/open-rec/openrec/tree/master/cluster) for the
full startup sequence, service ownership, DAG behavior, and troubleshooting.

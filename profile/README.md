# OpenRec

**Build a recommender system you can inspect, from a user's first click to the next ranked list.**

OpenRec serves item and user recommendations through one HTTP API. Run a movie demo on a
single machine, inspect how the serving graph selects candidates, then add streaming updates,
scheduled retrieval jobs and model scoring as your deployment grows.

[Quick start](https://github.com/open-rec/openrec#quick-start) · [Releases](https://github.com/open-rec/openrec/releases) · [Discussions](https://github.com/orgs/open-rec/discussions) · [简体中文](https://github.com/open-rec/.github/blob/master/profile/README.zh-CN.md)

## Try it on one machine

Start with an empty directory on a development host. You need Git, Bash, Docker with Compose,
JDK 21, Maven 3.9+, Python 3, curl and rsync. The default demo runs on CPU.

```bash
git clone --branch v0.2.2 --depth 1 https://github.com/open-rec/openrec.git openrec-workspace/openrec
cd openrec-workspace/openrec
./scripts/release/checkout-components.sh
./standalone/start.sh
```

The checkout script fetches the matching component revisions. Startup loads 10,000 users,
10,000 items and 143,488 events, then checks a real recommendation before launching the demo.

Open [Web Demo](http://127.0.0.1:12345), select a user, open a movie and refresh the recommendation
list. In the [console](http://127.0.0.1:8095), follow the same request path through the serving
graph. Look for candidates retrieved from click history, popular items and text search.

![OpenRec Web Demo with movie recommendations and feedback controls](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/rec_web_demo.png)

## Choose a deployment

| | [Standalone](https://github.com/open-rec/openrec/tree/master/standalone) | [Cluster](https://github.com/open-rec/openrec/tree/master/cluster) |
|---|---|---|
| Try this first | Send feedback and inspect the next request | Publish a new retrieval index or roll back a model |
| Feedback | Direct writes to Redis | Kafka and streaming jobs update Redis and retain history |
| Retrieval | Load local tables into Elasticsearch | Airflow schedules Spark jobs and the console switches active indexes |
| Ranking | Model scoring bypassed by default | Serve LR, FM or LightGBM models through rank-engine |
| Operations | Graph editor, entity lookup and monitoring | Adds workflow, analytics, index and model management |

Both modes use the same application API. Use the Compose cluster as an integration environment.
Keep sample credentials and development ports on a trusted network.

[Deployment diagrams](https://github.com/open-rec/.github/blob/master/profile/architecture.md) ·
[API and SDKs](https://github.com/open-rec/sdk#api-mapping) ·
[v0.2.2 validation results](https://github.com/open-rec/openrec/blob/v0.2.2/release/VALIDATION.md)

<details>
<summary><strong>Explore the console in five screenshots</strong></summary>

### Edit the serving graph

Inspect parallel retrieval paths, adjust filters, and see where the ranking service enters the graph.

![Serving graph editor with node configuration](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/ab_console.png)

| Manage retrieval indexes | Schedule offline jobs |
|---|---|
| ![Recall indexes with active and rollback versions](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/recall_console.png) | ![Airflow DAG configuration and task dependencies](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/offline_console.png) |
| **Train and publish models** | **Monitor recommendation traffic** |
| ![Model evaluation and publication controls](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/rank_console.png) | ![Grafana request rate and latency dashboards](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/monitor_console.png) |

</details>

## Benchmarks and regression tests in v0.2.2

The [benchmark report](https://github.com/open-rec/openrec/blob/v0.2.2/benchmark/results/v0.2.2/README.md)
compares v0.2.1 with v0.2.2 development builds on a shared host. Valid throughput
rose from 265.52 to 419.12 requests/s at 24 Standalone clients and from 129.30 to
265.91 at 16 Cluster clients. Compare within each mode because Cluster adds online
model scoring. The report includes failures at high concurrency and repeat runs.

Use [Benchmark](https://github.com/open-rec/openrec/tree/v0.2.2/benchmark) to find
the throughput limit on a disposable deployment or [Autotest](https://github.com/open-rec/openrec/tree/v0.2.2/autotest)
to check API and lifecycle behavior. Before first startup, optionally run
`python3 model/bundle.py download` after component checkout to use the sample CPU models.

## Find the code

| I want to… | Start here |
|---|---|
| Install OpenRec or reproduce a release | [openrec](https://github.com/open-rec/openrec) · [bigdata-platform](https://github.com/open-rec/bigdata-platform) |
| Integrate an application | [Java, Go and Python SDKs](https://github.com/open-rec/sdk) · [HTTP API](https://github.com/open-rec/rec-server#api) |
| Change candidate retrieval, filtering or scoring | [rec-server](https://github.com/open-rec/rec-server) · [rank-engine](https://github.com/open-rec/rank-engine) |
| Build features and train models | [data-processor](https://github.com/open-rec/data-processor) · [rec-algorithm](https://github.com/open-rec/rec-algorithm) · [model](https://github.com/open-rec/openrec/tree/v0.2.2/model) |
| Operate the system | [rec-console](https://github.com/open-rec/rec-console) |
| Reproduce offline research | [experiments](https://github.com/open-rec/experiments) |

## Join the community

[Introduce your project](https://github.com/orgs/open-rec/discussions/13), [ask a question](https://github.com/open-rec/openrec/discussions/categories/q-a),
[propose an idea](https://github.com/open-rec/openrec/discussions/categories/ideas) or
[share a demo](https://github.com/open-rec/openrec/discussions/categories/show-and-tell).
English and Chinese are welcome.

[Report a bug](https://github.com/open-rec/.github/blob/master/SUPPORT.md) ·
[Contribute](https://github.com/open-rec/.github/blob/master/CONTRIBUTING.md) ·
[Code of conduct](https://github.com/open-rec/.github/blob/master/CODE_OF_CONDUCT.md) ·
[Security](https://github.com/open-rec/.github/blob/master/SECURITY.md) ·
[Apache 2.0](https://github.com/open-rec/openrec/blob/master/LICENSE)

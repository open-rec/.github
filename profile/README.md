# OpenRec

**Build a recommender system you can inspect, from a user's first click to the next ranked list.**

OpenRec serves item and user recommendations through one HTTP API. Run a movie demo on a
single machine, inspect how the serving graph selects candidates, then add streaming updates,
scheduled retrieval jobs and model scoring as your deployment grows.

[Quick start](https://github.com/open-rec/openrec#quick-start) · [Releases](https://github.com/open-rec/openrec/releases) · [Discussions](https://github.com/orgs/open-rec/discussions) · [简体中文](https://github.com/open-rec/.github/blob/master/profile/README.zh-CN.md)

## Try it on one machine

Start with an empty directory on a development host. You need Git, Bash, Docker with Compose,
JDK 21, Maven 3.9+, Python 3, curl and rsync. The default demo runs on CPU.

<!-- openrec:release -->
```bash
git clone --branch v0.2.6 --depth 1 https://github.com/open-rec/openrec.git openrec-workspace/openrec
cd openrec-workspace/openrec
./scripts/release/checkout-components.sh
./standalone/start.sh
```

**[v0.2.6](https://github.com/open-rec/openrec/releases/tag/v0.2.6)** · [Validation](https://github.com/open-rec/openrec/blob/v0.2.6/release/VALIDATION.md)

Restore serving graphs and A/B experiments after a restart. Cluster can run two replicas of each application and replay pending experiment records when Kafka recovers.
<!-- /openrec:release -->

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

[Architecture](https://github.com/open-rec/.github/blob/master/profile/architecture.md) · [Console tour and studies](https://github.com/open-rec/.github/blob/master/docs/tour.md) · [Community](https://github.com/open-rec/.github#openrec-community)

## Find the code

| I want to… | Start here |
|---|---|
| Install OpenRec or reproduce a release | [openrec](https://github.com/open-rec/openrec) · [bigdata-platform](https://github.com/open-rec/bigdata-platform) |
| Integrate an application | [Java, Go and Python SDKs](https://github.com/open-rec/sdk) · [HTTP API](https://github.com/open-rec/rec-server#api) |
| Change candidate retrieval, filtering or scoring | [rec-server](https://github.com/open-rec/rec-server) · [rank-engine](https://github.com/open-rec/rank-engine) |
| Build features and train models | [data-processor](https://github.com/open-rec/data-processor) · [rec-algorithm](https://github.com/open-rec/rec-algorithm) · [model](https://github.com/open-rec/openrec/tree/master/model) |
| Operate the system | [rec-console](https://github.com/open-rec/rec-console) |
| Reproduce offline research | [experiments](https://github.com/open-rec/experiments) |

[Ask a question](https://github.com/open-rec/openrec/discussions/categories/q-a) · [Show your project](https://github.com/orgs/open-rec/discussions/13) · [Report a bug](https://github.com/open-rec/.github/blob/master/SUPPORT.md) · [Contribute](https://github.com/open-rec/.github/blob/master/CONTRIBUTING.md) · [Security](https://github.com/open-rec/.github/blob/master/SECURITY.md)

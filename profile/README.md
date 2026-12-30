# OpenRec

OpenRec is an open-source recommender system for **items and users**. Inspect the
channels that retrieved a card, change the serving graph in the console, then
measure how the new strategy affects clicks in an online A/B experiment.

[Quick start](https://github.com/open-rec/openrec#quick-start) · [Product tour](../docs/tour.md) · [Architecture](architecture.md) · [Discussions](https://github.com/orgs/open-rec/discussions) · [简体中文](README.zh-CN.md)

<p align="center">
  <a href="images/demo_en.png"><img width="75%" src="images/demo_en.png" alt="Desktop Web Demo with feedback counts, retrieval channels and item cards"></a>
  <a href="images/mobile_en.png"><img width="23%" src="images/mobile_en.png" alt="Mobile Web Demo with recommendation, activity and settings tabs"></a>
</p>

[Web Demo](https://github.com/open-rec/openrec/tree/master/web) · **v0.2.8** · [Watch a recommendation](images/web-demo.gif) · [Inspect two retrieval nodes](images/serving-graph.gif)

The demo and console follow your browser language. Switch between English and Simplified Chinese at any time. The new workspace includes the sample model and prebuilt Java applications for both deployment modes.

## Run the stable release

Use an empty directory on Linux x86-64 with Docker Engine, Compose v2.20+,
Bash, Python 3.10+, curl, GNU coreutils, tar and gzip. Check the
[host requirements](https://github.com/open-rec/openrec/blob/v0.2.8/docs/workspace.md)
before starting. Docker builds OpenRec services from the included sources
and downloads base images and dependencies on first use.

<!-- openrec:release -->
```bash
name=openrec-workspace-0.2.8
base=https://github.com/open-rec/openrec/releases/download/v0.2.8
curl -fLO "$base/$name.tar.gz" &&
  curl -fLO "$base/$name.sha256" &&
  sha256sum --check "$name.sha256" &&
  tar -xzf "$name.tar.gz" &&
  cd "$name" &&
  ./start.sh standalone
```

**[v0.2.8](https://github.com/open-rec/openrec/releases/tag/v0.2.8)** · [Validation](https://github.com/open-rec/openrec/blob/v0.2.8/release/VALIDATION.md)

Try Standalone or Cluster from one workspace with prebuilt applications and a sample model. Check the host before startup and explore the Web Demo and console in English or Simplified Chinese.
<!-- /openrec:release -->

On the host running OpenRec, open the [demo](http://127.0.0.1:12345) and try `user_0` in `scene_0`. Compare **For you**,
**Popular** and **New arrivals**. Open the [console](http://127.0.0.1:8095) to inspect the
user's events, or [send a request](https://github.com/open-rec/openrec/blob/master/docs/first-request.md) from your application.
On a phone, use the host's address on the same trusted network in place of
`127.0.0.1`. Keep the console private. [Stop the demo and keep your data](https://github.com/open-rec/openrec/blob/master/docs/first-request.md#stop-the-demo).

## Choose a deployment

Start with **Standalone** to test an API or inspect a list on one machine.
Choose **Cluster** for streaming features, training and online scoring.
Both modes use the [same API](https://github.com/open-rec/rec-server/blob/master/docs/api.md).
Stop Standalone with `./stop.sh standalone --with-storage` before starting Cluster.

| | [Standalone](architecture.md#standalone-architecture) | [Cluster](architecture.md#cluster-architecture) |
|---|---|---|
| Start from the extracted workspace | `./start.sh standalone` | `./start.sh cluster` |
| Feedback and retrieval | Direct Redis writes and Elasticsearch snapshots | Kafka, streaming features, scheduled snapshots and live updates for New arrivals |
| Ranking | Bypassed by default | Score items or users with LR, FM or LightGBM |
| Experiments | Edit graphs and check routing with in-memory reports | Attribute feedback from recorded events and compare experiment revisions |
| Operations | SQLite state, entity lookup and monitoring | Shared PostgreSQL metadata, Airflow, index and model rollback, optional application replicas |

[Deployment guide](https://github.com/open-rec/openrec/blob/master/docs/deployment.md#deployment-modes) · [Availability and recovery](https://github.com/open-rec/openrec/blob/master/docs/reliability.md)

## Explore the code

| Goal | Start here |
|---|---|
| Deploy the system or start individual services | [OpenRec distribution](https://github.com/open-rec/openrec) · [Infrastructure](https://github.com/open-rec/bigdata-platform) |
| Integrate an application | [Java, Go and Python SDKs](https://github.com/open-rec/sdk) · [HTTP API](https://github.com/open-rec/rec-server/blob/master/docs/api.md) |
| Reuse retrieval nodes and compare two strategies | [Serving graphs](https://github.com/open-rec/rec-server/blob/master/docs/graphs.md) · [A/B console](https://github.com/open-rec/rec-console/blob/master/docs/experiments.md) |
| Build features, train models and score candidates | [Streaming](https://github.com/open-rec/data-processor) · [Algorithms and Spark jobs](https://github.com/open-rec/rec-algorithm) · [Feature catalog and models](https://github.com/open-rec/openrec/tree/master/model) · [Rank engine](https://github.com/open-rec/rank-engine) |
| Reproduce a study or test an end-to-end change | [Experiments](https://github.com/open-rec/experiments) · [Evaluation](https://github.com/open-rec/openrec/tree/master/evaluation) · [Benchmark](https://github.com/open-rec/openrec/tree/master/benchmark) · [Autotest](https://github.com/open-rec/openrec/tree/master/autotest) |

[Ask a question](https://github.com/open-rec/openrec/discussions/categories/q-a) · [Show your project](https://github.com/orgs/open-rec/discussions/13) · [Report a bug](https://github.com/open-rec/.github/blob/master/SUPPORT.md) · [Contribute](https://github.com/open-rec/.github/blob/master/CONTRIBUTING.md) · [Security](https://github.com/open-rec/.github/blob/master/SECURITY.md) · [Apache 2.0](https://github.com/open-rec/openrec/blob/master/LICENSE)

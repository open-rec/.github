# Explore OpenRec

[Organization homepage](../profile/README.md) · [中文导览](tour.zh-CN.md)

The example imports 10,000 users, 10,000 items and 143,488 events. These screenshots show an earlier console version.

## Edit the serving graph

Inspect parallel retrieval paths, adjust filters, and see where the ranking service enters the graph.

![Serving graph editor with node configuration](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/ab_console.png)

| Manage retrieval indexes | Schedule offline jobs |
|---|---|
| ![Recall indexes with active and rollback versions](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/recall_console.png) | ![Airflow DAG configuration and task dependencies](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/offline_console.png) |
| **Train and publish models** | **Monitor recommendation traffic** |
| ![Model evaluation and publication controls](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/rank_console.png) | ![Grafana request rate and latency dashboards](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/monitor_console.png) |

## Evaluate the complete recommendation in v0.2.3

[Evaluation](https://github.com/open-rec/openrec/tree/master/evaluation) replays
KuaiRand-1K and EB-NeRD through the serving graph. Compare For you, Popular and
New arrivals using held-out clicks, coverage and diversity. The
[ranking study](https://github.com/open-rec/openrec/blob/v0.2.3/evaluation/results/v0.2.3-dev/strategies/README.md)
shows how changing the model, retrieval mix and final list changes the trade-off.

Both deployments read Popular and New arrivals from Elasticsearch snapshots.
Cluster also projects live item changes into New arrivals. Standalone needs no Kafka.

The [performance report](https://github.com/open-rec/openrec/blob/v0.2.3/benchmark/results/v0.2.3/README.md)
compares v0.2.2 with v0.2.3 development builds at the same load. With 24 clients
and 20 blocking threads, valid throughput rose 3.2% in Standalone and 5.4% in
Cluster. Compare within each mode because Cluster adds online scoring. See the
[burst retest](https://github.com/open-rec/openrec/blob/v0.2.3/benchmark/results/v0.2.3/burst/stability/README.md)
for startup costs, tail latency and results after the warmup fixes.

Use [Benchmark](https://github.com/open-rec/openrec/tree/master/benchmark) to find
the throughput limit on a disposable deployment or [Autotest](https://github.com/open-rec/openrec/tree/master/autotest)
to check API and lifecycle behavior. Before first startup, optionally run
`python3 model/bundle.py download` after component checkout to use the sample CPU models.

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

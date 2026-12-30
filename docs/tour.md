# Follow one recommendation through OpenRec

[Home](../profile/README.md) · [中文导览](tour.zh-CN.md) · [Run the sample](https://github.com/open-rec/openrec#quick-start) · [Deployment diagrams](../profile/architecture.md)

The sample has 10,000 users, 10,000 items and 143,488 events. The screenshots show
v0.2.7 with sample data. The English demo and graph recordings show v0.2.8. Try the first three steps in Standalone.
Use Cluster for scheduled jobs, online scoring and reports built from event history.

## 1. Find out why a card appeared

In the [Web Demo](http://127.0.0.1:12345), select `user_0` and `scene_0`.
On **For you**, open **Why this item?** to see the retrieval channels and any
ranking score. Open the item, explore related results and go back. The original
list and scroll position are restored. On a phone, use **Settings** to change the
user and **Activity** to inspect feedback.

In [rec-console](http://127.0.0.1:8095), open **Entity lookup** to look up the same user,
item or recent event. [Demo controls](https://github.com/open-rec/openrec/tree/master/web) · [Entity lookup](https://github.com/open-rec/rec-console/blob/master/docs/diagnostics.md)

![Open a recommendation explanation, view related items and compare feeds](../profile/images/web-demo.gif)

## 2. Try a second retrieval strategy

Open **Online A/B tests → Runtimes → Item recommendations**. The default graph already uses the
same item-to-item component twice. Select `item_cf_i2i` and `content_i2i` in turn
to compare their tables.

![Item graph with two instances of the item-to-item component and the selected node's settings](../profile/images/serving-graph.gif)

Create a separate Runtime from the default graph. Copy `content_i2i`, give the
copy a unique node and channel name, and lower its candidate limit. Keep the
existing table for this exercise. The editor offers compatible connections.
Validate the draft on rec-server, publish it and enable the Runtime.
[Graph editing guide](https://github.com/open-rec/rec-console/blob/master/docs/experiments.md)

## 3. Check routing and attribution

- In **Experiments**, start with the same Runtime in both groups for an A/A check.
  Preview assignments in **Routing and traffic**. Random assignment applies to eligible
  **For you** item requests. Popular, New arrivals and user recommendations stay outside the test.
- Keep **Live routing** selected in the demo. Let a card remain at least half visible
  for a second, then click it. Selecting an explicit `ab_id` and group is a
  read-only preview that leaves assignment, exposure and feedback unchanged.
- Open **Results** and compute the report. Compare the share of assigned users
  who clicked their first list, then inspect missing events, sample balance and P99.
  Standalone keeps diagnostic observations in memory. In Cluster, allow time for
  the decision and feedback streams to reach Hive.
- Pause the A/A check, create a revision and set group B to the new Runtime.
  Keep model and index versions stable while measuring the graph change.

[Experiment walkthrough](https://github.com/open-rec/openrec/blob/master/docs/online-experiments.md) · [Send attributed feedback from an SDK](https://github.com/open-rec/sdk/blob/master/docs/api.md#online-experiments)

## 4. Operate a Cluster

| [Schedule retrieval](https://github.com/open-rec/rec-console/blob/master/docs/airflow.md) | [Publish an index](https://github.com/open-rec/rec-console/blob/master/docs/recall.md) |
|---|---|
| ![Airflow jobs and successful runs for daily item retrieval](../profile/images/offline_console.png) | ![Active and rollback versions of the Popular index](../profile/images/recall_console.png) |
| Inspect item and user schedules, dependencies and task logs. | Check the document count and preview a list before switching back to a retained version. |
| **[Train and deploy](https://github.com/open-rec/rec-console/blob/master/docs/models.md)** | **[Check service health](https://github.com/open-rec/rec-console/blob/master/docs/monitoring.md)** |
| ![Item ranking training and feature selection](../profile/images/rank_console.png) | ![Prometheus targets, throughput and latency in Grafana](../profile/images/monitor_console.png) |
| Choose an item or user target, select features and train LR, FM or LightGBM. Deployment is a separate action. | Inspect per-Runtime traffic and latency. In **Analytics**, export daily business metrics by scene and UTC date. |

## 5. Reproduce and measure a change

| Question | Tool |
|---|---|
| How does an algorithm perform on a public dataset? | [Experiments](https://github.com/open-rec/experiments) records dataset protocols and [reviewed results](https://github.com/open-rec/experiments/tree/master/results). |
| Does the full serving graph improve the list? | [Evaluation](https://github.com/open-rec/openrec/tree/master/evaluation) replays held-out events for For you, Popular and New arrivals. Check quality, coverage and diversity together. |
| Did the release change capacity? | [Benchmark](https://github.com/open-rec/openrec/tree/master/benchmark) increases concurrency toward saturation. Compare versions within each mode because Cluster also performs online scoring. |
| Can the deployment recover? | [Autotest](https://github.com/open-rec/openrec/tree/master/autotest) exercises APIs, browser workflows and rollback. Run [fault injection](https://github.com/open-rec/openrec/blob/master/docs/reliability-acceptance.md) on disposable infrastructure. |

**Historical results from v0.2.3** · [Ranking study](https://github.com/open-rec/openrec/blob/v0.2.3/evaluation/results/v0.2.3-dev/strategies/README.md) · [Throughput comparison](https://github.com/open-rec/openrec/blob/v0.2.3/benchmark/results/v0.2.3/README.md) · [Burst and warmup checks](https://github.com/open-rec/openrec/blob/v0.2.3/benchmark/results/v0.2.3/burst/stability/README.md)

[Join the community](../README.md#get-involved) · [Introduce your project](https://github.com/orgs/open-rec/discussions/13)

# 体验 OpenRec

[中文首页](../profile/README.zh-CN.md) · [English](tour.md)

示例包含 10,000 名用户、10,000 个物品和 143,488 条行为记录。以下截图来自早期版本，菜单名称可能与当前版本不同。

## 编辑服务图

查看并行召回路径，调整过滤条件，检查排序服务在图中的位置。

![Serving graph editor with node configuration](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/ab_console.png)

| 管理召回索引 | 调度离线任务 |
|---|---|
| ![Recall indexes with active and rollback versions](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/recall_console.png) | ![Airflow DAG configuration and task dependencies](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/offline_console.png) |
| **训练与发布模型** | **监控推荐流量** |
| ![Model evaluation and publication controls](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/rank_console.png) | ![Grafana request rate and latency dashboards](https://raw.githubusercontent.com/open-rec/.github/master/profile/images/monitor_console.png) |

## v0.2.3 推荐效果与性能评测

[推荐效果评测](https://github.com/open-rec/openrec/tree/master/evaluation)使用 KuaiRand-1K 和 EB-NeRD 的历史数据，回放「猜你喜欢」「热门推荐」「新品推荐」三条完整服务链路。通过留出的点击记录、覆盖率和多样性比较策略。[排序对比实验](https://github.com/open-rec/openrec/blob/v0.2.3/evaluation/results/v0.2.3-dev/strategies/README.md)展示了模型、召回组合和最终列表调整如何影响效果。

两种模式都从 Elasticsearch 快照读取热门和新品。集群模式还会实时更新新品，单机模式无需 Kafka。

[压测报告](https://github.com/open-rec/openrec/blob/v0.2.3/benchmark/results/v0.2.3/README.md)在相同负载下对比 v0.2.2 与 v0.2.3 开发版本。使用 24 个并发客户端、20 个阻塞工作线程时，单机模式有效吞吐提升 3.2%，集群模式提升 5.4%。集群链路还包含在线模型打分，建议在同一模式内比较版本。[突发流量复测](https://github.com/open-rec/openrec/blob/v0.2.3/benchmark/results/v0.2.3/burst/stability/README.md)记录了预热修复后的启动开销、尾延迟和稳定性。

启动隔离的示例环境后，可以运行 [Benchmark](https://github.com/open-rec/openrec/tree/master/benchmark) 查找吞吐瓶颈，或运行 [Autotest](https://github.com/open-rec/openrec/tree/master/autotest) 验证接口与业务流程。模型工具和特征目录现已随发行版提供，首次启动前可以用 `python3 model/bundle.py download` 下载预训练样例模型。

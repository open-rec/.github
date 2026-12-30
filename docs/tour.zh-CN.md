# 跟着一条推荐体验 OpenRec

[中文首页](../profile/README.zh-CN.md) · [English](tour.md) · [启动示例](https://github.com/open-rec/openrec#quick-start) · [部署架构](../profile/architecture.md)

示例包含 10,000 名用户、10,000 个物品和 143,488 条行为记录。截图展示 v0.2.7 界面与示例数据。v0.2.8 提供[推荐解释动图](../profile/images/web-demo.gif)和[召回节点配置动图](../profile/images/serving-graph.gif)。前三步可以在 Standalone 体验。定时任务、在线模型打分和基于历史事件的实验报表需要 Cluster。

## 1. 这条推荐从哪里来

打开 [Web Demo](http://127.0.0.1:12345)，选择用户 `user_0` 和场景 `scene_0`。在「猜你喜欢」里点开「推荐解释」，查看召回来源和可用的排序分数。进入物品详情，浏览相关推荐，再返回原列表，页面会恢复原来的滚动位置。在手机上，可以从底部「设置」切换用户，在「行为」中查看反馈。

打开[控制台](http://127.0.0.1:8095)的「实体排查」，核对同一个用户、物品或近期行为。[Web Demo 操作说明](https://github.com/open-rec/openrec/tree/master/web) · [实体查询](https://github.com/open-rec/rec-console/blob/master/docs/diagnostics.md)

## 2. 在执行图里试一条新的召回通道

进入「在线AB实验 → Runtime 方案 → 物品推荐」。默认图中已有两个「物品相似召回」实例。依次选中 `item_cf_i2i` 和 `content_i2i`，对比同一个组件如何读取不同的召回表。

![物品推荐执行图、节点组件库与 ItemCF 召回节点配置](../profile/images/ab_console.png)

从默认图新建一套 Runtime 方案，复制 `content_i2i`，给副本设置唯一的节点名和通道名，调低候选数上限。体验时可以沿用现有召回表。编辑器只提供兼容的端口连接。点击「校验运行图」，由 rec-server 检查草稿，确认后发布并启用方案。[节点复用与依赖规则](https://github.com/open-rec/rec-console/blob/master/docs/experiments.md)

## 3. 验证分流和点击归因

- 在「实验管理」中让 A、B 两组先使用同一套 Runtime，做一次 A/A 验证。在「路由与流量」预览用户分组。随机分流只覆盖满足条件的「猜你喜欢」物品推荐请求，热门、新品和用户推荐均不参与。
- Web Demo 保持「跟随线上」，让卡片至少一半进入可视区并停留一秒，再点击。手动选择 `ab_id` 和分组时进入只读预览，不改变线上分流，也不写入曝光和反馈。
- 在「效果报表」中计算当前修订的报表。先看各组分流用户中有多少人点击了首个推荐列表，再核对事件缺失、样本配比和 P99 延迟。Standalone 使用内存中的诊断数据，Cluster 需等决策和反馈两条数据流都写入 Hive。
- 暂停 A/A 实验，新建修订，将 B 组改为新方案。对比执行图时保持模型和索引版本稳定，方便解释差异。

[在线实验操作指南](https://github.com/open-rec/openrec/blob/master/docs/online-experiments.md) · [通过 SDK 回传归因信息](https://github.com/open-rec/sdk/blob/master/docs/api.md#online-experiments)

## 4. 在 Cluster 中管理发布

| [Airflow 自动化](https://github.com/open-rec/rec-console/blob/master/docs/airflow.md) | [召回索引](https://github.com/open-rec/rec-console/blob/master/docs/recall.md) |
|---|---|
| ![Airflow 任务分类与每日物品召回的成功运行记录](../profile/images/offline_console.png) | ![热门召回的当前版本、回滚目标和待发布索引](../profile/images/recall_console.png) |
| 分别管理物品和用户召回的调度，查看任务依赖与日志。 | 核对文档数，预览榜单，必要时切回保留版本。 |
| **[排序模型](https://github.com/open-rec/rec-console/blob/master/docs/models.md)** | **[监控大盘](https://github.com/open-rec/rec-console/blob/master/docs/monitoring.md)** |
| ![物品排序模型的训练参数和特征选择](../profile/images/rank_console.png) | ![Prometheus 采集状态和 Grafana 流量、延迟面板](../profile/images/monitor_console.png) |
| 选择物品或用户排序目标及特征，训练 LR、FM 或 LightGBM。训练完成后单独发布。 | 按 Runtime 查看流量和延迟。在「数据分析」按场景和 UTC 日期导出每日业务指标。 |

## 5. 验证一次改动

| 想回答的问题 | 对应工具 |
|---|---|
| 在公开数据集上，算法表现如何？ | [Experiments](https://github.com/open-rec/experiments) 提供数据集协议和[已审核结果](https://github.com/open-rec/experiments/tree/master/results)。 |
| 放进完整推荐链路后，列表效果如何？ | [Evaluation](https://github.com/open-rec/openrec/tree/master/evaluation) 回放「猜你喜欢」「热门推荐」「新品推荐」，同时观察命中、覆盖率和多样性。 |
| 新版本的吞吐上限有变化吗？ | [Benchmark](https://github.com/open-rec/openrec/tree/master/benchmark) 逐步增加并发直到接近瓶颈。Cluster 还包含在线模型打分，建议在同一模式内跨版本对比。 |
| 发布、回滚和故障恢复是否可靠？ | [Autotest](https://github.com/open-rec/openrec/tree/master/autotest) 验证 API、浏览器操作及回滚。在隔离环境中运行[故障注入](https://github.com/open-rec/openrec/blob/master/docs/reliability-acceptance.md)。 |

**v0.2.3 历史结果** · [完整链路排序对比](https://github.com/open-rec/openrec/blob/v0.2.3/evaluation/results/v0.2.3-dev/strategies/README.md) · [性能压测](https://github.com/open-rec/openrec/blob/v0.2.3/benchmark/results/v0.2.3/README.md) · [突发流量与预热复测](https://github.com/open-rec/openrec/blob/v0.2.3/benchmark/results/v0.2.3/burst/stability/README.md)

[参与社区](../README.md#get-involved) · [介绍你的项目](https://github.com/orgs/open-rec/discussions/13)

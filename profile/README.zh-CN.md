# OpenRec 开源推荐系统

[English](https://github.com/open-rec) · [快速启动](https://github.com/open-rec/openrec#quick-start) · [版本发布](https://github.com/open-rec/openrec/releases) · [社区讨论](https://github.com/orgs/open-rec/discussions)

OpenRec 支持物品推荐和用户推荐。你可以先在一台机器上跑通电影推荐，观察点击和负反馈怎样影响下一次请求，再通过同一套应用接口接入实时特征、定时召回和在线模型打分。

## 第一次运行

准备一个空目录和一台开发机，安装 Git、Bash、Docker 及 Compose 插件、JDK 21、Maven 3.9+、Python 3、curl 和 rsync。默认示例使用 CPU。

```bash
git clone --branch v0.2.4 --depth 1 https://github.com/open-rec/openrec.git openrec-workspace/openrec
cd openrec-workspace/openrec
./scripts/release/checkout-components.sh
./standalone/start.sh
```

脚本会按 v0.2.4 版本清单拉取组件，导入 10,000 名用户、10,000 个物品和 143,488 条行为记录，发起真实推荐请求检查服务是否就绪。

1. 打开 [Web Demo](http://127.0.0.1:12345)，选择用户，点开一部电影，再刷新推荐列表。
2. 在[控制台](http://127.0.0.1:8095)查看服务图，追踪候选如何经过召回、过滤、合并和后处理。
3. 使用 [Java、Go 或 Python SDK](https://github.com/open-rec/sdk) 发送自己的请求，或查看 [HTTP API](https://github.com/open-rec/rec-server#api)。

![OpenRec 电影推荐及反馈界面](images/rec_web_demo.png)

## 选择运行模式

| | [单机模式](https://github.com/open-rec/openrec/tree/master/standalone) | [集群模式](https://github.com/open-rec/openrec/tree/master/cluster) |
|---|---|---|
| 适用场景 | 本地体验、接口联调、召回验证 | 数据处理、模型训练、发布与回滚验证 |
| 反馈处理 | 直接写入 Redis | Kafka 和流处理任务更新在线状态并保留历史 |
| 召回 | 本地生成并导入 Elasticsearch | Airflow 调度 Spark 计算，控制台切换生效索引 |
| 排序 | 默认跳过模型打分 | 支持 LR、FM、LightGBM 模型在线打分 |
| 运维 | 服务图、实体查询、监控 | 增加任务调度、数据分析、召回索引与模型管理 |

两种模式共用应用接口。集群 Compose 配置用于集成验证。请将示例凭据及端口限制在可信开发网络内。

[部署架构图](architecture.md) · [v0.2.4 验证记录](https://github.com/open-rec/openrec/blob/v0.2.4/release/VALIDATION.md)

在 [v0.2.4](https://github.com/open-rec/openrec/releases/tag/v0.2.4) 的集群控制台中，进入 **Airflow 自动化** 就可以配置每日召回任务、查看依赖、触发运行和检查任务日志。两种模式都会在准备模型前检查端口占用。

## v0.2.3 推荐效果与性能评测

[推荐效果评测](https://github.com/open-rec/openrec/tree/v0.2.4/evaluation)使用 KuaiRand-1K 和 EB-NeRD 的历史数据，回放「猜你喜欢」「热门推荐」「新品推荐」三条完整服务链路。通过留出的点击记录、覆盖率和多样性比较策略。[排序对比实验](https://github.com/open-rec/openrec/blob/v0.2.3/evaluation/results/v0.2.3-dev/strategies/README.md)展示了模型、召回组合和最终列表调整如何影响效果。

两种模式都从 Elasticsearch 快照读取热门和新品。集群模式还会实时更新新品，单机模式无需 Kafka。

[压测报告](https://github.com/open-rec/openrec/blob/v0.2.3/benchmark/results/v0.2.3/README.md)在相同负载下对比 v0.2.2 与 v0.2.3 开发版本。使用 24 个并发客户端、20 个阻塞工作线程时，单机模式有效吞吐提升 3.2%，集群模式提升 5.4%。集群链路还包含在线模型打分，建议在同一模式内比较版本。[突发流量复测](https://github.com/open-rec/openrec/blob/v0.2.3/benchmark/results/v0.2.3/burst/stability/README.md)记录了预热修复后的启动开销、尾延迟和稳定性。

启动隔离的示例环境后，可以运行 [Benchmark](https://github.com/open-rec/openrec/tree/v0.2.4/benchmark) 查找吞吐瓶颈，或运行 [Autotest](https://github.com/open-rec/openrec/tree/v0.2.4/autotest) 验证接口与业务流程。模型工具和特征目录现已随发行版提供，首次启动前可以用 `python3 model/bundle.py download` 下载预训练样例模型。

## 找到相关代码

- 部署与基础设施可从 [openrec](https://github.com/open-rec/openrec) 和 [bigdata-platform](https://github.com/open-rec/bigdata-platform) 开始。
- 在线请求经过 [rec-server](https://github.com/open-rec/rec-server) 的服务图，集群模式调用 [rank-engine](https://github.com/open-rec/rank-engine) 打分。
- [data-processor](https://github.com/open-rec/data-processor) 处理实时数据，[rec-algorithm](https://github.com/open-rec/rec-algorithm) 负责离线计算与训练，[model](https://github.com/open-rec/openrec/tree/v0.2.4/model) 管理样例产物和特征目录。
- [rec-console](https://github.com/open-rec/rec-console) 提供运维界面。[experiments](https://github.com/open-rec/experiments) 提供离线研究和复现实验。

## 参与社区

欢迎使用中文或英文[介绍你的项目](https://github.com/orgs/open-rec/discussions/13)、[提问](https://github.com/open-rec/openrec/discussions/categories/q-a)、[提出想法](https://github.com/open-rec/openrec/discussions/categories/ideas)或[分享案例](https://github.com/open-rec/openrec/discussions/categories/show-and-tell)。

[问题反馈](../SUPPORT.md) · [贡献指南](../CONTRIBUTING.md) · [行为准则](../CODE_OF_CONDUCT.md) · [安全报告](../SECURITY.md) · [Apache 2.0 许可](https://github.com/open-rec/openrec/blob/master/LICENSE)

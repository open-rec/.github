# OpenRec 开源推荐系统

[English](https://github.com/open-rec) · [快速启动](https://github.com/open-rec/openrec#quick-start) · [版本发布](https://github.com/open-rec/openrec/releases) · [社区讨论](https://github.com/orgs/open-rec/discussions)

OpenRec 支持物品推荐和用户推荐。你可以先在一台机器上跑通电影推荐，观察点击和负反馈怎样影响下一次请求，再通过同一套应用接口接入实时特征、定时召回和在线模型打分。

## 第一次运行

准备一个空目录和一台开发机，安装 Git、Bash、Docker 及 Compose 插件、JDK 21、Maven 3.9+、Python 3、curl 和 rsync。默认示例使用 CPU。

<!-- openrec:release -->
```bash
git clone --branch v0.2.6 --depth 1 https://github.com/open-rec/openrec.git openrec-workspace/openrec
cd openrec-workspace/openrec
./scripts/release/checkout-components.sh
./standalone/start.sh
```

**[v0.2.6](https://github.com/open-rec/openrec/releases/tag/v0.2.6)** · [验证记录](https://github.com/open-rec/openrec/blob/v0.2.6/release/VALIDATION.md)

服务重启后可恢复推荐图和 A/B 实验。Cluster 可为推荐、排序和控制台分别启用双副本，并在 Kafka 恢复后补发积压的实验记录。
<!-- /openrec:release -->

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

[部署架构图](architecture.md) · [控制台导览与评测](../docs/tour.zh-CN.md)

## 找到相关代码

- 部署与基础设施可从 [openrec](https://github.com/open-rec/openrec) 和 [bigdata-platform](https://github.com/open-rec/bigdata-platform) 开始。
- 在线请求经过 [rec-server](https://github.com/open-rec/rec-server) 的服务图，集群模式调用 [rank-engine](https://github.com/open-rec/rank-engine) 打分。
- [data-processor](https://github.com/open-rec/data-processor) 处理实时数据，[rec-algorithm](https://github.com/open-rec/rec-algorithm) 负责离线计算与训练，[model](https://github.com/open-rec/openrec/tree/master/model) 管理样例产物和特征目录。
- [rec-console](https://github.com/open-rec/rec-console) 提供运维界面。[experiments](https://github.com/open-rec/experiments) 提供离线研究和复现实验。

## 参与社区

欢迎使用中文或英文[介绍你的项目](https://github.com/orgs/open-rec/discussions/13)、[提问](https://github.com/open-rec/openrec/discussions/categories/q-a)、[提出想法](https://github.com/open-rec/openrec/discussions/categories/ideas)或[分享案例](https://github.com/open-rec/openrec/discussions/categories/show-and-tell)。

[问题反馈](../SUPPORT.md) · [贡献指南](../CONTRIBUTING.md) · [行为准则](../CODE_OF_CONDUCT.md) · [安全报告](../SECURITY.md) · [Apache 2.0 许可](https://github.com/open-rec/openrec/blob/master/LICENSE)

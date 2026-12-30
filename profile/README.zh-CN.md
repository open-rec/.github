# OpenRec 开源推荐系统

OpenRec 支持**物品推荐和用户推荐**。点开一条推荐，查看哪些召回通道找到了它。在控制台调整推荐执行图，再通过在线 A/B 实验观察新策略对点击的影响。

[快速启动](https://github.com/open-rec/openrec#quick-start) · [产品导览](../docs/tour.zh-CN.md) · [部署架构](architecture.md) · [社区讨论](https://github.com/orgs/open-rec/discussions) · [English](README.md)

<p align="center">
  <a href="images/rec_web_demo.png"><img width="75%" src="images/rec_web_demo.png" alt="桌面端推荐卡片、召回来源与行为统计"></a>
  <a href="images/rec_web_mobile.png"><img width="23%" src="images/rec_web_mobile.png" alt="手机端推荐列表、行为与设置入口"></a>
</p>

[Web Demo](https://github.com/open-rec/openrec/tree/master/web) · 同一份 Standalone 推荐列表的桌面和手机视图，截自 v0.2.7 验收环境。

## 运行稳定版

在 Linux 开发机上准备一个空目录，安装 Git、Bash、Docker Compose v2、JDK 21、Maven 3.9+、Python 3、curl 和 rsync。默认示例使用 CPU。

<!-- openrec:release -->
```bash
git clone --branch v0.2.7 --depth 1 https://github.com/open-rec/openrec.git openrec-workspace/openrec
cd openrec-workspace/openrec
./scripts/release/checkout-components.sh
./deploy/start.sh standalone
```

**[v0.2.7](https://github.com/open-rec/openrec/releases/tag/v0.2.7)** · [验证记录](https://github.com/open-rec/openrec/blob/v0.2.7/release/VALIDATION.md)

从组件库搭建物品和用户推荐图，发布前校验上下游依赖，发布后查看版本历史。新版 Web Demo 支持桌面和手机浏览。
<!-- /openrec:release -->

在运行 OpenRec 的主机上打开 [Web Demo](http://127.0.0.1:12345)，选择用户 `user_0` 和场景 `scene_0`，对比「猜你喜欢」「热门推荐」「新品推荐」。在[控制台](http://127.0.0.1:8095)查看用户行为，或从自己的应用[发送第一次请求](https://github.com/open-rec/openrec/blob/master/docs/first-request.md)。

手机访问时，请在同一可信网络内将 `127.0.0.1` 换成主机地址。请勿将控制台暴露到公网。[停止示例并保留数据](https://github.com/open-rec/openrec/blob/master/docs/first-request.md#stop-the-demo)。

## 选择部署模式

在本机接入 API 或验证推荐列表，先选 **Standalone**。需要实时特征、训练和在线打分时，选择 **Cluster**。两种模式共用推荐 API。下表命令适用于 v0.2.7 起的源码，旧版本请使用对应标签中的快速启动命令。

| | [Standalone 单机模式](architecture.md#standalone-architecture) | [Cluster 集群模式](architecture.md#cluster-architecture) |
|---|---|---|
| 从发行仓库根目录启动 | `./deploy/start.sh standalone` | `./deploy/start.sh cluster` |
| 反馈与召回 | 直写 Redis，召回读取 Elasticsearch 快照 | Kafka 接入、实时特征、定时快照与新品实时更新 |
| 模型排序 | 默认跳过 | 使用 LR、FM 或 LightGBM 为物品或用户打分 |
| 在线实验 | 编辑执行图、验证分流，用内存报表排查问题 | 基于历史事件进行反馈归因，对比不同实验修订 |
| 运维 | SQLite 持久化、实体排查、监控大盘 | PostgreSQL 共享元数据、Airflow 调度、索引和模型回滚，可选应用双副本 |

[部署指南](https://github.com/open-rec/openrec/blob/master/docs/deployment.md#deployment-modes) · [高可用与故障恢复](https://github.com/open-rec/openrec/blob/master/docs/reliability.md)

## 找到相关代码

| 想做什么 | 从这里开始 |
|---|---|
| 部署整套系统或单独启动基础服务 | [OpenRec 发行仓库](https://github.com/open-rec/openrec) · [基础设施](https://github.com/open-rec/bigdata-platform) |
| 从应用接入 | [Java、Go 和 Python SDK](https://github.com/open-rec/sdk) · [HTTP API](https://github.com/open-rec/rec-server/blob/master/docs/api.md) |
| 复用召回节点，对比两套策略 | [推荐执行图](https://github.com/open-rec/rec-server/blob/master/docs/graphs.md) · [在线 AB 实验](https://github.com/open-rec/rec-console/blob/master/docs/experiments.md) |
| 构建特征、训练模型、在线打分 | [实时处理](https://github.com/open-rec/data-processor) · [算法与 Spark 任务](https://github.com/open-rec/rec-algorithm) · [特征目录与模型](https://github.com/open-rec/openrec/tree/master/model) · [排序引擎](https://github.com/open-rec/rank-engine) |
| 复现实验或验证系统改动 | [算法实验](https://github.com/open-rec/experiments) · [效果评测](https://github.com/open-rec/openrec/tree/master/evaluation) · [性能压测](https://github.com/open-rec/openrec/tree/master/benchmark) · [自动化验收](https://github.com/open-rec/openrec/tree/master/autotest) |

[提问](https://github.com/open-rec/openrec/discussions/categories/q-a) · [介绍你的项目](https://github.com/orgs/open-rec/discussions/13) · [问题反馈](../SUPPORT.md) · [贡献指南](../CONTRIBUTING.md) · [安全报告](../SECURITY.md) · [Apache 2.0 许可](https://github.com/open-rec/openrec/blob/master/LICENSE)

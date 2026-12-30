# OpenRec 开源推荐系统

OpenRec 支持**物品推荐和用户推荐**。点开一条推荐，查看哪些召回通道找到了它。在控制台调整推荐执行图，再通过在线 A/B 实验观察新策略对点击的影响。

[快速启动](https://github.com/open-rec/openrec#quick-start) · [产品导览](../docs/tour.zh-CN.md) · [部署架构](architecture.md) · [社区讨论](https://github.com/orgs/open-rec/discussions) · [English](README.md)

<p align="center">
  <a href="images/demo_en.png"><img width="75%" src="images/demo_en.png" alt="桌面端推荐卡片、召回来源与行为统计"></a>
  <a href="images/mobile_en.png"><img width="23%" src="images/mobile_en.png" alt="手机端推荐列表、行为与设置入口"></a>
</p>

[Web Demo](https://github.com/open-rec/openrec/tree/master/web) · 上图展示 v0.2.8 的桌面和手机界面，可切换为中文。

**v0.2.8** · [浏览推荐与解释](images/web-demo.gif) · [比较两个召回节点](images/serving-graph.gif)

Web Demo 和控制台可跟随浏览器语言，也可以手动切换中英文。新版体验包内置示例模型和预编译 Java 程序，两种模式共用一个工作区。

## 运行稳定版

在 Linux x86-64 主机上准备空目录，安装 Docker Engine、Compose v2.20+、Bash、Python 3.10+、curl、GNU coreutils、tar 和 gzip。Docker 会用工作区中的源码构建 OpenRec 服务，首次启动需要下载基础镜像和依赖。请先核对[主机要求](https://github.com/open-rec/openrec/blob/v0.2.8/docs/workspace.md)。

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

**[v0.2.8](https://github.com/open-rec/openrec/releases/tag/v0.2.8)** · [验证记录](https://github.com/open-rec/openrec/blob/v0.2.8/release/VALIDATION.md)

两种部署模式共用一个体验包，内置预编译应用和示例模型。启动前自动检查环境，Web Demo 与控制台支持中英文切换。
<!-- /openrec:release -->

在运行 OpenRec 的主机上打开 [Web Demo](http://127.0.0.1:12345)，选择用户 `user_0` 和场景 `scene_0`，对比「猜你喜欢」「热门推荐」「新品推荐」。在[控制台](http://127.0.0.1:8095)查看用户行为，或从自己的应用[发送第一次请求](https://github.com/open-rec/openrec/blob/master/docs/first-request.md)。

手机访问时，请在同一可信网络内将 `127.0.0.1` 换成主机地址。请勿将控制台暴露到公网。[停止示例并保留数据](https://github.com/open-rec/openrec/blob/master/docs/first-request.md#stop-the-demo)。

## 选择部署模式

在本机接入 API 或验证推荐列表，先选 **Standalone**。需要实时特征、训练和在线打分时，选择 **Cluster**。两种模式共用推荐 API。切换到 Cluster 前，先运行 `./stop.sh standalone --with-storage` 停止单机服务并保留数据。

| | [Standalone 单机模式](architecture.md#standalone-architecture) | [Cluster 集群模式](architecture.md#cluster-architecture) |
|---|---|---|
| 从体验包解压目录启动 | `./start.sh standalone` | `./start.sh cluster` |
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

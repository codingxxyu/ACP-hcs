# ACP 4.5.1 · Huawei Cloud Stack 交付

本次交付一套三节点 Global。三个控制面节点承载平台组件，不建独立 Worker、业务集群或容灾集群。HCS Provider 创建 ECS 和 ELB，现有 kind 负责安装并长期提供镜像仓库。

| 交付任务 | 从这里开始 | 完成标志 |
|---|---|---|
| 开工前确认 | [交付检查单](delivery-checklist.md) | 地址、权限、容量和安装介质已核实 |
| 本次安装 | [Global 现场手册](global/README.md) | 三节点 Ready，内外入口可登录，完成备份 |
| 本次排障记录 | [HCS 部署排查记录](troubleshooting.md) | 持续记录当前进度、已验证参数和恢复操作 |
| 后续新增业务集群 | [业务集群现场手册](workloadcluster/README.md) | 四阶段完成，业务节点 Ready |
| 其他拓扑、变更和排障 | [Global 参考](global/reference.md) · [业务集群参考](workloadcluster/reference.md) | 按目标集群选择对应章节 |

每个集群目录可单独复制。执行安装时把配置复制到仓库外的独立安装目录，每个集群保留一套目录。不要批量 apply 整个目录。

**交付边界**　本项目使用 Technology Preview 的 `ac adm alpha`。各目录按编号维护一套配置，换项目时按对应现场手册核对已填值和待填字段。移交文档时不附密码、私钥或 kubeconfig。HCS 上销毁集群会删除持久盘，排障时不要执行 destroy。

| 项 | 4.5.0 | 4.5.1 |
|---|---|---|
| Kubernetes | v1.36.4-acp.3 | v1.36.4-acp.4 |
| containerd | 2.2.8-3 | 2.2.10-9 |
| etcd | v3.6.13-acp.5 | v3.6.13-acp.6 |

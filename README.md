# ACP 4.5 on Huawei Cloud Stack 部署仓库

用 ACP CLI（`ac`）在 Huawei Cloud Stack（HCS）上部署 Alauda Container Platform（ACP）4.5 的 runbook 和 `install-config.yaml` 模板，供交付工程师照着部署。

## 适用范围

| 项目 | 值 |
|---|---|
| 产品版本 | Alauda Container Platform 4.5.1（Kubernetes v1.36.4-acp.4） |
| 基础设施 | Huawei Cloud Stack，provider `hcs` |
| 节点操作系统 | Alauda OS（`qcow2` 镜像） |
| 部署拓扑 | 1 套 `global` 集群 + 1 个业务（workload）集群，都在 HCS 上；不含容灾 |
| 安装工具 | `ac adm alpha global create`（`global`）、`ac adm alpha cluster create`（业务集群） |

```text
                    HCS（同一 region）
 ┌──────────────── global 集群 VPC ────────────────┐
 │ bootstrap 节点（临时，安装完可回收）             │
 │ ELB：VIP + 2×L4 + 2×L7（provider 创建）          │
 │   └─ 3 × 控制面节点（global-control-plane）      │
 │ 3 × worker 节点（global-worker）                 │
 └──────────────────────────────────────────────────┘
          │ 6443 / 11780              ▲ 443
          ▼                           │
 ┌──────────────── 业务集群 VPC ───────────────────┐
 │ ELB：VIP + 2×L4 + 2×L7（provider 创建）          │
 │   └─ 3 × 控制面节点（<cluster-name>-control-plane）│
 │ 3 × worker 节点（<cluster-name>-worker）         │
 └──────────────────────────────────────────────────┘
```

两个集群可以在同一个 VPC，也可以在不同 VPC；`global` 节点要能访问业务集群 VIP 的 `6443`、`11780`，业务集群节点要能访问平台访问地址的 `443`。节点数为模板默认值，按 [环境参数规划表](docs/02-environment-plan.md) 调整。

## 目录

```text
.
├── README.md                          本页
├── .gitignore                         忽略真实凭据、kubeconfig、私钥、安装目录输出
├── docs/
│   ├── 01-prerequisites.md            前置条件检查表
│   ├── 02-environment-plan.md         环境参数规划表（交付时填写的唯一一张表）
│   └── 99-troubleshooting.md          排障
├── global/
│   ├── README.md                      global 部署 runbook + install-config.yaml 改值说明
│   ├── install-config.yaml            global 完整模板
│   ├── control-plane/
│   │   ├── README.md                  ELB/VIP、controlPlaneHA、可用区、磁盘、主机名、渲染对象、运维
│   │   └── machinehealthcheck-control-plane.yaml
│   └── worker/
│       ├── README.md                  节点组、可用区、磁盘、渲染对象、扩缩容、新增节点组
│       ├── new-worker-group.yaml
│       └── machinehealthcheck-worker.yaml
├── workload/
│   ├── README.md                      业务集群部署 runbook + install-config.yaml 改值说明
│   ├── install-config.yaml            业务集群完整模板
│   ├── hcs-credential.env.example     HCS 凭据模板（真实文件 hcs-credential.env 不入库）
│   ├── hcs-image-configmap.yaml.example  image ConfigMap 模板（镜像登记，供平台升级定位镜像）
│   ├── control-plane/
│   │   ├── README.md
│   │   └── machinehealthcheck-control-plane.yaml
│   └── worker/
│       ├── README.md
│       ├── new-worker-group.yaml
│       └── machinehealthcheck-worker.yaml
└── reference/
    └── source-docs-en/                英文原文副本（只读，唯一事实来源）
```

## 部署流程

| 步骤 | 做什么 | 在哪里执行 | 文档 |
|---|---|---|---|
| Step 0 准备 | 逐项勾选前置条件；填写环境参数规划表；上传 Alauda OS 镜像、准备 VPC/子网/安全组/ELB 地址/镜像仓库/bootstrap 节点 | HCS 控制台、bootstrap 节点 | [01-prerequisites.md](docs/01-prerequisites.md)、[02-environment-plan.md](docs/02-environment-plan.md) |
| Step 1 global | 解压安装包 → 建 `<install-dir>` → 填 `install-config.yaml` → `ac adm alpha global create` → 监控 8 个阶段 → 验证 → 备份安装目录 | bootstrap 节点 | [global/README.md](global/README.md) |
| Step 2 workload | 在 `global` 上创建 HCS 凭据 Secret → 登记 image ConfigMap → 确认镜像仓库 → 填 `install-config.yaml` → `ac adm alpha cluster create` → 监控 4 个阶段 | 已 `ac login` 的机器 | [workload/README.md](workload/README.md) |
| Step 3 验证 | `global`：provider、节点、控制面 HA、ELB；业务集群：节点、控制面 HA（使用专用仓库时检查绑定） | 已 `ac login` 的机器 | [global/README.md 步骤 8](global/README.md#步骤-8-验证)、[workload/README.md 步骤 8](workload/README.md#步骤-8-验证) |

出问题时查 [99-troubleshooting.md](docs/99-troubleshooting.md)。

## 重要提示

- **`ac adm alpha` 是 Technology Preview。** `ac adm alpha global create` 和 `ac adm alpha cluster create` 都属于 `ac adm alpha` 命令，Release Notes 标注为 Technology Preview。项目立项和合同中需要说明。
- **4.5 起不能从 Web Console 创建 HCS 集群。** Release Notes 的 Deprecations and Removals 写明该功能已移除，改用 `ac adm alpha cluster create`。
- **bootstrap 节点必须在 `global` 集群的 VPC 内。** 控制面 VIP 是该 VPC 内 ELB 的私网地址，bootstrap 节点在其他 VPC 时访问不到 `TCP/6443`，安装停在第 5 阶段。
- **真实 AK/SK、密码、私钥、kubeconfig 不得提交到本仓库。** 只提交模板；填好的 `install-config.yaml` 放在安装目录（不在仓库工作区内），`hcs-credential.env` 用完即删，已由 [.gitignore](.gitignore) 忽略。填好的规划表另行保存。
- 镜像、flavor、可用区等按 HCS API 名称填写，不能填租户控制台的显示名；名称或凭据错误会让 `global` 安装停在第 4 阶段。
- Cluster Endpoint 是 provider 创建的 HCS ELB，每个集群预留 1 个 VIP、2 个 L4 地址、2 个 L7 地址；集群创建后不能更改。
- 安装目录是 `install-config.yaml`、`output/kubeconfig`、日志和业务集群自动生成的加密密钥的唯一副本，回收 bootstrap 节点前必须备份。
- 每个上传到 HCS 的镜像都要在 `global` 上登记 image ConfigMap：创建集群不读取它，但以后升级只能靠它找到镜像。
- 删除集群会删除持久盘和 raw 盘，数据不可恢复。
- **4.5.1 起，`ac adm alpha cluster destroy` 默认删除节点持久盘**（数据不可恢复）；在 HCS 上 `--reclaim-disks=false` 不受支持，命令会报错且不删除任何资源（见下方「4.5.1 变更」）。

YAML 约定：每个文件头注明来源 URL、放在哪台机器、用什么命令，以及「使用前必改」占位符和对应的规划表行名；字段注释中 `[必改]` 为必须替换的环境值，`[按需]` 为可选或有默认值。YAML 的结构、字段、取值和占位符逐字来自原文代码块。原文没有写的内容标为「文档未说明」，由本仓库推断的内容标为「推断」。

## 文档版本与原文来源

| 项目 | 值 |
|---|---|
| 原文站点 | https://docs.alauda.io/container_platform/4.5/ |
| 原文仓库 | https://github.com/alauda/acp-docs@release-4.5（593f4f9） |
| 原文获取日期（retrieved） | 2026-12-04 |
| 4.5.1 核对日期 | 2026-12-22（见「4.5.1 变更」） |
| 原文副本 | [reference/source-docs-en/](reference/source-docs-en/README.md)（44 个 Markdown，只读） |

## 4.5.1 变更（相对 4.5.0）

本仓库基于 4.5 文档，已按 docs.alauda.io 当前（含 4.5.1）核对。docs.alauda.io 按次版本划分路径（`/container_platform/4.5/`），没有独立的 4.5.1 站点；4.5.1 是 4.5 文档内的一个补丁版本，其变化体现在 release notes 和版本对照表里。与本仓库相关的差异：

| 项 | 4.5.0 | 4.5.1 |
|---|---|---|
| Kubernetes | v1.36.4-acp.3 | v1.36.4-acp.4 |
| containerd | 2.2.8-3 | 2.2.10-9 |
| etcd | v3.6.13-acp.5 | v3.6.13-acp.6 |

来源：https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html#version-mapping

**行为变更：`ac adm alpha cluster destroy` 的磁盘回收。** 4.5.1 起该命令默认删除每个节点的持久盘和 raw 盘（数据不可恢复）；在 HCS（以及 vSphere、DCS）上 `--reclaim-disks=false` 不受支持，命令会报错且不删除任何资源。详见 [workload/README.md 删除业务集群](workload/README.md#删除业务集群)。

其余 4.5.1 修复（不影响部署步骤）：节点清理后重新加入的 `MachineConfigPool` 不再卡在 Degraded；备份仓库（Velero `BackupStorageLocation`）正确同步到业务集群；`ac` 下载偶发 404 已修复。来源：https://docs.alauda.io/container_platform/4.5/overview/release_notes.html

## 参考来源

- https://docs.alauda.io/container_platform/4.5/overview/release_notes.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/install/prepare/communication_matrix.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/upgrade/overview.html

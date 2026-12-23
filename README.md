# ACP 4.5.1 on Huawei Cloud Stack 部署仓库

按集群类型组织：**只建 `global` 集群看 [global/README.md](global/README.md)，建业务（workload）集群看 [workloadcluster/README.md](workloadcluster/README.md)**。两份文档各自自包含，部署过程无需访问产品文档站。交付前先按 [交付检查单](delivery-checklist.md) 逐项确认客户环境。

本次现场为三节点 `global` 单集群（无独立 worker、无业务集群）：执行 global 文档**第一部分**，现场参数（地址、凭据 ID、规格、镜像等）已于 2026-12-23 逐项核实并写入。其他环境或通用双集群方案用 global 文档**第二部分**与 workload 文档，按参数表填值，任选一条路径，避免重复创建资源。

| 项目 | 值 |
|---|---|
| 产品版本 | Alauda Container Platform 4.5.1（Kubernetes v1.36.4-acp.4） |
| 基础设施 | Huawei Cloud Stack，provider `hcs` |
| 节点操作系统 | Alauda OS（`qcow2` 镜像） |
| 部署拓扑 | 本次：1 套 `global` 集群（3 控制面）；通用：1 套 `global` + 1 个业务集群，都在 HCS 上，不含容灾 |
| 安装工具 | `ac adm alpha global create`（`global`）、`ac adm alpha cluster create`（业务集群） |

## 怎么用本仓库

两个目录可以分开复制。只部署 Global 时，使用 [global/install-config.yaml](global/install-config.yaml) 和 [global/mirror-registry-auth.txt](global/mirror-registry-auth.txt)，镜像登记模板也在同目录。已有可用 Global 时，只需复制 `workloadcluster/`，用能登录 Global 的 ac 按业务集群手册操作。

| 要做什么 | 看哪份文档 |
|---|---|
| 交付前确认客户环境（账号权限、配额、网络、镜像仓库、bootstrap、负载规划） | [delivery-checklist.md](delivery-checklist.md) |
| 本次三节点 `global` 单集群部署 | [global/README.md](global/README.md) 第一部分（含解压上传、创建、验收、EIP、扩展发布、归档全流程） |
| 其他环境部署 `global`（含 worker、双集群规划、参数表、运维、删除、排障） | [global/README.md](global/README.md) 第二部分 |
| 创建业务集群（前提：`global` 已部署并验证） | [workloadcluster/README.md](workloadcluster/README.md) |

## 目录

```text
.
├── README.md                    本页（导航 + 版本对照 + 重要提示）
├── delivery-checklist.md        交付检查单 + 部署流程总览（交付前先看，逐项确认客户环境）
├── .gitignore                   忽略真实凭据、kubeconfig、私钥、安装目录输出
├── global/                      先部署这一套
│   ├── README.md                global 集群主文档：第一部分=本次三节点现场部署；第二部分=通用参考
│   ├── 01-mirror-registry-auth.txt.example      离线仓库凭据模板（两行：用户名 / 密码）
│   ├── 02-install-config.yaml   global 完整模板（通用）
│   ├── 02-global-only.yaml      本次三节点专用模板（现场参数已预填，凭据为占位符）
│   ├── install-config.yaml      三节点 Global 已填配置
│   ├── mirror-registry-auth.txt  镜像仓库凭据
│   ├── 02-hcs-image-configmap.yaml.example  Global 镜像登记模板
│   ├── 03-machinehealthcheck-control-plane.yaml
│   ├── 04-machinehealthcheck-worker.yaml
│   └── 05-new-worker-group.yaml
└── workloadcluster/                    global 完成后部署
    ├── README.md                业务集群主文档：前提 → 环境参数表 → 步骤 1-9 → 改值说明 → 运维 → 删除 → 排障
    ├── 01-hcs-credential.env.example       HCS 凭据模板（真实文件 hcs-credential.env 不入库）
    ├── 02-hcs-image-configmap.yaml.example image ConfigMap 模板（镜像登记，供平台升级定位镜像）
    ├── 03-registry-credential-secret.yaml.example 专用仓库 RegistryCredential Secret 模板
    ├── 04-install-config.yaml   业务集群完整模板
    ├── 05-machinehealthcheck-control-plane.yaml
    ├── 06-machinehealthcheck-worker.yaml
    └── 07-new-worker-group.yaml
```

每个目录内 YAML/凭据文件的编号即执行顺序（`01` 最早用），两个目录的 MD 顶部「文件」清单逐文件列出「要填的值」对应的环境参数表行名。

## 部署流程

| 步骤 | 做什么 | 文档 |
|---|---|---|
| 0 交付准备 | 环境检查单逐项确认 → 填环境参数表 → 下载安装包 | [delivery-checklist.md](delivery-checklist.md) |
| 1 global | 本次：按第一部分核对现场值 → 安装副本 → 解压/仓库/上传 → `global create` → 8 阶段 → 验收/EIP → 备份。通用：前置条件 → 参数表 → 步骤 1-9 | [global/README.md](global/README.md) |
| 2 平台收尾与验收 | 扩展包发布（Violet）、镜像登记、备份归档、演示/培训 | [global/README.md](global/README.md) 第一部分第 8、10、11 节 / 第二部分步骤 9；[delivery-checklist.md](delivery-checklist.md) |
| 3 workload（本次不做） | 凭据 Secret → image ConfigMap → 镜像仓库 → `cluster create` → 4 阶段 → 验证 → 保留安装目录 | [workloadcluster/README.md](workloadcluster/README.md) |

## 重要提示

- **`ac adm alpha` 是 Technology Preview。** `ac adm alpha global create` 和 `ac adm alpha cluster create` 都属于 `ac adm alpha` 命令，Release Notes 标注为 Technology Preview。项目立项和合同中需要说明。
- **4.5 起不能从 Web Console 创建 HCS 集群。** Release Notes 的 Deprecations and Removals 写明该功能已移除，改用 `ac adm alpha cluster create`。
- **bootstrap 节点必须在 `global` 集群的 VPC 内。** 控制面 VIP 是该 VPC 内 ELB 的私网地址，bootstrap 节点在其他 VPC 时访问不到 `TCP/6443`，安装停在第 5 阶段。
- **真实 AK/SK、密码、私钥、kubeconfig 不得提交到本仓库。** 只提交模板；填好的 `install-config.yaml` 放在安装目录（不在仓库工作区内），`hcs-credential.env` 用完即删，已由 [.gitignore](.gitignore) 忽略。填好的环境参数表另行保存。例外：`global/install-config.yaml` 和 `global/mirror-registry-auth.txt`是本次 PoC 的测试专用输入，经仓库所有者明确授权入库，仅含测试凭据，其他环境不得复用。
- 镜像、flavor、可用区等按 HCS API 名称填写，不能填租户控制台的显示名；名称或凭据错误会让 `global` 安装停在第 4 阶段。
- Cluster Endpoint 是 provider 创建的 HCS ELB，每个集群预留 1 个 VIP、2 个 L4 地址、2 个 L7 地址；集群创建后不能更改。**ELB 由 provider 创建，不要预建 ELB 或绑定 VIP**。
- 安装目录是 `install-config.yaml`、`output/kubeconfig`、日志和业务集群自动生成的加密密钥的唯一副本，回收 bootstrap 节点前必须备份。
- 每个上传到 HCS 的镜像都要在 `global` 上登记 image ConfigMap：创建集群不读取它，但以后升级只能靠它找到镜像。
- 删除集群会删除持久盘和 raw 盘，数据不可恢复。
- **4.5.1 起，`ac adm alpha cluster destroy` 默认删除节点持久盘**（数据不可恢复）；在 HCS 上 `--reclaim-disks=false` 不受支持，命令会报错且不删除任何资源（见下方「版本对照」）。

YAML 约定：每个文件头注明来源 URL、放在哪台机器、用什么命令，以及「使用前必改」占位符和对应的环境参数表行名；字段注释中 `[必改]` 为必须替换的环境值，`[按需]` 为可选或有默认值。两套模板的网络使用项目预设，网段已错开。原文没有写的内容标为「文档未说明」，由本仓库推断的内容标为「推断」。

## 版本对照（4.5.1 相对 4.5.0）

docs.alauda.io 按次版本划分路径（`/container_platform/4.5/`），没有独立的 4.5.1 站点；4.5.1 是 4.5 文档内的一个补丁版本，其变化体现在 release notes 和版本对照表里。

| 项 | 4.5.0 | 4.5.1 |
|---|---|---|
| Kubernetes | v1.36.4-acp.3 | v1.36.4-acp.4 |
| containerd | 2.2.8-3 | 2.2.10-9 |
| etcd | v3.6.13-acp.5 | v3.6.13-acp.6 |

来源：https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html#version-mapping

**行为变更：`ac adm alpha cluster destroy` 的磁盘回收。** 4.5.1 起该命令默认删除每个节点的持久盘和 raw 盘（数据不可恢复）；在 HCS（以及 vSphere、DCS）上 `--reclaim-disks=false` 不受支持，命令会报错且不删除任何资源。详见 [workloadcluster/README.md 删除业务集群](workloadcluster/README.md#8-删除业务集群)。

其余 4.5.1 修复（不影响部署步骤）：节点清理后重新加入的 `MachineConfigPool` 不再卡在 Degraded；备份仓库（Velero `BackupStorageLocation`）正确同步到业务集群；`ac` 下载偶发 404 已修复。来源：https://docs.alauda.io/container_platform/4.5/overview/release_notes.html

## 文档说明

两份部署文档基于 docs.alauda.io 4.5（原文仓库 https://github.com/alauda/acp-docs@release-4.5，提交 593f4f9，获取日期 2026-12-04），按 4.5.1 核对（2026-12-22）。各文档末尾列出参考来源。本次现场参数于 2026-12-23 经 HCS 控制台截图与 kind 上 endpoint 实测逐项核实。

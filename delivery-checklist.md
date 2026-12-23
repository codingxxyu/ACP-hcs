# 交付检查单与部署流程（HCS）

> 部署执行文档：[global/README.md](global/README.md)（本次三节点单集群用第一部分，通用方案用第二部分）和 [workloadcluster/README.md](workloadcluster/README.md)。两份文档自包含可执行命令，本页不替代它们。

第 1 部分是给客户看的环境要求，逐项确认；第 2 部分是部署流程，按阶段执行。
[global/README.md](global/README.md) 与 [workloadcluster/README.md](workloadcluster/README.md) 是执行细节，本页是导读 + 环境满足性清单，每项注明出处小节和「谁负责」。

「谁负责」含义：
- **客户提供**：要客户开通/准备的，直接把该项转发给客户。
- **客户确认**：客户在自己平台上确认即可，不必开通新东西。
- **双方验证**：交付提出要求，客户开通后一起验证。
- **交付准备**：交付侧自己准备，不需要客户参与。

## 1. 环境检查单

结果栏：☐ 未确认 / ✅ 满足 / ❌ 不满足（需整改）

### 1.1 商务与版本前提

| # | 检查项 | 要求 | 谁负责 | 出处 |
|---|---|---|---|---|
| 1 | Customer Portal 下载通道 | 能下载安装包（Marketplace > Batch Download > Install）、Alauda OS 镜像、mirror-registry 包；或用 Violet CLI v4.2.13+ | 交付准备 | global 1.2 |
| 2 | 版本对齐 | ACP 4.5.1（Kubernetes v1.36.4-acp.4）；provider、Alauda OS 镜像、ACP 版本一致 | 交付准备 | global 1.4 |
| 3 | Technology Preview 风险已说明 | `ac adm alpha` 为 Technology Preview，立项与合同中需说明 | 交付准备 | global 页首 |
| 4 | 部署拓扑确认 | 1 个 `global` 管理业务集群，`global` 不跑业务负载 | 双方验证 | global 1.1 |
| 5 | 创建方式确认 | 4.5 起 HCS 集群只能 CLI 创建，Web Console 已移除 | 双方验证 | workload 页首 |

### 1.2 HCS 账号与权限（客户提供，双方验证）

**账号本身**（行名 HCS-01 ~ HCS-06）：

| # | 检查项 | 要求 | 出处 |
|---|---|---|---|
| 1 | Access Key / Secret Key | 已创建并安全传递（My Settings > Access Keys） | global 1.5 |
| 2 | projectID | 资源空间 ID（My Settings > Resource Spaces），不是显示名 | global 1.5 |
| 3 | region | API 值；租户管理员在界面查不到，向 HCS 管理员获取 | global 1.5 |
| 4 | externalGlobalDomain / schema | 平台访问域名（不带 scheme）；https（默认）或 http | global 1.5 |

**权限清单**（转发给客户 IAM 管理员）。原文未说明所需权限范围，下表按部署过程涉及的操作推导（推断）：`ac` 用该账号的 AK/SK 在目标 region 创建、管理和删除集群资源。授权可用 HCS 各服务的系统策略，或按「资源 + 操作」自定义；策略名以 HCS 实际为准。

| # | 资源 | 需要的操作 | 建议授权（HCS 系统策略） | 部署中的用途 |
|---|---|---|---|---|
| 1 | ECS 实例 | 创建、删除、查询 | ECS FullAccess | 创建控制面/worker 节点、扩缩容、替换节点、删除集群 |
| 2 | 云服务器组 | 创建、删除、查询 | 通常包含在 ECS 权限中 | `controlPlaneHA`（每个集群 1 个） |
| 3 | EVS 磁盘 | 创建、删除、挂载、卸载、查询 | EVS FullAccess | 系统盘、数据盘；替换节点时持久盘重新挂载；删除集群时清理磁盘 |
| 4 | ELB（负载均衡） | 创建、删除、查询、监听器/后端服务器组管理 | ELB FullAccess | 控制面 ELB：VIP + L4/L7 监听（6443/11780/11443/2379/443） |
| 5 | 镜像（IMS） | 查询（只读） | IMS ReadOnlyAccess | 按镜像名（HCS-07/08）创建节点 |
| 6 | ECS flavor、可用区 | 查询（只读） | 随 ECS 权限 | 按 API 名称选择 flavor（HCS-09/10）和可用区（HCS-11/12） |
| 7 | VPC、子网、安全组 | 查询（只读） | VPC ReadOnlyAccess | `ac` 不创建这些对象，但按名称解析 ID、创建网卡、引用安全组 |

**补充说明**（跟客户解释权限时常用）：

- **VPC、子网、安全组（含规则）、镜像、flavor：用客户现有的，账号只需只读。** `ac` 不创建也不删除它们；删除集群时它们保留。安全组放行规则由客户按 1.4 的端口清单配置，`ac` 不修改。
- **ELB 不用客户自建**：provider 会用该账号创建控制面 ELB（VIP + 2 个 L4 + 2 个 L7 监听），所以 ELB 需要写权限；但 VIP / L4 / L7 的 IP 由客户**提前预留空闲 IPv4**（参数表 NET-04 ~ NET-09），确保这些地址不被别的系统占用。
- **删除集群时**，`ac` 删除自己创建的 ECS、EVS、ELB、云服务器组；VPC、子网、安全组、镜像、flavor 全部保留。

**双方验证方法**（权限开通后一起做，任一步失败把报错给客户 IAM 管理员补权限）：

1. 用该 AK/SK 在目标 region 实测：创建 → 查询 → 删除：1 台 ECS、1 块 EVS（含挂载/卸载）、1 个 ELB、1 个云服务器组。
2. 按名称能查询到：目标镜像、目标 flavor、目标可用区、集群 VPC 及其子网和安全组。
3. 全部通过才算权限就绪。

### 1.3 配额与资源（客户确认，交付核对）

按模板默认值（3 控制面 + 3 worker，无 raw 盘、无附加网卡）推算；实际以填好的 `install-config.yaml` 为准，扩容计划要额外预留。

| # | 资源 | 每集群 | 两集群合计 | 出处 |
|---|---|---|---|---|
| 1 | ECS 实例 | 6 | 12 | global 1.7 |
| 2 | EVS 磁盘（个数） | 控制面每节点 5 块、worker 每节点 4 块，共 27 | 54 | global 1.7 |
| 3 | EVS 数据盘容量 | 1860 GiB + 系统盘（`rootDisk.sizeGiB` × 节点数） | 3720 GiB + 系统盘 | global 1.7 |
| 4 | ELB | 1（含 VIP + 2×L4 + 2×L7） | 2 | global 1.7 |
| 5 | Server group | 1（controlPlaneHA 默认启用） | 2 | global 1.7 |
| 6 | 静态 IPv4 | 11（节点 6 + VIP 1 + L4 2 + L7 2） | 22 + bootstrap 1 | global 1.7 |
| 7 | 扩容余量 | 按客户业务负载规划预留（见 1.7）；节点逐台替换不需要额外 IP（`maxSurge: 0`） | — | global 1.7 |

### 1.4 网络（客户放行，双方验证）

| # | 检查项 | 要求 | 出处 |
|---|---|---|---|
| 1 | VPC 与安全组 | 一个 VPC、一个安全组；集群用到的每个子网都在该 VPC，节点互通 | global 1.5 |
| 2 | **bootstrap 节点在集群 VPC 内** | 否则访问不到控制面 VIP 的 `TCP/6443`（VPC 内 ELB 私网地址），安装停在第 5 阶段 | global 1.3 |
| 3 | HCS API 端点放行 | bootstrap 与集群节点 → `ecs/evs/vpc.<region>.<externalGlobalDomain>:443` | global 1.6 |
| 4 | IAM 端点放行 | → `iam-apigateway-proxy.<externalGlobalDomain>:443`（schema 为 http 时 `80`） | global 1.6 |
| 5 | 平台访问放行 | 用户/运维 → 平台访问地址（`global` VIP）`443`；ELB → 控制面节点 `6443/11780/11443/2379/443` | global 1.6 |
| 6 | 集群内流量 | 节点间 Node Ports 与 Pod/Service 流量不得按端口过滤；DNS `53`、NTP `123` 放行，节点时间同步 | global 1.6 |
| 7 | CIDR 不重叠 | 节点网段不与 podCIDR `100.100.10.0/24`、serviceCIDR `100.100.20.0/24`、joinCIDR `100.64.0.0/16` 重叠，业务集群依次为 `100.100.30.0/24`、`100.100.40.0/24`、`100.65.0.0/16`。核对路由和 /24 容量 | global 1.1 |
| 8 | 完整矩阵 | 其余端口明细见 [global/README.md 1.6](global/README.md#16-网络连通性)（含节点端口） | global 1.6 |

### 1.5 镜像与仓库（客户提供资源，交付操作）

| # | 检查项 | 要求 | 出处 |
|---|---|---|---|
| 1 | 镜像仓库 | 外部仓库已就绪并上传目标版本完整 payload（依次执行 all 和 necessary）；**4.5 新安装不支持平台内置 Registry** | global 1.2 |
| 2 | 离线方案（无仓库时） | bootstrap 节点兼作 mirror-registry（500 GB、数据目录放 LVM），**安装后该节点不能回收** | global 1.2、1.3 |
| 3 | Alauda OS 镜像 | 已上传 HCS，格式 `qcow2`，记下镜像名；镜像携带 Core Package 的 Kubernetes 版本；CPU 基线 `x86-64-v2` | global 1.2、1.4 |
| 4 | ARM 节点 | 按 x86 配置的 2 倍（至少 1.5 倍）；混合 x86/aarch64 节点池时每个 image ConfigMap 都要设置 `architecture` | global 1.4 |

### 1.6 bootstrap 节点与执行环境（客户提供，交付自检）

| # | 检查项 | 要求 | 出处 |
|---|---|---|---|
| 1 | 规格 | x86_64：4 核 8 GB、300 GB 以上磁盘；arm64：6 核 12 GB（推荐 8 核 16 GB） | global 1.3 |
| 2 | 静态 IP | 安装期间不变 | global 1.3 |
| 3 | 系统自检 | root 运行；swap 关闭；无 containerd/dockerd；`/etc/cni` 不存在；`resolv.conf` 最多 2 个 nameserver 且非回环；AppArmor（Ubuntu）禁用。自检命令见 [global/README.md 1.3](global/README.md#13-bootstrap-节点) | global 1.3 |
| 4 | IAM 可达 | `nc -vz iam-apigateway-proxy.<externalGlobalDomain> 443` 输出 open（http 时查 80） | global 1.3 |
| 5 | workload 执行机 | 另需一台能访问平台访问地址、已 `ac login` 的机器（业务集群部署用它，不需要 bootstrap） | workload 页首 |

### 1.7 负载与容量（双方讨论）

| # | 检查项 | 要求 | 出处 |
|---|---|---|---|
| 1 | global 节点规格 | 取决于纳管集群数量（本项目纳管 1 个，x86 基线每台 8 核 16 GB，扩展另计）；扩展组件需要额外资源 | global 1.4 |
| 2 | 业务负载规模 | 客户业务负载 → worker 组数、flavor、磁盘大小（参数表 GW/WW 行） | global 1.1 |
| 3 | 专用节点池 | 监控/日志/ingress 是否要专用节点池（按 Infra Nodes 规划角色标签和污点） | workload 1.1 |
| 4 | 平台证书与域名 | 平台访问地址解析到 VIP；受信证书（PEM 或 PKCS#12，不含 CA 链）或平台自签名（CL-01、CL-05 ~ CL-08） | global 1.1 |

### 1.8 交付物核对（交付准备，出发前）

| # | 检查项 | 要求 |
|---|---|---|
| 1 | 环境参数表 | 两份（global + workload）已填写，单独保存，**不入库** |
| 2 | 安装包 | Core Package + ACP Common Aligned Extensions + Agnostic Extensions 已下载（同一版本、同一架构）；**Agnostic 不复制进 `plugins/`** |
| 3 | 镜像与工具 | Alauda OS 镜像、mirror-registry 包（离线时）已下载；解压包内 `res/<arch>/ac` 可用 |
| 4 | 本仓库 | 已 clone；YAML 模板按文件名编号顺序使用 |
| 5 | 排期预期 | 各阶段耗时原文未说明，实际取决于 HCS 资源创建速度和网络；给客户排期前建议先实测单台 ECS 创建耗时（global 8 个阶段、workload 4 个阶段） |

## 2. 部署流程

### 2.1 总览

```text
 阶段 0          阶段 1            阶段 2          阶段 3          阶段 4          阶段 5
 交付准备   →    前置准备     →    global 部署  →   平台收尾   →   workload 部署 →   验收移交
 （出发前）      （客户环境）      （交付执行）      （交付执行）     （交付执行）      （双方）
 检查单+参数表    VPC/安全组/子网   解压包→安装目录   扩展包发布      凭据 Secret      备份归档
 下载安装包      镜像上传/配额     填 install-config 镜像 ConfigMap  image ConfigMap  演示/培训
                仓库 payload      create→8 阶段   （可选）MHC     填 install-config
                bootstrap 节点    验证→备份        （可选）节点组    create→4 阶段
```

### 2.2 阶段 0：交付准备（交付侧，出发前完成）

1. **环境检查单**：把第 1 部分拆成两份——1.2（账号权限）、1.3（配额）、1.4（网络）、1.6（bootstrap 节点）转发客户准备，1.1、1.8 自己准备，1.7（负载）约客户开会确认。
2. **填环境参数表**：两份（global、workload）全部行名过一遍，「必改」行必须有值；密码、AK/SK 单独保存，不入库。
3. **下载安装包**：Core Package、Aligned Extensions、Agnostic Extensions（同一版本同一架构）、Alauda OS `qcow2` 镜像、mirror-registry 包（离线时）。
4. **准备给客户的资料**：本页 1.2 权限清单、1.4 端口放行清单、1.6 bootstrap 节点需求、1.3 配额数字。
5. **排期**：先请客户实测单台 ECS 创建耗时，据此估算每个集群的 create 时长。

完成标志：检查单 1.1、1.8 全绿，参数表与安装包齐。

### 2.3 阶段 1：前置准备（客户侧为主，交付验证）

1. **HCS 资源**（客户）：创建 VPC、安全组、子网，预留静态 IP；按 1.4 放行端口；按 1.3 确认配额。
2. **账号权限**（客户 + 交付）：按 1.2 开通权限，一起跑实测清单。
3. **镜像上传**（客户）：Alauda OS `qcow2` 上传 HCS，记录镜像名。
4. **镜像仓库**（交付）：先准备有推送和拉取权限的外部仓库；或离线时在 bootstrap 节点装 mirror-registry（[global/01-mirror-registry-auth.txt.example](global/01-mirror-registry-auth.txt.example)）。
5. **bootstrap 节点**（客户提供虚拟机 + 交付自检）：按 1.6 规格和自检命令逐项过。

完成标志：权限实测通过；镜像/子网/安全组按名称可查；bootstrap 自检通过、IAM 端点可达；仓库 `/v2/` 返回 200/401。

### 2.4 阶段 2：global 部署（交付执行）

按 [global/README.md](global/README.md) 步骤 1-9，每步做什么：

1. 解压 Core Package，Aligned Extensions 复制进 `plugins/`（Agnostic 不复制）。进入 installer 依次上传 all 和 necessary，确认均成功，详见 [global/README.md 仓库准备与上传](global/README.md#upload)。
2. 建安装目录 `<install-dir>`。
3. 把 [global/02-install-config.yaml](global/02-install-config.yaml) 复制为 `<install-dir>/install-config.yaml`，按参数表填值，`chmod 600`。
4. （可选）`ac adm alpha global manifests --dir <install-dir> --provider hcs` 渲染检查，确认占位符无残留。
5. `ac adm alpha global create --dir <install-dir> --provider hcs`。
6. `ac adm alpha global status` 监控 8 个阶段全部完成。
7. 按 global/README 步骤 8 的验证命令逐条对照预期结果。
8. 备份安装目录（install-config、manifests/、output/kubeconfig、logs/ 的唯一副本）。

完成标志：8 个阶段全部完成、验证命令全部符合预期、安装目录已备份。

### 2.5 阶段 3：平台收尾（交付执行）

1. **扩展包发布**：Agnostic 和 Aligned Extensions 的 Operator 通过 Violet 发布（[global/README.md 发布扩展](global/README.md#publish)）。
2. **镜像登记**：为 `global` 的镜像（HCS-07）在 `global` 上登记 image ConfigMap（用 [global/02-hcs-image-configmap.yaml.example](global/02-hcs-image-configmap.yaml.example)，推断：原文要求每个 HCS 集群都需要）。
3. （可选）MachineHealthCheck（[global/03](global/03-machinehealthcheck-control-plane.yaml)、[04](global/04-machinehealthcheck-worker.yaml)）、新增节点组（[global/05](global/05-new-worker-group.yaml)）。

完成标志：扩展发布成功；image ConfigMap 的 `HCS-VM-TEMPLATE` 列含本集群镜像名。

### 2.6 阶段 4：workload 部署（交付执行）

按 [workloadcluster/README.md](workloadcluster/README.md) 步骤 1-9：

1. **凭据 Secret**：[workloadcluster/01-hcs-credential.env.example](workloadcluster/01-hcs-credential.env.example) → `hcs-credential.env` 填值 → `ac create secret generic … --from-env-file` → 删除 env 文件。
2. **image ConfigMap**：为业务集群镜像（HCS-08）登记（[workloadcluster/02-hcs-image-configmap.yaml.example](workloadcluster/02-hcs-image-configmap.yaml.example)，IMG-01 ~ IMG-07）。
3. **镜像仓库**：默认继承 `global` 仓库（检查 `public-registry-credential` 的 `registry` 键）；专用仓库则先传 payload，再按 [workloadcluster/03-registry-credential-secret.yaml.example](workloadcluster/03-registry-credential-secret.yaml.example) 创建 Secret（REG-05 ~ REG-08）。
4. 把 [workloadcluster/04-install-config.yaml](workloadcluster/04-install-config.yaml) 复制为 `<install-dir>/install-config.yaml` 填值。
5. （可选）`ac adm alpha cluster manifests` 渲染检查。
6. `ac adm alpha cluster create --dir <install-dir> --provider hcs`。
7. 监控 4 个阶段全部完成。
8. 按 workloadcluster/README 步骤 8 的验证命令逐条对照。
9. 保留安装目录（含自动生成的加密密钥的唯一副本）。

完成标志：4 个阶段全部完成、验证命令全部符合预期、安装目录已保留。

### 2.7 阶段 5：验收移交（双方）

1. **归档**：两个安装目录 + 两份参数表备份到客户指定位置。
2. **演示**：控制台登录、创建 namespace 和测试负载、扩缩容/新增节点组操作。
3. **培训**：日常运维入口（控制台、`ac`）、备份恢复位置、升级找镜像的 image ConfigMap 机制。
4. **交接**：本仓库、参数表、安装目录位置一并移交；提醒 Technology Preview 与删除集群丢盘风险（4.5.1 起默认，HCS 上不能关闭）。

完成标志：客户能独立登录控制台并创建负载；归档位置确认。

### 2.8 关键提示

- **最容易卡住的点**：bootstrap 不在集群 VPC（第 5 阶段停）；IAM 端点不通（预检失败）；账号权限不足（资源创建失败）；仓库 payload 不完整（安装中或安装后拉镜像失败）。
- 修改运行中的集群不要重跑 `create`；`create` 只用于创建（global 第 6 节、workload 第 6 节）。
- 删除集群会删除持久盘和 raw 盘（4.5.1 起默认，HCS 上不能关闭），数据不可恢复。
- 安装目录是 `install-config.yaml`、kubeconfig、日志和自动生成的加密密钥的唯一副本，每步完成后立即备份。

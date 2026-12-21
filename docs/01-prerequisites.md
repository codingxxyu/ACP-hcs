# 前置条件检查表

部署拓扑：1 套 `global` 集群 + 1 个业务（workload）集群，都在 Huawei Cloud Stack（HCS）上，节点运行 Alauda OS，由 HCS Provider 创建。本页逐项列出开始 [global/README.md](../global/README.md) 之前必须就绪的条件；每项的取值记在 [02-environment-plan.md](02-environment-plan.md)（括号中为行名）。

`ac` 不会创建本页列出的任何 HCS 对象（VPC、子网、安全组及规则、镜像、flavor、业务集群凭据 Secret）。删除集群时这些对象也保留。

## 1. 规划决策

- [ ] 部署架构为 Multi-Cluster：一个 `global` 管理业务集群，`global` 不跑业务负载。
- [ ] 平台访问地址：解析到 `global` 控制面 VIP 的域名，或 VIP 本身（CL-01）。
- [ ] 证书：为平台访问地址准备受信证书和私钥（PEM 证书 + 私钥，或不含 CA 链的 PKCS#12 包；密钥为 RSA 或 ECDSA），或使用平台生成的自签名证书（CL-05 ~ CL-08）。
- [ ] 额外访问地址：仅当有业务集群访问不到平台访问地址，或要用 VIP 打开控制台时准备；`ac` 不会自动加入控制面 VIP（CL-04）。
- [ ] 集群网络：Alauda OS 默认 `podCIDR: 10.199.0.0/16`、`serviceCIDR: 10.96.0.0/12`、`joinCIDR: 100.64.0.0/16`，仅当与节点网络重叠时修改；三者互不重叠（NET-10 ~ NET-12、NET-30 ~ NET-32）。
- [ ] 节点角色：是否需要平台节点隔离（`deployMode: base`，仅 `global`，GCP-02 / GW-03）；业务集群如需专用节点池（监控、日志、ingress），按 Infra Nodes 文档规划角色标签和污点，`install-config.yaml` 不设置它们。
- [ ] 控制面 3 个节点。只有一个控制面节点的集群仅用于测试，不能升级（GCP-01、WCP-01）。

## 2. 安装包与镜像仓库

- [ ] 下载同一版本、同一 CPU 架构的 Core Package、ACP Common Aligned Extensions、ACP Common Agnostic Extensions。
- [ ] 准备外部平台镜像仓库，并上传目标版本的完整 payload（REG-01 ~ REG-03）。4.5 新安装不支持平台内置 Registry。

上传 payload（在 bootstrap 节点上，进入解压出的安装包目录；REGISTRY_ADDRESS 取 REG-01，匿名仓库不设用户名/密码）：

```bash
export REGISTRY_ADDRESS=<host>:<port>   # REG-01，不带 scheme 和 /v2/
export REGISTRY_USERNAME=<user>         # REG-02；匿名仓库不设置
export REGISTRY_PASSWORD=<password>     # REG-03；匿名仓库不设置
res/upload.sh all                       # 上传目标版本完整 payload
# res/upload.sh necessary               # 或：只上传目标版本必需的最小集
```

上传步骤见 https://docs.alauda.io/container_platform/4.5/install/prepare/external-platform-image-registry.html#prepare-the-target-version-payload 。
- [ ] 从 Customer Portal 的 OS 下载页下载本版本发布的 Alauda OS 镜像，按节点架构选择，格式选 `qcow2`。

## 3. bootstrap 节点

临时机器，运行 `ac` 和安装期间的 bootstrap 集群，不加入 `global` 集群。安装完成后可回收（兼作 mirror-registry 时除外），回收前先备份安装目录。

- [ ] **位于 `global` 集群所在 VPC 内**（NET-01）。安装期间它访问控制面 VIP 的 `TCP/6443`；VIP 是该 VPC 内 ELB 的私网地址，其他 VPC 中的 bootstrap 节点访问不到，安装停在第 5 阶段。
- [ ] 硬件（x86_64 最低）：4 核、8 GB 内存、300 GB 以上磁盘（供解压 Core Package 的目录和 `/var/cpaas` 使用）。arm64 最低 6 核 12 GB，推荐 8 核 16 GB。
- [ ] 若兼作 mirror-registry：最低 4 核 8 GB、500 GB（300 GB 安装 + 200 GB 仓库数据），推荐 8 核 16 GB；数据目录放在 LVM 上；安装后不能回收。
- [ ] 静态 IP，安装期间不变。
- [ ] 任意 64 位 Linux，有 Bash 和 `root`，并满足 `setup.sh` 的检查：
  - [ ] 以 `root` 运行 `ac`。
  - [ ] 关闭 swap：`swapon -s` 无输出，`/etc/fstab` 无未注释的含 `swap` 的行。
  - [ ] 若装有 AppArmor（如 Ubuntu），已禁用：`apparmor` 服务未 active 也未 enabled，`/sys/module/apparmor/parameters/enabled` 不是 `Y`。
  - [ ] 未安装容器运行时：`PATH` 中没有 `containerd` 和 `dockerd`。
  - [ ] `/etc/cni` 不存在。
  - [ ] `/etc/resolv.conf` 存在，最多 2 个 `nameserver`，除 `127.0.0.53` 外不能是回环地址。
- [ ] 若使用自有证书，证书文件已放在 bootstrap 节点上（绝对路径写入 CL-05 ~ CL-07）。

快速自检（命令取自上述条件）：

```bash
id -u                                   # 0
swapon -s                               # 无输出
grep -v '^\s*#' /etc/fstab | grep swap  # 无输出
command -v containerd dockerd           # 无输出
ls -d /etc/cni                          # No such file or directory
grep -c '^nameserver' /etc/resolv.conf  # 不大于 2
```

## 4. 节点规格与 Alauda OS 镜像

| 项目 | 要求 |
|---|---|
| `global` 节点规格 | Multi-Cluster：3 个控制面节点，CPU/内存取决于纳管集群数量（见 https://docs.alauda.io/container_platform/4.5/configure/scalability/evaluating_global.html ，副本未包含）。ARM 节点（如 Kunpeng 920）按 x86 配置的 2 倍，至少 1.5 倍。扩展组件需要额外资源 |
| HCS 上的规格 | 由 flavor 决定，节点组上的 `cpuCore`、`memoryGiB` 会被拒绝 |
| CPU 基线 | x86_64 节点的 CPU 必须支持 `x86-64-v2` |
| OS 变体 | Alauda OS M55（`m55`）、KO（`ko`）、KU（`ku`）均支持；变体代码是镜像名的一部分，如 `alaudaos-45.m55.<timestamp>-0` |
| 镜像格式 | `qcow2` |
| 版本匹配 | 基础设施 provider、Alauda OS 镜像、ACP 版本一致。ACP 4.5 对应 Kubernetes 1.36。镜像中 Kubernetes、containerd、etcd 的版本对照表在副本中为组件占位符，文档未说明，见 https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html#version-mapping |
| 混合架构 | 同一集群可混合 x86_64 与 aarch64 节点池；此时每个 image ConfigMap 都必须设置 `architecture` |

版本对照（取自 Version Mapping；image ConfigMap 的 `<kubernetes-version>` / `<etcd-tag>` 按 4.5.1 列填写）：

| 组件 | 4.5.0 | 4.5.1 |
|---|---|---|
| Kubernetes | v1.36.4-acp.3 | v1.36.4-acp.4 |
| containerd | 2.2.8-3 | 2.2.10-9 |
| etcd | v3.6.13-acp.5 | v3.6.13-acp.6 |

来源：https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html#version-mapping

## 5. HCS 侧通用条件（两个集群都需要）

- [ ] **HCS API 凭据**（HCS-01 ~ HCS-06）：`accessKey`、`secretKey`（**My Settings** > **Access Keys**）；`projectID`（**My Settings** > **Resource Spaces** 中的资源空间 ID，不是显示名）；`region`（API 值，租户管理员在界面中查不到，向 HCS 管理员获取）；`externalGlobalDomain`（不带 scheme）；`schema`（`https` 默认，或 `http`）。所需权限范围文档未说明。
- [ ] **镜像已上传**：把 Alauda OS `qcow2` 上传到 HCS，记下上传时起的确切名称（HCS-07、HCS-08）。镜像架构与 flavor 一致；`global` 的镜像携带 Core Package 的 Kubernetes 版本，业务集群的镜像携带 `ac` 将安装的 Kubernetes 版本。
- [ ] **flavor**：控制面和每个 worker 节点组的 ECS flavor，按 API 名称（HCS-09、HCS-10）。租户控制台可能看不到 API 值，向 HCS 管理员获取。
- [ ] **可用区**（如需指定）：API 名称，确认可用；provider 拒绝 HCS 未返回的名称，不可用的可用区中 ECS 创建失败（HCS-11、HCS-12）。
- [ ] **VPC、安全组、子网**：一个 VPC 和一个安全组（作用于所有节点）；集群用到的每个子网（节点子网，以及 ELB、附加网卡、节点组单独使用的子网）都属于该 VPC，并使集群节点互通（NET-01 ~ NET-09、NET-21 ~ NET-29）。
- [ ] **安全组规则**：放行节点之间的端口和 Pod/Service 流量，以及 ELB 转发到控制面节点的端口（见第 6 节）。Alauda OS 节点的主机防火墙规则由平台维护，无需手工配置。
- [ ] **EVS 磁盘类型** `SSD`、`SAS` 或 `SATA` 在目标可用区可用（HCS-13 ~ HCS-16）。
- [ ] **ELB 地址**：每个集群 1 个控制面 VIP、恰好 2 个 L4 地址、恰好 2 个 L7 地址，都是空闲 IPv4（NET-04 ~ NET-09、NET-24 ~ NET-29）。不需要自备负载均衡器。
- [ ] **节点地址与主机名**：每个节点 1 个空闲静态 IPv4、每块附加网卡 1 个、1 个主机名。HCS 节点只用静态地址。主机名为 DNS-1123 subdomain（小写字母、数字、`-`、`.`；以字母或数字开头和结尾；最多 253 字符），集群内唯一；需要 `hostname -f` 返回 FQDN 时用带点形式（GCP-13 ~ GCP-15、GW-13 ~ GW-15、WCP-13 ~ WCP-15、WW-13 ~ WW-15）。
- [ ] **配额**：实例、EVS 磁盘、ELB、server group 的配额已确认（估算见第 9 节）。

## 6. 网络连通性

所有端口为 TCP，除非另有说明。

| 源 | 目的 | 端口 | 用途 | 何时需要 |
|---|---|---|---|---|
| 运维人员 | bootstrap 节点 | `22` | 执行安装 | 安装期间 |
| bootstrap 节点、`global` 节点 | `ecs.<region>.<externalGlobalDomain>`、`evs.<region>.<externalGlobalDomain>`、`vpc.<region>.<externalGlobalDomain>` | `443`（与 `schema` 无关） | 通过 HCS API 管理资源 | 始终 |
| bootstrap 节点、运行 `ac` 的机器 | `iam-apigateway-proxy.<externalGlobalDomain>` | `443`；`schema` 为 `http` 时 `80` | HCS IAM 端点 | 始终 |
| bootstrap 节点 | `global` VIP | `6443` | `ac` 和 Cluster API 访问 Cluster Endpoint | 安装期间 |
| bootstrap 节点、正在创建的 `global` 节点 | 外部镜像仓库（REG-01） | 仓库地址中的端口 | 拉取平台镜像 | 安装期间 |
| `global` ELB | `global` 控制面节点 | `6443`、`11780`、`11443`、`2379`、`443` | provider 为每个端口创建 ELB 监听，安全组需放行 | 始终 |
| 业务集群 ELB | 业务集群控制面节点 | `6443`、`11780` | 同上 | 始终 |
| 用户、运维、外部系统；业务集群节点 | 平台访问地址 / `global` VIP | `443` | Web 控制台、平台 API、Kubernetes API、镜像仓库访问 | 始终 |
| 用户 | 平台访问地址 | `80` | HTTP 访问 | 仅启用 HTTP 时（不推荐） |
| `global` 节点 | `global` VIP | `6443` | API server | 始终 |
| `global` 节点 | 业务集群 VIP | `6443`、`11780` | 管理业务集群、平台流量（如监控） | 始终 |
| 业务集群所有节点 | 本集群 VIP | `6443` | kubelet 和组件访问 API server | 始终 |
| 每个集群的所有节点 | 同集群其他节点 | Node Ports 及 Pod/Service 流量 | 集群内部流量；Pod/Service 流量不得按端口过滤 | 始终 |
| 所有节点、bootstrap 节点 | DNS 服务器 | `53` UDP/TCP | 名称解析 | 始终 |
| 所有节点 | NTP 服务器 | `123` UDP | 时间同步 | 始终 |
| 每个集群的所有节点 | 该集群使用的镜像仓库 | 仓库地址中的端口 | 拉取镜像 | 始终 |

> **`11443`（原文不一致，保留提示）**：通信矩阵的 HCS 一节写明 provider 为 `global` 集群的 ELB 创建 `11443` 监听；同一页又写明 `11443` 只在集群使用平台内置 Registry 时使用，而 ACP 4.5 新装不部署内置 Registry。新装 `global` 上 `11443` 监听是否实际承载流量，原文未说明。本仓库按原文放行该端口。

Node Ports 明细见 [communication_matrix.md](../reference/source-docs-en/install/prepare/communication_matrix.md)（Node Ports 一节）。

## 7. global 集群额外需要

- [ ] HCS 凭据直接写入 [global/install-config.yaml](../global/install-config.yaml) 的 `provider.hcs.credential`，由 `ac` 渲染为 `global-credential` Secret；`credentialRef` 会被拒绝。
- [ ] bootstrap 节点（第 3 节）。
- [ ] Core Package 已上传到 bootstrap 节点（安装步骤中解压）。
- [ ] 平台管理员密码：8–32 字符，含字母、数字和 `!#$%&()*+=?@^_~-` 中的符号（CL-03）。
- [ ] SSH 公钥（CL-09）。

## 8. 业务集群额外需要

- [ ] **Provider**：`global` 上已安装 **Alauda Container Platform Cluster Bootstrap Provider** 和 **Alauda Container Platform Infrastructure Provider for Huawei Cloud Stack**。用 `ac` 安装在 HCS 上的 `global` 已具备两者。
- [ ] **`ac` 登录**：运行 `ac` 的机器能以平台管理员登录 `ac login https://<platform-address> --name <session-name>`（CL-01、EXE-05）。
- [ ] **HCS 凭据 Secret**：在 `global` 的 `cpaas-system` 中创建（[workload/README.md 步骤 1](../workload/README.md#步骤-1-在-global-上创建-hcs-凭据-secret)，CL-15）。
- [ ] **image ConfigMap**：每个上传到 HCS 的镜像都在 `global` 上登记一个 image ConfigMap。创建集群不读取它，但以后平台升级只能从这些 ConfigMap 找到各 Kubernetes 版本的镜像，缺少时升级找不到镜像（[workload/README.md 步骤 2](../workload/README.md#步骤-2-为镜像登记-image-configmap)，模板见 [workload/hcs-image-configmap.yaml.example](../workload/hcs-image-configmap.yaml.example)）。
- [ ] **镜像仓库选择**：继承 `global` 的仓库（默认），或专用仓库（REG-04、REG-05）。创建后不能更换。
- [ ] **集群名**：DNS-1123 subdomain，最多 63 字符，不能是 `global`，不能以 `global-` 开头（CL-11）。
- [ ] **CIDR**：Pod/Service/join CIDR 不与主机网络、同一 `global` 下其他集群的 CIDR 重叠（NET-30 ~ NET-32）。
- [ ] **网络**：`global` 节点和运行 `ac` 的机器能访问 HCS 服务端点和 IAM 端点；`global` 节点能访问业务集群 VIP 的 `6443`、`11780`。

## 9. 配额估算（推算）

原文只要求确认实例、EVS 磁盘、ELB、server group 的配额，未给出数值。下表按模板默认值推算（每个集群 3 控制面 + 3 worker，无 raw 盘、无附加网卡），实际以填好的 `install-config.yaml` 为准：

| 资源 | 计算方式 | 每个集群 | 两个集群合计 |
|---|---|---|---|
| ECS 实例 | 控制面 `replicas` + 各 worker 组 `replicas` | 6 | 12 |
| EVS 磁盘（个数） | 控制面每节点：系统盘 1 + ephemeral 3 + `var-cpaas` 1；worker 每节点：系统盘 1 + ephemeral 2 + `var-cpaas` 1 | 3×5 + 3×4 = 27 | 54 |
| EVS 数据盘容量 | 控制面每节点 320 GiB，worker 每节点 300 GiB，另加系统盘 `rootDisk.sizeGiB` × 节点数 | 1860 GiB + 系统盘 | 3720 GiB + 系统盘 |
| ELB | 每个集群 1 个 | 1 | 2 |
| Server group | `controlPlaneHA.enabled: true`（默认）时每个集群 1 个 | 1 | 2 |
| 静态 IPv4 | 节点数 ×（1 + 附加网卡数）+ VIP 1 + L4 2 + L7 2 | 11 | 22（另加 bootstrap 节点 1 个） |

节点逐台替换（`maxSurge: 0`），替换不需要额外 IP。

## 10. 架构要点（规划时参考）

**global 与业务集群的关系**：`global` 运行平台服务并管理业务集群。用 `ac` 安装在 HCS 上的 `global` 已运行 Cluster Bootstrap Provider 和 HCS Provider（控制器 `cluster-api-provider-hcs-manager`），可直接创建 HCS 业务集群。业务集群由 `global` 的 `cpaas-system` 中的 Cluster API 对象描述；`global` 自身的对象也在它自己的 `cpaas-system` 中。按集群管理模型属于 Installer-Provisioned Infrastructure（IPI）。

| 对比项 | `global` 集群 | 业务集群 |
|---|---|---|
| 创建命令 | `<extract-dir>/res/<arch>/ac adm alpha global create --dir <install-dir> --provider hcs` | `ac adm alpha cluster create --dir <install-dir> --provider hcs` |
| 在哪里运行 | 临时 bootstrap 节点（必须在集群 VPC 内） | 已 `ac login` 到平台（平台管理员）的机器 |
| HCS 凭据 | 内联写在 `provider.hcs.credential`，渲染为 `global-credential` Secret；`credentialRef` 被拒绝 | 预先在 `global` 的 `cpaas-system` 中创建 Secret，用 `credentialRef` 引用；`ac` 不创建也不删除它 |
| `install-config.yaml` 结构 | `global`、`cluster`、`provider.hcs`、`controlPlane`、`computes`；支持 `deployMode` | `cluster`（含 `clusterName`）、`provider.hcs`、`controlPlane`、`computes`、`credentialRef`；没有 `global` 段和 `deployMode` |
| 渲染对象名前缀 | `global-` | `<cluster-name>-` |
| `create` 何时返回 | 安装完成后 | 对象应用后即返回；加 `--wait` 等待 |
| 进度查看 | `ac adm alpha global status`（8 个阶段） | `ac adm alpha cluster status --cluster <cluster-name>`（4 个阶段） |
| 删除 | `ac adm alpha global destroy --kubeconfig <install-dir>/output/kubeconfig` | `ac adm alpha cluster destroy --dir <install-dir>` 或 `--cluster <cluster-name>` |

**HCS 相关对象**（`infrastructure.cluster.x-k8s.io/v1beta1`）：`HCSCluster`（VPC、子网清单、安全组、控制面 ELB、`controlPlaneHA`、`identityRef`）、`HCSMachineTemplate`（镜像、flavor、可用区、系统盘、临时盘，`configPoolRef`）、`HCSMachineConfigPool`（每节点主机名、网卡与 IP、持久盘、raw 盘）、`HCSMachine`（单台 ECS）。Cluster API 对象：`Cluster`、`KubeadmControlPlane`、`MachineDeployment`、`KubeadmConfigTemplate`、`Machine`。HCS API 参考页在副本中只有组件占位符，字段明细文档未说明；可在集群中用 `ac explain` 查看（如 `ac explain hcsmachineconfigpools.spec.configs.persistentDisks`）。

**节点替换与创建后固定的内容**：

- Alauda OS 节点不做原地升级；Kubernetes 或 Alauda OS 版本变化时每个节点被替换为新虚拟机，一次一台（`global` 同样）。
- 创建后不能更改：Cluster Endpoint 的模式和地址；集群使用的镜像仓库；已有持久盘的布局（如大小）。
- 每个节点组都要声明标准磁盘：`var-lib-containerd`、`var-lib-kubelet`、`var-cpaas`，控制面另有 `var-lib-etcd`，格式化为 xfs 挂到 `/var/lib/containerd`、`/var/lib/kubelet`、`/var/cpaas`、`/var/lib/etcd`。

| 数据 | 节点被替换时 |
|---|---|
| 节点自身磁盘上的数据，如 `hostPath` 卷、本地 PV（池管理持久盘除外） | 不保留；需保留的数据放到 CSI 存储或池管理持久盘 |
| 池管理持久盘上的数据，如 `/var/cpaas` | 替换节点接管被替换节点的池条目时保留 |
| 外部存储，如 CSI 卷 | 不受影响 |

## 参考来源

- https://docs.alauda.io/container_platform/4.5/install/alauda_os/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/overview.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/reference.html
- https://docs.alauda.io/container_platform/4.5/install/prepare/planning.html
- https://docs.alauda.io/container_platform/4.5/install/prepare/communication_matrix.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/reference.html
- https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/huawei-cloud-stack.html
- https://docs.alauda.io/container_platform/4.5/upgrade/overview.html
- https://docs.alauda.io/container_platform/4.5/overview/cluster-management-models.html

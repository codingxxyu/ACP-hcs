# 部署业务集群（workload）

> **Technology Preview**：`ac adm alpha cluster create` 属于 `ac adm alpha` 命令，Release Notes 标注为 Technology Preview。4.5 起 HCS 业务集群不能从 Web Console 创建（Release Notes 的 Deprecations and Removals 写明该功能已移除）。

`ac` 从一个 `install-config.yaml` 渲染 Cluster API 和 HCS 对象，应用到 `global` 集群，并报告创建阶段。所有对象位于 **`global` 集群**的 `cpaas-system`；机器由 `global` 上的 HCS Provider 创建和维护。不需要 bootstrap 节点。

前置：`global` 集群已按 [global/README.md](../global/README.md) 部署并验证。

## 文件

| 文件 | 用途 |
|---|---|
| [install-config.yaml](install-config.yaml) | 完整模板，复制到该集群的 `<install-dir>` 后填写 |
| [hcs-credential.env.example](hcs-credential.env.example) | HCS 凭据模板；复制为 `hcs-credential.env`（被 `.gitignore` 忽略）后创建凭据 Secret |
| [hcs-image-configmap.yaml.example](hcs-image-configmap.yaml.example) | image ConfigMap 模板：为每个上传到 HCS 的镜像登记，供平台升级定位镜像 |
| [machinehealthcheck-control-plane.yaml](machinehealthcheck-control-plane.yaml) | 控制面 MachineHealthCheck，创建完成后需要自动修复不健康控制面节点时用（见「部署后运维」） |
| [machinehealthcheck-worker.yaml](machinehealthcheck-worker.yaml) | worker MachineHealthCheck，创建完成后用（见「部署后运维」） |
| [new-worker-group.yaml](new-worker-group.yaml) | 新增 worker 节点组的四个对象，创建后需要独立地址、flavor 或可用区的 worker 时用（见「部署后运维」） |

原文没有给出 YAML 的对象：HCS 凭据 Secret 本身（原文用 env 文件 + 命令创建）、image ConfigMap、RegistryCredential Secret。本仓库不提供它们的 YAML，下文给出原文的做法和地址。

## 部署总览

```text
              HCS（同一 region）业务集群 VPC
 ┌─────────────────────────────────────────────┐
 │ ELB：VIP + 2×L4 + 2×L7（provider 创建）       │
 │   └─ 3 × 控制面节点（<cluster-name>-control-plane）│
 │ 3 × worker 节点（<cluster-name>-worker）     │
 └─────────────────────────────────────────────┘
```

| 阶段 | 做什么 | 在哪里执行 |
|---|---|---|
| ① 前提 | 逐项检查第 1 节；填写第 2 节环境参数表 | HCS 控制台、已 `ac login` 的机器 |
| ② 部署 | 第 3 节步骤 1-9：凭据 Secret → image ConfigMap → 镜像仓库 → 填 `install-config.yaml` →（可选）渲染检查 → `create` → 监控 4 个阶段 → 验证 → 保留安装目录 | 已 `ac login` 的机器 |
| ③ 运维 | 扩缩容、新增节点组、替换节点、MachineHealthCheck、删除（第 6、7、8 节） | 已 `ac login` 的机器 |

节点数为模板默认值，按第 2 节参数表调整。出问题查第 9 节排障。

## 1. 前提

`ac` 不会创建本页列出的任何 HCS 对象（VPC、子网、安全组及规则、镜像、flavor、凭据 Secret）。删除集群时这些对象也保留。每项的取值填入第 2 节「环境参数表」（括号中为行名）。

- [ ] `global` 集群已按 [global/README.md](../global/README.md) 部署并验证。
- [ ] 运行 `ac` 的机器已以平台管理员登录：

  ```bash
  ac login https://<platform-address> --name <session-name>   # EXE-05；<platform-address> 取 CL-01
  ac config use-cluster global
  ```

- [ ] `global` 上已有两个 provider（用 `ac` 安装在 HCS 上的 `global` 已具备）：

  ```bash
  ac get moduleconfigs | grep cluster-api-provider
  ```

  **预期结果**：列出 Alauda Container Platform Cluster Bootstrap Provider 和 Alauda Container Platform Infrastructure Provider for Huawei Cloud Stack。

### 1.1 规划决策

- [ ] 业务集群名：DNS-1123 subdomain，最多 63 字符，不能是 `global`，不能以 `global-` 开头（CL-11）。
- [ ] 集群网络：Alauda OS 默认 `podCIDR: 10.199.0.0/16`、`serviceCIDR: 10.96.0.0/12`、`joinCIDR: 100.64.0.0/16`；三者互不重叠，且不与主机网络、同一 `global` 下其他集群的 CIDR 重叠（NET-30 ~ NET-32）。与 `global` 的默认值相同时两个集群的 CIDR 相同；原文是否要求与 `global` 自身错开未单独说明，规划时按不重叠处理最稳妥。
- [ ] 控制面 3 个节点。只有一个控制面节点的集群仅用于测试，不能升级（WCP-01）。
- [ ] 镜像仓库方式：继承 `global` 的仓库（默认），或专用仓库（REG-04 / REG-05）。创建后不能更换。
- [ ] 如需专用节点池（监控、日志、ingress），按 Infra Nodes 文档规划角色标签和污点，`install-config.yaml` 不设置它们。

### 1.2 HCS 侧通用条件

- [ ] **HCS API 凭据**（HCS-01 ~ HCS-06）：`accessKey`、`secretKey`（**My Settings** > **Access Keys**）；`projectID`（**My Settings** > **Resource Spaces** 中的资源空间 ID，不是显示名）；`region`（API 值，租户管理员在界面中查不到，向 HCS 管理员获取）；`externalGlobalDomain`（不带 scheme）；`schema`（`https` 默认，或 `http`）。所需权限范围文档未说明。业务集群用另一个 HCS 账号时在 `hcs-credential.env` 中填另一组值；原文对是否与 `global` 共用账号没有要求。
- [ ] **镜像已上传**：把 Alauda OS `qcow2` 上传到 HCS，记下上传时起的确切名称（HCS-08）。镜像架构与 flavor 一致；业务集群的镜像携带 `ac` 将安装的 Kubernetes 版本。
- [ ] **flavor**：控制面和每个 worker 节点组的 ECS flavor，按 API 名称（HCS-10）。租户控制台可能看不到 API 值，向 HCS 管理员获取。
- [ ] **可用区**（如需指定）：API 名称，确认可用；provider 拒绝 HCS 未返回的名称，不可用的可用区中 ECS 创建失败（HCS-12）。
- [ ] **VPC、安全组、子网**：一个 VPC 和一个安全组（作用于所有节点）；集群用到的每个子网（节点子网，以及 ELB、附加网卡、节点组单独使用的子网）都属于该 VPC，并使集群节点互通（NET-21 ~ NET-29）。
- [ ] **安全组规则**：放行节点之间的端口和 Pod/Service 流量，以及 ELB 转发到控制面节点的端口（见 1.3）。Alauda OS 节点的主机防火墙规则由平台维护，无需手工配置。
- [ ] **EVS 磁盘类型** `SSD`、`SAS` 或 `SATA` 在目标可用区可用（HCS-14、HCS-16）。
- [ ] **ELB 地址**：1 个控制面 VIP、恰好 2 个 L4 地址、恰好 2 个 L7 地址，都是空闲 IPv4（NET-24 ~ NET-29）。不需要自备负载均衡器。
- [ ] **节点地址与主机名**：每个节点 1 个空闲静态 IPv4、每块附加网卡 1 个、1 个主机名。HCS 节点只用静态地址。主机名为 DNS-1123 subdomain（小写字母、数字、`-`、`.`；以字母或数字开头和结尾；最多 253 字符），集群内唯一；需要 `hostname -f` 返回 FQDN 时用带点形式（WCP-13 ~ WCP-15、WW-13 ~ WW-15）。
- [ ] **配额**：实例、EVS 磁盘、ELB、server group 的配额已确认。按模板默认值（3 控制面 + 3 worker，无 raw 盘、无附加网卡）推算：ECS 实例 6；EVS 磁盘 3×5 + 3×4 = 27；EVS 数据盘 1860 GiB + 系统盘（`rootDisk.sizeGiB` × 6）；ELB 1；server group 1（`controlPlaneHA` 默认启用）；静态 IPv4 11。实际以填好的 `install-config.yaml` 为准。

### 1.3 网络连通性（业务集群相关）

所有端口为 TCP，除非另有说明。`global` 安装期间的行已随 [global/README.md](../global/README.md) 完成，这里只列业务集群创建和运行需要的：

| 源 | 目的 | 端口 | 用途 | 何时需要 |
|---|---|---|---|---|
| `global` 节点、运行 `ac` 的机器 | `ecs.<region>.<externalGlobalDomain>`、`evs.<region>.<externalGlobalDomain>`、`vpc.<region>.<externalGlobalDomain>` | `443`（与 `schema` 无关） | 通过 HCS API 管理资源 | 始终 |
| 运行 `ac` 的机器 | `iam-apigateway-proxy.<externalGlobalDomain>` | `443`；`schema` 为 `http` 时 `80` | HCS IAM 端点（`create` 预检） | 创建期间 |
| 业务集群 ELB | 业务集群控制面节点 | `6443`、`11780` | provider 为每个端口创建 ELB 监听，安全组需放行 | 始终 |
| 用户、运维、外部系统；业务集群节点 | 平台访问地址 / `global` VIP | `443` | Web 控制台、平台 API、Kubernetes API、镜像仓库访问 | 始终 |
| `global` 节点 | 业务集群 VIP | `6443`、`11780` | 管理业务集群、平台流量（如监控） | 始终 |
| 业务集群所有节点 | 本集群 VIP | `6443` | kubelet 和组件访问 API server | 始终 |
| 每个集群的所有节点 | 同集群其他节点 | Node Ports 及 Pod/Service 流量 | 集群内部流量；Pod/Service 流量不得按端口过滤 | 始终 |
| 所有节点 | DNS 服务器 | `53` UDP/TCP | 名称解析 | 始终 |
| 所有节点 | NTP 服务器 | `123` UDP | 时间同步 | 始终 |
| 业务集群所有节点 | 该集群使用的镜像仓库 | 仓库地址中的端口 | 拉取镜像 | 始终 |

Node Ports 明细见 https://docs.alauda.io/container_platform/4.5/install/prepare/communication_matrix.html （Node Ports 一节）。

### 1.4 业务集群额外需要

- [ ] **Provider**：`global` 上已安装 Alauda Container Platform Cluster Bootstrap Provider 和 Alauda Container Platform Infrastructure Provider for Huawei Cloud Stack。用 `ac` 安装在 HCS 上的 `global` 已具备两者。
- [ ] **HCS 凭据 Secret**：在 `global` 的 `cpaas-system` 中创建（第 3 节步骤 1，CL-15）。
- [ ] **image ConfigMap**：每个上传到 HCS 的镜像都在 `global` 上登记一个 image ConfigMap。创建集群不读取它，但以后平台升级只能从这些 ConfigMap 找到各 Kubernetes 版本的镜像，缺少时升级找不到镜像（第 3 节步骤 2）。
- [ ] **镜像仓库选择**：继承 `global` 的仓库（默认），或专用仓库（REG-04、REG-05）。创建后不能更换。
- [ ] **网络**：`global` 节点能访问业务集群 VIP 的 `6443`、`11780`。

## 2. 环境参数表（部署前填写）

交付时先填这张表，再用表里的值替换 YAML 占位符。表中「对应位置」`W:` 指 [install-config.yaml](install-config.yaml)，其他文件写出文件名。

- 「必改」行必须填写；「按需」行有默认值或可选，不填即用默认值或不启用。
- 本表含密码和 AK/SK。填好的表不要提交到仓库，按项目要求另行保存；仓库中只保留空表。
- 获取方式、约束见第 1 节；字段含义见 YAML 行注释和第 4 节改值说明。
- `global` 集群的部署参数（EXE-01 ~ EXE-03、HCS-07/09/11/13/15、NET-01 ~ NET-12、CL-01 ~ CL-10/16、REG-01 ~ REG-03、GCP、GW）在 [global/README.md 环境参数表](../global/README.md#2-环境参数表部署前填写)。

### 执行环境

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| EXE-04 | workload `<install-dir>` | 运行 `ac` 的机器上该业务集群的安装目录（必改） | 每个集群一个目录 | 命令 `--dir <install-dir>` | |
| EXE-05 | `<session-name>` | `ac login` 的会话名（必改） | 自定 | `ac login https://<platform-address> --name <session-name>` | |

### HCS 平台

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| HCS-01 | HCS Access Key | **My Settings** > **Access Keys**（必改） | `<access-key>` | [hcs-credential.env.example](hcs-credential.env.example): `accessKey` | |
| HCS-02 | HCS Secret Key | 同上，安全传递（必改） | `<secret-key>` | env: `secretKey` | |
| HCS-03 | Project ID | **My Settings** > **Resource Spaces** 中的资源空间 ID，不是显示名（必改） | `<project-id>` | env: `projectID` | |
| HCS-04 | Region | region 的 API 值，租户界面查不到，向 HCS 管理员获取（必改） | `<region>` | env: `region` | |
| HCS-05 | externalGlobalDomain | HCS 外部域名，不带 scheme（必改） | `<domain>` | env: `externalGlobalDomain` | |
| HCS-06 | IAM schema | IAM 端点协议（按需） | `https`（默认）/ `http` | env: `schema` | |
| HCS-08 | workload 镜像名 | 上传 Alauda OS `qcow2` 后在 HCS 中的确切名称；携带 `ac` 将安装的 Kubernetes 版本（必改） | 变体代码是镜像名的一部分，如 `alaudaos-45.m55.<timestamp>-0` | W: `provider.hcs.imageName`（`<image-name>`） | |
| HCS-10 | workload 默认 flavor | ECS flavor 的 API 名称（必改） | `<flavor-name>` | W: `provider.hcs.flavorName` | |
| HCS-12 | workload 默认可用区 | 可用区 API 名称；不填取 HCS 报告的第一个（按需） | `<az>` | W: `provider.hcs.availabilityZone`（注释） | |
| HCS-14 | workload 系统盘 | `sizeGiB` 必改，大于 0；`type` 按需 | `type: SSD`，`sizeGiB: <root-disk-gib>` | W: `provider.hcs.rootDisk.type`、`.sizeGiB` | |
| HCS-16 | workload 数据盘类型 | 数据盘和持久盘的 EVS 类型（按需） | `SSD`（默认）/ `SAS` / `SATA` | W: `provider.hcs.diskType` | |

### 网络

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| NET-21 | VPC | 已存在的 VPC（必改） | `<vpc-name>` | W: `provider.hcs.network.vpcName` | |
| NET-22 | 安全组 | 作用于所有节点，规则见 1.3（必改） | `<security-group>` | W: `provider.hcs.network.securityGroupName` | |
| NET-23 | 节点子网 | 主网卡默认子网（必改） | `<primary-subnet>` | W: `provider.hcs.network.subnetName` | |
| NET-24 | 控制面 VIP | VIP 子网内空闲 IPv4；`global` 节点需能访问其 `6443`、`11780`（必改） | `<control-plane-vip>` | W: `provider.hcs.elb.vipAddress` | |
| NET-25 | VIP 子网 | 默认 NET-23（按需） | `<vip-subnet-name>` | W: `provider.hcs.elb.vipSubnetName`（注释） | |
| NET-26 | ELB L4 地址 ×2 | 恰好 2 个互不相同的空闲 IPv4（必改） | `<l4-ip-1>`, `<l4-ip-2>` | W: `provider.hcs.elb.l4.ips` | |
| NET-27 | L4 子网 | 默认 NET-23（按需） | `<subnet-name>` | W: `provider.hcs.elb.l4.subnetName`（注释） | |
| NET-28 | ELB L7 地址 ×2 | 恰好 2 个互不相同的空闲 IPv4（必改） | `<l7-ip-1>`, `<l7-ip-2>` | W: `provider.hcs.elb.l7.ips` | |
| NET-29 | L7 子网 | 默认 NET-23（按需） | `<subnet-name>` | W: `provider.hcs.elb.l7.subnetName`（注释） | |
| NET-30 | Pod CIDR | 不与主机网络、同一 `global` 下其他集群的 CIDR 重叠；是否含 `global` 自身原文未单独说明（按需） | `10.199.0.0/16`（默认） | W: `cluster.network.podCIDR` | |
| NET-31 | Service CIDR | 同上（按需） | `10.96.0.0/12`（默认） | W: `cluster.network.serviceCIDR` | |
| NET-32 | join CIDR | 同上（按需） | `100.64.0.0/16`（默认） | W: `cluster.network.kubeOVN.joinCIDR` | |

### 平台与集群

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| CL-11 | 业务集群名 | DNS-1123 subdomain，最多 63 字符，不能是 `global` 或以 `global-` 开头（必改） | `<cluster-name>` | W: `cluster.clusterName`；本目录各 YAML 与命令的 `<cluster-name>` | |
| CL-12 | 业务集群 SSH 公钥 | 节点 `boot` 用户（必改） | `<ssh-public-key>` | W: `cluster.sshKeys` | |
| CL-13 | 业务集群 NTP | 为空时用镜像的时间配置（按需） | `[]`（默认） | W: `cluster.ntpServers` | |
| CL-14 | 业务集群加密密钥 | 16/24/32 字节 aescbc 密钥的 base64；不填则生成并只保存在 `manifests/`（按需） | `<encryption-key>` | W: `cluster.encryptionProviderConfig`（注释） | |
| CL-15 | HCS 凭据 Secret 名 | `global` 的 `cpaas-system` 中（必改） | `<credential-secret-name>` | W: `credentialRef.name`；`ac create secret generic <credential-secret-name>` | |

### 镜像仓库

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| REG-04 | 业务集群仓库方式 | 继承 `global` 仓库（默认），或专用仓库；创建后不能更换（按需） | 继承 / 专用 | W: 是否启用 `cluster.registrySecretRef` | |
| REG-05 | 专用仓库凭据 Secret 名 | 仅 REG-04 选专用仓库时；最多 63 字符（按需） | `<registry-secret-name>` | W: `cluster.registrySecretRef.name`（注释） | |

### workload 控制面

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| WCP-01 | 控制面节点数 | `1` 或 `3` 及以上奇数；单节点仅测试、不能升级（按需） | `3`（模板） | W: `controlPlane.replicas` | |
| WCP-03 | controlPlaneHA | server group 策略（按需） | 启用、`soft-anti-affinity`（默认） | W: `provider.hcs.controlPlaneHA`（注释） | |
| WCP-04 | 控制面 flavor 覆盖 | 不同于 HCS-10 时填写（按需） | `<flavor-name>` | W: `controlPlane.hcs.flavorName`（注释） | |
| WCP-05 | 控制面可用区 | 所有控制面节点在同一可用区（按需） | `<az>` | W: `controlPlane.hcs.availabilityZone`（注释） | |
| WCP-06 | 控制面子网覆盖 | （按需） | `<subnet-name>` | W: `controlPlane.hcs.subnetName`（注释） | |
| WCP-07 | 控制面系统盘覆盖 | 需同时写 `type` 和 `sizeGiB`（按需） | `<root-disk-gib>` | W: `controlPlane.hcs.rootDisk`（注释） | |
| WCP-08 | ephemeral 盘大小 | `var-lib-containerd` / `var-lib-kubelet` / `var-lib-etcd`（按需） | `100` / `100` / `20` GiB | W: `controlPlane.disks.ephemeral[].sizeGiB` | |
| WCP-09 | `var-cpaas` 大小 | `10`–`32768`（按需） | `100` GiB | W: `controlPlane.disks.persistent[].sizeGiB` | |
| WCP-10 | raw 盘 | 名称与大小 `10`–`32768`（按需） | `data-001` / `50` | W: `controlPlane.disks.rawDisks`（注释） | |
| WCP-11 | 控制面磁盘类型覆盖 | （按需） | `SSD` | W: `controlPlane.disks.hcs.type`（注释） | |
| WCP-12 | 附加网卡子网 | （按需） | `<additional-subnet>` | W: `controlPlane.network.additions[].hcs.subnetName`（注释） | |
| WCP-13 | 控制面节点 0 | 主机名 / 主网卡 IPv4（必改） | `<cp-0-hostname>` / `<cp-0-ip>` | W: `controlPlane.hosts[0]` | |
| WCP-14 | 控制面节点 1 | 同上（必改） | `<cp-1-hostname>` / `<cp-1-ip>` | W: `controlPlane.hosts[1]` | |
| WCP-15 | 控制面节点 2 | 同上（必改） | `<cp-2-hostname>` / `<cp-2-ip>` | W: `controlPlane.hosts[2]` | |
| WCP-16 | 附加网卡 IP | 每节点每块附加网卡一个，按顺序（按需） | `[<cp-0-nic2-ip>]` | W: `controlPlane.hosts[].additionalIps` | |
| WCP-17 | 控制面 MHC 名称 | （按需，创建后） | `<control-plane-machinehealthcheck-name>` | [machinehealthcheck-control-plane.yaml](machinehealthcheck-control-plane.yaml): `metadata.name` | |

### workload worker

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| WW-01 | 节点组名 | DNS-1123 label；`control-plane` 保留（按需） | `worker`（模板） | W: `computes[].name` | |
| WW-02 | worker 节点数 | 不能为负（按需） | `3`（模板） | W: `computes[].replicas` | |
| WW-04 | worker flavor 覆盖 | （按需） | `<flavor-name>` | W: `computes[].hcs.flavorName`（注释） | |
| WW-05 | worker 可用区 | 一个节点组只在一个可用区（按需） | `<az>` | W: `computes[].hcs.availabilityZone`（注释） | |
| WW-06 | worker 子网覆盖 | （按需） | `<subnet-name>` | W: `computes[].hcs.subnetName`（注释） | |
| WW-07 | worker 系统盘覆盖 | （按需） | `<root-disk-gib>` | W: `computes[].hcs.rootDisk`（注释） | |
| WW-08 | ephemeral 盘大小 | `var-lib-containerd` / `var-lib-kubelet`（按需） | `100` / `100` GiB | W: `computes[].disks.ephemeral[].sizeGiB` | |
| WW-09 | `var-cpaas` 大小 | （按需） | `100` GiB | W: `computes[].disks.persistent[].sizeGiB` | |
| WW-10 | raw 盘 | （按需） | `data-001` / `50` | W: `computes[].disks.rawDisks`（注释） | |
| WW-11 | worker 磁盘类型覆盖 | （按需） | `SSD` | W: `computes[].disks.hcs.type`（注释） | |
| WW-12 | 附加网卡子网 | （按需） | `<additional-subnet>` | W: `computes[].network.additions[].hcs.subnetName`（注释） | |
| WW-13 | worker 节点 0 | 主机名 / IPv4（必改） | `<worker-0-hostname>` / `<worker-0-ip>` | W: `computes[].hosts[0]` | |
| WW-14 | worker 节点 1 | 同上（必改） | `<worker-1-hostname>` / `<worker-1-ip>` | W: `computes[].hosts[1]` | |
| WW-15 | worker 节点 2 | 同上（必改） | `<worker-2-hostname>` / `<worker-2-ip>` | W: `computes[].hosts[2]` | |
| WW-16 | 附加网卡 IP | （按需） | `[<worker-0-nic2-ip>]` | W: `computes[].hosts[].additionalIps` | |
| WW-17 | worker MHC 名称 | （按需，创建后） | `<machinehealthcheck-name>` | [machinehealthcheck-worker.yaml](machinehealthcheck-worker.yaml): `metadata.name` | |
| WW-18 | 新节点组名 | 创建后新增节点组时（按需） | `<new-group>` | [new-worker-group.yaml](new-worker-group.yaml): 各对象 `metadata.name` | |
| WW-19 | 新节点组节点数 | （按需） | `<replicas>` | 同上 `MachineDeployment.spec.replicas` | |
| WW-20 | 新节点组节点 | 每节点主机名 / IP（按需） | `<worker-hostname-1>` / `<worker-ip-1>` | 同上 `HCSMachineConfigPool.spec.configs[]` | |
| WW-21 | 新节点组子网 | 须在 `HCSCluster <cluster-name>` 的 `spec.network.subnets` 中（按需） | `<subnet-name>` | 同上 `configs[].networks[].subnetName` | |
| WW-22 | 新节点组磁盘类型 | （按需） | `<disk-type>` | 同上 `persistentDisks[].type`、`rootVolume.type`、`dataVolumes[].type` | |
| WW-23 | 新节点组镜像 | 取自已有组机器模板（按需） | `<vm-image-name>` | 同上 `HCSMachineTemplate.spec.template.spec.imageName` | |
| WW-24 | 新节点组 flavor | API 名称（按需） | `<instance-flavor>` | 同上 `.flavorName` | |
| WW-25 | 新节点组可用区 | API 名称（按需） | `<availability-zone>` | 同上 `.availabilityZone` | |
| WW-26 | 新节点组 SSH 公钥 | 以已有 bootstrap 模板为准（按需） | `<ssh-public-key>` | 同上 `KubeadmConfigTemplate` `users[].sshAuthorizedKeys` | |
| WW-27 | Kubernetes 版本 | 从已有 `MachineDeployment` 读出（按需） | `<kubernetes-version>` | 同上 `MachineDeployment.spec.template.spec.version` | |

### image ConfigMap

每个上传到 HCS 的镜像都要在 `global` 集群 `cpaas-system` 登记一个 image ConfigMap（每镜像一个，每种架构一个）。字段来自 [hcs-image-configmap.yaml.example](hcs-image-configmap.yaml.example) 的占位符，用途见第 3 节步骤 2。

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| IMG-01 | OS 变体 | 镜像名的一部分（必改） | `m55` / `ko` / `ku` | 模板 `metadata.name` 的 `<os>` | |
| IMG-02 | 架构（名称中） | 名称中 `x86_64` 写作 `x86-64`（必改） | `x86-64` / `aarch64` | 模板 `metadata.name` 的 `<arch-in-name>` | |
| IMG-03 | ACP 版本 | 制作该镜像所用 Alauda OS 镜像的 ACP 版本（必改） | `v4.5.1` | 模板 `metadata.name` 的 `v<acp-version>`；label `cpaas.io/distribution-version` | |
| IMG-04 | 镜像名 | HCS 中的镜像名，须等于 label 值（必改） | global 用 HCS-07，业务集群用 HCS-08 | 模板 label `cpaas.io/hcs-vm-template` | |
| IMG-05 | Kubernetes 版本 | 该 ACP 版本的 Kubernetes 版本（必改） | `v1.36.4-acp.4`（4.5.1） | 模板 `data.kubernetesVersion` | |
| IMG-06 | etcd tag | 该 ACP 版本的 etcd tag（必改） | `v3.6.13-acp.6`（4.5.1） | 模板 `data.etcdTag` | |
| IMG-07 | 架构 | 节点架构（必改） | `x86_64` / `aarch64` | 模板 `data.architecture` | |

`<os>`（IMG-01）取镜像名的变体代码；`<image-name>`（IMG-04）是该镜像在 HCS 中的完整名称，label `cpaas.io/hcs-vm-template` 的值必须等于它。`<kubernetes-version>`（IMG-05）、`<etcd-tag>`（IMG-06）取自 Version Mapping 的 4.5.1 列（https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html#version-mapping ）。

## 3. 部署步骤

命令中的 `<install-dir>`（EXE-04）、`<session-name>`（EXE-05）、`<credential-secret-name>`（CL-15）见第 2 节环境参数表。安装目录不要放在本仓库的工作区内，以免把密码和 kubeconfig 提交到 Git。

### 步骤 1. 在 global 上创建 HCS 凭据 Secret

业务集群通过名称引用 `global` 集群 `cpaas-system` 中的凭据 Secret，自身不保存内联凭据。

1. 从模板生成 env 文件（去掉注释行；`ac` 是否忽略 `--from-env-file` 中以 `#` 开头的行原文未说明，本仓库辅助命令）：

   ```bash
   grep -v '^#' workload/hcs-credential.env.example > hcs-credential.env
   ```

2. 在编辑器中填入 HCS-01 ~ HCS-06，不要在 shell 提示符下输入（shell 会把 secret key 记进历史）。每行 `key=value`，不要加引号（`ac` 会把引号当作值的一部分）；值中可以含 `=`，只有每行第一个 `=` 分隔键和值。
3. 创建 Secret 并删除文件（原文命令）：

   ```bash
   chmod 600 hcs-credential.env
   ac config use-cluster global
   ac create secret generic <credential-secret-name> -n cpaas-system --from-env-file=hcs-credential.env
   rm -f hcs-credential.env
   ```

**检查**：

```bash
ac -n cpaas-system get secret <credential-secret-name>
```

**预期结果**：Secret 存在。

- 不要用 `ac apply` 创建或更新该 Secret（会把 secret key 存进 `kubectl.kubernetes.io/last-applied-configuration` 注解）。
- 以后修改值：把新值写在文件的 `stringData` 下，执行 `ac patch secret <credential-secret-name> -n cpaas-system --type=merge --patch-file=<file>`。原文没有给出该文件的 YAML。
- `ac` 不创建也不删除该 Secret；一个 Secret 可供多个集群使用，名称不需要与集群名一致；在所有引用它的集群删除前保留。

### 步骤 2. 为镜像登记 image ConfigMap

上传镜像到 HCS 的同时，在 `global` 上为每个镜像登记一个 ConfigMap。创建集群不读取这些 ConfigMap，但平台升级只能从它们获知各 Kubernetes 版本的镜像（ACP 无法发现 HCS 项目中的镜像）；不登记，以后升级找不到镜像。原文写明「每个 HCS 集群都需要」，包括用 YAML 创建的集群。

模板见本仓库 [hcs-image-configmap.yaml.example](hcs-image-configmap.yaml.example)（4.5.1 生成器输出的逐字内容）。操作为：

1. 复制 `hcs-image-configmap.yaml.example` 为 `hcs-image-configmap.yaml`，按文件头「使用前必改」清单填值（占位符 IMG-01 ~ IMG-07）。
2. 先执行 `ac config use-cluster global`，再 `ac apply -f hcs-image-configmap.yaml`。每种架构一个 ConfigMap。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: hcs-vm-template-<os>-<arch-in-name>-v<acp-version>   # 如 hcs-vm-template-m55-x86-64-v4.5.1
  namespace: cpaas-system
  labels:
    cpaas.io/hcs-vm-template: "<image-name>"                 # 值 = HCS 中的镜像名
    cpaas.io/distribution-version: "v<acp-version>"
data:
  kubernetesVersion: "<kubernetes-version>"                  # 4.5.1 = v1.36.4-acp.4
  etcdTag: "<etcd-tag>"                                      # 4.5.1 = v3.6.13-acp.6
  architecture: "<architecture>"                             # x86_64 或 aarch64
```

| 项目 | 内容 |
|---|---|
| 记录的内容 | 镜像名；制作镜像所用 Alauda OS 镜像的 ACP 版本；该 ACP 版本的 Kubernetes 版本和 etcd tag；架构 |
| 标签 | `cpaas.io/hcs-vm-template`（值 = HCS 中的镜像名）、`cpaas.io/distribution-version`（ACP 版本） |
| 名称 | `hcs-vm-template-<os>-<arch-in-name>-v<acp-version>`，名称中 `x86_64` 写作 `x86-64` |
| 占位符 | `<os>`（`m55`/`ko`/`ku`）；`<acp-version>`（如 `v4.5.1`）；`<kubernetes-version>`、`<etcd-tag>` 取自 Version Mapping（4.5.1 = v1.36.4-acp.4 / v3.6.13-acp.6）；`<architecture>` 为 `x86_64` 或 `aarch64` |
| 数量规则 | 每个镜像一个；每种架构一个；每个 ACP 版本每种架构只登记一个镜像；保留早期 ACP 版本的 ConfigMap |
| 混合架构 | 混合 x86_64 与 aarch64 节点池的集群，每个 image ConfigMap 都必须设置 `architecture` |

`global` 自身使用的镜像（HCS-07）：该要求写在业务集群前置条件页，`global` 的安装页没有提到。按「每个 HCS 集群都需要」理解，`global` 的镜像也应登记（推断，原文未对 `global` 单独说明）。HCS-07 与 HCS-08 是同一个镜像时只登记一次。

**检查**：

```bash
ac config use-cluster global
ac -n cpaas-system get cm -l cpaas.io/hcs-vm-template -L cpaas.io/hcs-vm-template
```

**预期结果**：有 ConfigMap 的 `HCS-VM-TEMPLATE` 列等于你的镜像名。没有时创建它。

### 步骤 3. 确认镜像仓库

创建前选定（REG-04），创建后不能更换仓库凭据（可以更新凭据中的地址）。

| 选项 | 配置 | 适用 |
|---|---|---|
| 继承 `global` 的仓库（默认） | `install-config.yaml` 中保持 `cluster.registrySecretRef` 为注释 | 业务集群访问 `global` 仓库的吞吐和可用性可接受 |
| 专用仓库 | 在 `global` 的 `cpaas-system` 中创建 RegistryCredential Secret，并在 `cluster.registrySecretRef` 中引用 | 业务集群在其他区域或网段，需要就近拉取；需平台 v4.4.0 或以上 |

**默认方式的检查**：`public-registry-credential` 的 `registry` 键（即使仓库无需认证，该键也必须存在）：

```bash
ac config use-cluster global
ac get secret public-registry-credential -n cpaas-system \
  -o jsonpath='{.data.registry}' | base64 -d; echo
```

**预期结果**：输出 `global` 的仓库地址（如 `<host>:<port>`）。否则联系技术支持。

**仅在选择专用仓库时**：

1. 平台不会往专用仓库复制镜像：创建前自行上传目标版本的 ACP Core 和计划安装的所有扩展包。仓库内容不全时集群仍会 `Ready`，之后平台 Pod 才出现 `ImagePullBackOff`，且绑定无法更改。在业务集群节点所在网络检查：

   ```bash
   export DEDICATED_REGISTRY="<registry-host>:<port>"
   curl -sk "https://${DEDICATED_REGISTRY}/v2/" -o /dev/null -w '%{http_code}\n'
   ```

   输出 `200` 或 `401` 时继续。
2. 创建 RegistryCredential Secret（名称 REG-05）。原文要求：带标签 `capi.cpaas.io/provider=registry-credential`；有 `registry` 键（地址不带 scheme 和 `/v2/`）；`username`、`password` 同时设置或同时省略。创建步骤在 Create a Registry Credential（https://docs.alauda.io/container_platform/4.5/workload_clusters/how_to/create_registry_credential.html ），Secret 的 YAML 原文未给出。
3. 在步骤 4 中取消 `install-config.yaml` 的 `registrySecretRef` 注释块，`name` 填 REG-05，`namespace` 保持 `cpaas-system`。

绑定覆盖平台在业务集群上安装和管理的组件（如 Kube-OVN 和下发的平台模块）；不覆盖 kubeadm 管理的镜像（kube-apiserver、kube-controller-manager、kube-scheduler、etcd、CoreDNS、kube-proxy，由 Alauda OS 镜像预置）、pause 镜像和业务负载镜像。

### 步骤 4. 复制并修改 install-config.yaml

1. 为该集群建安装目录（EXE-04），复制模板并设为私有：

   ```bash
   mkdir -p <install-dir>
   cp workload/install-config.yaml <install-dir>/install-config.yaml
   chmod 600 <install-dir>/install-config.yaml
   ```

2. 按文件头「使用前必改」清单和每行的 `[必改]` / `[按需]` 标记，用第 2 节环境参数表中的值替换。各字段含义见第 4 节 [install-config.yaml 改值说明](#4-install-configyaml-改值说明)；第二网卡、raw 盘、节点组单独放置的写法见 [启用可选拓扑](#启用可选拓扑)。
3. `credentialRef.name` 填步骤 1 的 Secret 名（CL-15）。

**检查**：没有遗留占位符（本仓库辅助命令，只查非注释部分）：

```bash
grep -nE '^[^#]*<[^>]+>' <install-dir>/install-config.yaml
```

**预期结果**：无输出。文件中不能出现 `global` 段和 `deployMode`，出现会被拒绝。

### 步骤 5. （可选）渲染 manifests 检查

```bash
ac config use-cluster global
ac adm alpha cluster manifests --dir <install-dir> --provider hcs
```

**预期结果**：`<install-dir>/manifests/` 中每个对象一个文件（见 [渲染出的对象](#5-渲染出的对象)），不应用任何对象。

### 步骤 6. 创建集群

```bash
ac config use-cluster global
ac adm alpha cluster create --dir <install-dir> --provider hcs
```

- `ac` 先检查平台的 Kubernetes 和 Kube-OVN 版本、provider、镜像仓库、凭据 Secret 及其 IAM 端点；任一检查失败则不做变更，错误给出原因。
- 执行前确认凭据正确，镜像、flavor、可用区、VPC、子网、安全组名称正确。
- 不需要设置 Kubernetes、etcd、Kube-OVN 版本：`ac` 安装平台支持的最新 Kubernetes 版本（`kube-public/base-component-version` ConfigMap 的默认条目）及匹配的 etcd tag，并打印 `Pinning Kubernetes <version>, etcd <tag>`；Kube-OVN 版本取自 `global` 的 Kube-OVN 插件。镜像（HCS-08）必须携带该 Kubernetes 版本。
- `create` 在对象应用后返回，集群继续构建；加 `--wait` 等待所有阶段就绪；`--timeout`（默认 `2h`）只限制等待时间。

**预期结果**：命令打印 `Pinning Kubernetes <version>, etcd <tag>` 并无错误返回。

### 步骤 7. 监控创建

```bash
ac config use-cluster global
ac adm alpha cluster status --cluster <cluster-name>                      # prints the four stages once
ac adm alpha cluster wait-for install-complete --cluster <cluster-name>   # waits until all four are ready
```

四个阶段：`[1/4] CAPI Cluster`、`[2/4] KubeadmControlPlane`、`[3/4] MachineDeployment`、`[4/4] ClusterView`。provider 交接集群后，平台安装 Kube-OVN 和 CoreDNS。

**预期结果**：四个阶段全部就绪。否则按第 9 节 [排障](#9-排障) 处理。

### 步骤 8. 验证

1. 节点：

   ```bash
   ac config sync
   ac config use-cluster <cluster-name>
   ac get nodes
   ac config use-cluster global
   ```

   **预期结果**：所有节点 `Ready`。

2. 控制面 HA（`controlPlaneHA.enabled: true`，默认；为 `false` 时跳过）：

   ```bash
   ac config use-cluster global
   ac -n cpaas-system get hcscluster <cluster-name> \
     -o jsonpath='{range .status.conditions[?(@.type=="ControlPlaneHAReady")]}{.status}{" "}{.reason}{" "}{.message}{"\n"}{end}'
   ```

   **预期结果**：`True ControlPlaneHAReady`。其他结果见 [controlPlaneHA 与 server group](#controlplaneha-与-server-group)。

3. 仅在使用专用仓库时，检查绑定：

   ```bash
   ac config use-cluster global
   ac get cluster.platform.tkestack.io <cluster-name> \
     -o jsonpath='{.metadata.labels.cpaas\.io/registry-reference}{" "}{.metadata.annotations.cpaas\.io/registry-address}{"\n"}'
   ac config sync
   ac config use-cluster <cluster-name>
   ac get pods -A \
     -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{end}' \
     | sort -u
   ac -n cpaas-system get registry cpaas-registry -o yaml
   ac config use-cluster global
   ```

   **预期结果**：第一条输出 Secret 名称加 Secret 中的仓库地址；平台组件镜像来自专用仓库；Registry 状态 ready（kubeadm 管理的镜像和 pause 镜像不走专用仓库）。

### 步骤 9. 保留安装目录

保留 `<install-dir>/manifests/`，或在 `install-config.yaml` 中设置 `cluster.encryptionProviderConfig`（CL-14）。自动生成的加密密钥只保存在 `manifests/` 中；两者都没做而重新渲染时会生成新密钥，`manifests/` 不再记录集群实际使用的密钥。把整个 `<install-dir>` 复制到安全位置（不要提交到本仓库）。

**检查**：备份中有 `install-config.yaml`、`manifests/`、`logs/ac.log`。

## 4. install-config.yaml 改值说明

「取值来源」列为第 2 节环境参数表中的行名，「(n)」为原文模板编号。与 `global` 的文件不同：没有 `global` 段、`deployMode` 和 `provider.hcs.credential`。

### 通用与 provider.hcs

| 字段路径 | 是否必改 | 含义与约束 | 取值来源 |
|---|---|---|---|
| `cluster.clusterName` | 必改 | DNS-1123 subdomain，最多 63 字符；不能是 `global`，不能以 `global-` 开头。`Cluster` 和 `HCSCluster` 用此名，其他对象以 `<cluster-name>-` 为前缀 | [CL-11](#平台与集群) |
| `cluster.sshKeys` | 必改 | 所有节点 `boot` 用户的 SSH 公钥 | CL-12 |
| `cluster.registrySecretRef` | 按需 | 选择专用仓库，需平台 v4.4.0+；`name` 最多 63 字符；`namespace` 只能是 `cpaas-system`；默认用 `global` 的仓库 | [REG-04 / REG-05](#镜像仓库) |
| `cluster.encryptionProviderConfig` | 按需 | 16/24/32 字节 aescbc 密钥的 base64；默认生成且只保存在 `<install-dir>/manifests/` | CL-14 |
| `cluster.ntpServers` | 按需 | 写入 `chronyd`，优先于镜像中的时间源 | CL-13 |
| `cluster.network.podCIDR` / `serviceCIDR` / `kubeOVN.joinCIDR` | 按需 | 默认 `10.199.0.0/16` / `10.96.0.0/12` / `100.64.0.0/16`；三者互不重叠，且不与主机网络或同一 `global` 下其他集群的 CIDR 重叠；不允许 `loadBalancer` | [NET-30 ~ NET-32](#网络) |
| `provider.hcs.imageName` (1) | 必改 | 必须携带 `ac` 将安装的 Kubernetes 版本；Alauda OS 版本与 ACP 版本匹配 | [HCS-08](#hcs-平台) |
| `provider.hcs.flavorName` (2) | 必改 | 默认 flavor（API 名称）；`cpuCore`、`memoryGiB` 被拒绝 | HCS-10 |
| `provider.hcs.availabilityZone` (3) | 按需 | 默认 HCS 报告的第一个可用区 | HCS-12 |
| `provider.hcs.network` (4) | 必改 | `vpcName`、`securityGroupName` 全局生效；`subnetName` 为主网卡默认子网；所有子网必须属于该 VPC | NET-21 ~ NET-23 |
| `provider.hcs.elb` (5) | 必改 | 同 `global`；不要设置 `vipDomainName`。详见 [控制面 ELB 与 VIP](#控制面-elb-与-vip) | NET-24 ~ NET-29 |
| `provider.hcs.rootDisk` (6) | 必改 | `type` 默认 `SSD`；`sizeGiB` 大于 0 | HCS-14 |
| `provider.hcs.diskType` (7) | 按需 | 默认 `SSD` | HCS-16 |
| `provider.hcs.controlPlaneHA` (8) | 按需 | 默认启用、`soft-anti-affinity` | WCP-03 |
| `credentialRef.name` / `namespace` | 必改 / 不改 | 步骤 1 的 Secret 名；`namespace` 只能是 `cpaas-system`；`ac` 不渲染也不删除它 | CL-15 |

### 控制面 controlPlane

| 字段路径 | 是否必改 | 含义与约束 | 取值来源 |
|---|---|---|---|
| `controlPlane.replicas` | 按需 | `1` 或 `3` 及以上奇数；单节点仅测试、不能升级 | [WCP-01](#workload-控制面) |
| `controlPlane.hcs` (9) | 按需 | 覆盖 `flavorName`、`availabilityZone`、`rootDisk`、`subnetName`；组内 `rootDisk` 需同时写 `type` 和 `sizeGiB` | WCP-04 ~ WCP-07 |
| `controlPlane.network.additions` (10)(11) | 按需 | 附加网卡，按顺序对应 `hosts[].additionalIps`；`gateway`、`dns`、`mask` 被拒绝 | WCP-12 |
| `controlPlane.disks.ephemeral` (12) | 按需（只改大小） | `var-lib-containerd`、`var-lib-kubelet`、`var-lib-etcd`，随实例重建 | WCP-08 |
| `controlPlane.disks.persistent` (13) | 按需（只改大小） | `var-cpaas`，实例替换时保留；新建 EVS 时 `10`–`32768` | WCP-09 |
| `controlPlane.disks.rawDisks` (14) | 按需 | 供 TopoLVM 的裸块卷；其他磁盘名被拒绝 | WCP-10 |
| `controlPlane.disks.hcs.type` (15) | 按需 | 覆盖 `provider.hcs.diskType` | WCP-11 |
| `controlPlane.hosts` (16) | 必改 | 每节点一项，至少 `replicas` 项；主机名规则见 [主机名](#主机名) | WCP-13 ~ WCP-16 |

### Worker computes

| 字段路径 | 是否必改 | 含义与约束 | 取值来源 |
|---|---|---|---|
| `computes[].name` | 按需 | DNS-1123 label，组间唯一；`control-plane` 保留；渲染对象名为 `<cluster-name>-<name>` | [WW-01](#workload-worker) |
| `computes[].replicas` | 按需 | 默认 `0`，不能为负 | WW-02 |
| `computes[].hcs` | 按需 | 节点组覆盖，规则同 `controlPlane.hcs` | WW-04 ~ WW-07 |
| `computes[].network.additions` | 按需 | 同控制面 | WW-12 |
| `computes[].disks.ephemeral` (17) | 按需（只改大小） | 没有 `var-lib-etcd` | WW-08 |
| `computes[].disks.persistent` / `rawDisks` / `hcs.type` | 按需 | 同控制面 | WW-09 ~ WW-11 |
| `computes[].hosts` | 必改 | 至少 `replicas` 项；主机名、IP 不能与其他节点组重复 | WW-13 ~ WW-16 |

### 启用可选拓扑

模板默认每个节点一个子网、一块网卡。下列变体在模板中是注释块，必须在 `create` 前设置，并建议先执行步骤 5 渲染检查结果。

**第二网卡**：在节点组的 `network.additions` 中声明网卡，并在每个主机的 `additionalIps` 中按同样顺序给出地址。原文示例：

```yaml
controlPlane:
  network:
    additions:
      - hcs:
          subnetName: <nic2-subnet-name>   # Optional: empty takes the node group's subnet
  hosts:
    - hostname: <cp-0-hostname>
      ip: <cp-0-ip>
      additionalIps: [<cp-0-nic2-ip>]
```

在模板中操作：把 `network.additions: []` 换成注释中的 `additions:` 块，`subnetName` 填 WCP-12 / WW-12；把每个主机的 `additionalIps: []` 填成 `[<该主机第二块网卡 IP>]`（WCP-16 / WW-16）。provider 只给网卡配子网和静态 IP，不支持声明网卡用途、按网卡设默认网关、静态路由或路由 metric、按网卡设 DNS。

**raw 盘**：把节点组 `disks` 下的 `rawDisks: []` 换成注释中的块（原文示例 `name: data-001`，`sizeGiB: 50`）。raw 盘成为无挂载路径、无文件系统的持久盘，供 TopoLVM 等使用；滚动替换时同一块 EVS 重新挂到新实例，不会被自动格式化或挂载。

**节点组单独放置**：取消节点组的 `hcs` 块注释，只保留与 `provider.hcs` 不同的字段。要把 worker 分布到多个可用区，在 `computes[]` 中写多个条目，每个条目设置不同的 `hcs.availabilityZone`；单个节点组不会自动跨可用区。原文没有给出多可用区的完整示例。

## 5. 渲染出的对象

`ac` 把应用的对象写到 `<install-dir>/manifests/`，每个对象一个文件，都在 `global` 的 `cpaas-system`。原文没有给出完整 YAML，本仓库不提供。

| 对象 | 名称 | 说明 |
|---|---|---|
| `Secret` | `<cluster-name>-encryption-provider-config` | 加密配置，`HCSCluster` 引用 |
| `Cluster` | `<cluster-name>` | 标签 `cluster-type: HCS` |
| `HCSCluster` | `<cluster-name>` | VPC、子网清单、安全组、控制面 ELB、`controlPlaneHA`、`identityRef`；无 `controlPlaneEndpoint` |
| `KubeadmControlPlane` | `<cluster-name>-control-plane` | 副本数、机器模板引用、滚动策略（3 副本以上 `maxSurge: 0`）、Kubernetes 版本 |
| `HCSMachineTemplate` | `<cluster-name>-control-plane` | 镜像、flavor、可用区、系统盘（`rootVolume`）、ephemeral 盘（`dataVolumes[]`），`configPoolRef` 指向池 |
| `HCSMachineConfigPool` | `<cluster-name>-control-plane` | 每个节点的主机名、网卡与 IP、持久盘和 raw 盘（`spec.configs[]`） |
| `MachineDeployment` | `<cluster-name>-<group>` | 每个 `computes` 条目一个；副本数、滚动策略（`maxSurge: 0`）、Kubernetes 版本、bootstrap 和机器模板引用 |
| `HCSMachineTemplate` | `<cluster-name>-<group>` | 同控制面 |
| `HCSMachineConfigPool` | `<cluster-name>-<group>` | 同控制面 |
| `KubeadmConfigTemplate` | `<cluster-name>-<group>-config` | 每个 `computes` 条目一个；节点加入时的引导配置 |

凭据 Secret 和仓库 Secret 由用户管理，`ac` 不渲染也不删除。每个节点组、以及 3 副本以上的控制面，都按一次一台替换（`maxSurge: 0`），替换不需要额外 IP。

原文给出了一个 worker 主机渲染出的 `HCSMachineConfigPool` 和 `HCSMachineTemplate` 示例，见 https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html （Machine Config Pools 一节）。

安装后查看：

```bash
ac config use-cluster global
ac -n cpaas-system get clusters.cluster.x-k8s.io <cluster-name> \
  -o jsonpath='{.spec.controlPlaneRef.name}{"\n"}'                  # 读出 <kcp-name>
ac -n cpaas-system get kubeadmcontrolplane <kcp-name> \
  -o custom-columns='NAME:.metadata.name,TEMPLATE:.spec.machineTemplate.infrastructureRef.name'
ac get hcsmachineconfigpool <cluster-name>-worker -n cpaas-system -o yaml
ac -n cpaas-system get machinedeployment <cluster-name>-worker \
  -o jsonpath='{.spec.template.spec.version}{"\n"}{.spec.template.spec.infrastructureRef.name}{"\n"}{.spec.template.spec.bootstrap.configRef.name}{"\n"}'
```

## 6. 部署后运维

以下命令在已登录平台的机器上执行（`ac config use-cluster global`），对象在 `cpaas-system`。`ac` 创建的集群 `<kcp-name>` 为 `<cluster-name>-control-plane`。

原则：

- `ac adm alpha cluster create` 只负责创建。修改运行中的集群改对象，不要改 `install-config.yaml` 后重跑 `create`。`ac adm alpha cluster destroy` 只删除 `ac` 渲染的对象；自己创建的模板需自行删除。
- 只改机器规格；不要修改 `KubeadmControlPlane` 或 `MachineDeployment` 的 `spec.version`，也不要换成其他 Kubernetes 版本的镜像（版本变化由升级完成）。
- 3 副本以上的 `KubeadmControlPlane` 保持 `maxSurge: 0`。

### 控制面 ELB 与 VIP

字段：`provider.hcs.elb`（原文编号 5）。

| 字段 | 说明 | 规划行 |
|---|---|---|
| `vipAddress` | 控制面 VIP，VIP 子网内的 IPv4 | NET-24 |
| `vipSubnetName` | 可选，默认 `provider.hcs.network.subnetName` | NET-25 |
| `l4.ips`、`l7.ips` | L4、L7 Hybrid Load Balancing 地址，各恰好 2 个互不相同的 IPv4 | NET-26、NET-28 |
| `l4.subnetName`、`l7.subnetName` | 可选，默认 `provider.hcs.network.subnetName` | NET-27、NET-29 |

- Provider 为 Kubernetes API server 创建 ELB 并拥有其 VIP，ELB 使用 Hybrid Load Balancing 和 `l4`、`l7` 中的固定地址。集群创建后不要在 provider 创建的 ELB 上关闭 Hybrid Load Balancing。
- Provider 根据 ELB 设置 Cluster Endpoint。不要设置 `provider.hcs.elb.vipDomainName`。`ac` 不在 `HCSCluster` 中写 `controlPlaneEndpoint`；`cluster.network.loadBalancer` 会被拒绝。
- ELB 只监听 `6443`、`11780`；安全组放行 ELB 到控制面节点的这两个端口；`global` 节点要能访问 VIP 的 `6443`、`11780`；业务集群所有节点访问本集群 VIP `6443`。
- 集群创建后 Cluster Endpoint 不能更改。
- 删除集群时控制面 ELB 一起删除，释放 VIP、L4、L7 地址。

### controlPlaneHA 与 server group

字段：`provider.hcs.controlPlaneHA`（原文编号 8，规划行 WCP-03），默认启用、`soft-anti-affinity`。

| 策略 | 行为 | 影响 |
|---|---|---|
| `soft-anti-affinity`（默认） | 尽力而为的反亲和，HCS 尽量把控制面实例放在不同主机 | 希望分散但不希望规则阻塞 ECS 创建时使用；最终仍可能同主机 |
| `anti-affinity` | 强制反亲和，HCS 必须把控制面实例放在不同主机 | 需要严格主机隔离时使用；HCS 找不到满足规则的容量时 ECS 创建失败 |

- `enabled: false` 时由 HCS 自由放置，跳过下面的检查。
- server group 只作用于控制面，不作用于 worker 节点组；只在一个可用区内跨主机分散，不跨可用区。
- 在已有集群上启用或修改策略，不会移动正在运行的控制面实例；只有之后新建的实例加入 server group。全部实例替换前，`ControlPlaneHAReady` 可能一直为 `False`、原因 `ControlPlaneHAPending`。集群创建后修改该设置的对象路径文档未说明。

检查（原文命令）：

```bash
ac config use-cluster global
ac -n cpaas-system get hcscluster <cluster-name> \
  -o jsonpath='{range .status.conditions[?(@.type=="ControlPlaneHAReady")]}{.status}{" "}{.reason}{" "}{.message}{"\n"}{end}'
```

| 结果 | 处理 |
|---|---|
| `True ControlPlaneHAReady` | 无需处理 |
| `False ControlPlaneHAPending` | 读 message，等它提到的控制面机器或 ECS 操作完成；一直不完成时联系技术支持 |
| `False ControlPlaneHAFailed` | 读 message，检查 HCS 容量和策略：`anti-affinity` 下主机数量不足时 ECS 创建失败；都正确时联系技术支持 |

### 可用区

- 所有控制面节点在同一个可用区：`ac` 为控制面渲染一个 `HCSMachineTemplate`，它为由它创建的所有机器选一个可用区。
- 可用区取 `controlPlane.hcs.availabilityZone`（WCP-05），未设置时取 `provider.hcs.availabilityZone`（HCS-12），都未设置时 provider 选 HCS 报告的第一个可用区。provider 拒绝 HCS 未返回的名称；不可用的可用区中 ECS 创建会失败。
- worker 节点组：一个节点组的所有副本在同一个可用区，单个节点组不会自动跨可用区；不同节点组可以选不同可用区（WW-05）。server group（`controlPlaneHA`）只作用于控制面，不作用于 worker。
- 已有的池管理持久盘会把替换实例锁定在该盘所在可用区；如果模板显式选择了其他可用区，替换会因可用区冲突失败。

### 磁盘

| 列表 | 盘 | 挂载点 | 渲染到 | 实例被替换时 |
|---|---|---|---|---|
| `ephemeral` | `var-lib-containerd`、`var-lib-kubelet`（控制面另有 `var-lib-etcd`） | `/var/lib/containerd`、`/var/lib/kubelet`、`/var/lib/etcd`（xfs） | `HCSMachineTemplate.spec.template.spec.dataVolumes[]` | 随新 ECS 重建为空盘 |
| `persistent` | `var-cpaas` | `/var/cpaas`（xfs） | `HCSMachineConfigPool.spec.configs[].persistentDisks[]`，slot `0` | 从旧 ECS 卸载，挂到替换实例 |
| `rawDisks` | 自定名称 | 无（不格式化、不挂载） | 同上，slot 接在 `var-cpaas` 之后，按声明顺序 | 同 `persistent` |

- `/var/cpaas` 保存平台状态和日志，按平台监控、日志和插件数据估算大小（WCP-09 / WW-09）。
- `persistent` 或 `rawDisks` 新建 EVS 时 `sizeGiB` 必须在 `10`–`32768`；`ac` 不检查，超出时 provider 在创建节点时报错。
- worker 组没有 `var-lib-etcd`。
- 启用 raw 盘、第二网卡见 [启用可选拓扑](#启用可选拓扑)。

### 主机名

`hosts[].hostname` 必须是集群内唯一的 DNS-1123 subdomain（小写字母、数字、`-`、`.`；以字母或数字开头和结尾；最多 253 字符），其他值 `ac` 拒绝。

| `hostname` 值 | 节点 `hostname` | 节点 `hostname -f` | provider 写入的 `/etc/hosts` |
|---|---|---|---|
| `master-1`（无点） | `master-1` | `master-1` | 不写 |
| `master-1.example.org`（带点） | `master-1` | `master-1.example.org` | `127.0.1.1 master-1.example.org master-1` |

依赖 FQDN 解析的应用（`hostname -f`、带 SAN 的证书、日志标签）使用带点形式。FQDN 主机名迁移只用于 `cluster-api-provider-hcs` v1.0.1 之前创建的集群；4.5 交付的 provider 已正确处理带点主机名，新建集群不需要。创建时如果 `[2/4] KubeadmControlPlane` 不就绪、实例为 `ACTIVE`、池中主机名带点，见第 9 节排障。迁移步骤见原文 https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/migrate-hcs-node-fqdn-hostname.html 。

### 替换控制面节点（修改机器规格）

修改 CPU、内存、磁盘、镜像：新建 `HCSMachineTemplate`，把 `KubeadmControlPlane.spec.machineTemplate.infrastructureRef.name` 指向它，控制面逐台替换。原文步骤以 worker 为例写出，控制面「use the same steps and patch `KubeadmControlPlane.spec.machineTemplate.infrastructureRef.name` instead」。`dataVolumes[]` 在替换时不保留；`/var/cpaas` 在池的 `persistentDisks[]` 中，保持 `maxSurge: 0` 且池中没有空闲条目时由替换节点接管。

1. 导出当前模板：

   ```bash
   ac config use-cluster global
   ac get hcsmachinetemplate <current-template> -n cpaas-system -o yaml > new-template.yaml
   ```

2. 编辑 `new-template.yaml`：可修改 `imageName`、`flavorName`、`rootVolume.size`、`dataVolumes`；`metadata.name` 改为新名称；不设置 `spec.template.spec.providerID`、`spec.template.spec.serverId`；删除 `metadata.resourceVersion`、`metadata.uid`、`metadata.generation`、`metadata.creationTimestamp`、`metadata.managedFields`、`kubectl.kubernetes.io/last-applied-configuration` 注解和 `status`。需要新增池管理持久盘时，先追加到控制面的 `HCSMachineConfigPool`。
3. 应用并切换（控制面的 patch 写法取自原文 FQDN 迁移页）：

   ```bash
   ac config use-cluster global
   ac apply -f new-template.yaml -n cpaas-system
   ac patch kubeadmcontrolplane <kcp-name> -n cpaas-system --type='merge' \
     -p='{"spec":{"machineTemplate":{"infrastructureRef":{"name":"<new-cp-template>"}}}}'
   ac get kubeadmcontrolplane <kcp-name> -n cpaas-system -w
   ac get machines.cluster.x-k8s.io -n cpaas-system -l cluster.x-k8s.io/control-plane
   ```

**预期结果**：所有控制面 `Machine` 都是新的，`status.readyReplicas` 等于 `spec.replicas`。

### 修改控制面池的规则

- 持久盘条目被 provider 接受后，不要修改 `slot`、`size`、`type`、`format`、`mountPath`；不要删除该条目；不要重命名有持久盘的主机。`rawDisks` 加在列表末尾。
- 可以给已有主机追加 `persistentDisks[]` 条目：provider 创建 EVS 盘，节点替换时才格式化和挂载。
- 可以修改 `mountOptions`（默认 `defaults,noatime`），节点替换后生效。
- 不要在 `persistentDisks[]` 和模板 `dataVolumes[]` 中声明同一挂载路径。
- 手写 `networks[]` 条目时，`subnetName` 与 `subnetId` 二选一。
- 替换节点只有在池中没有空闲条目时才保证接管被替换节点的持久盘（3 节点控制面池恰好 3 个条目）。

### worker 扩缩容

**扩容**：

1. 查看当前机器：

   ```bash
   ac config use-cluster global
   ac get machines.cluster.x-k8s.io -n cpaas-system -l cluster.x-k8s.io/deployment-name=<cluster-name>-worker
   ```

2. 扩展配置池：每增加一个节点，在池中加一条配置（新主机名、新 IP），并写与现有条目相同的 `persistentDisks[]`（包括 `/var/cpaas`）。现有 `configs[]` 条目及已被接受的 `persistentDisks[]` 保持不变。

   ```bash
   ac config use-cluster global
   ac get hcsmachineconfigpool <cluster-name>-worker -n cpaas-system -o yaml
   # 编辑导出的 YAML，追加条目后：
   ac apply -f <updated-pool-config.yaml>
   ```

3. 修改副本数：

   ```bash
   ac config use-cluster global
   ac patch machinedeployment <cluster-name>-worker -n cpaas-system \
     --type='json' -p='[{"op": "replace", "path": "/spec/replicas", "value": <new-replica-count>}]'
   ```

4. 观察：

   ```bash
   ac get machines.cluster.x-k8s.io -n cpaas-system -w
   ac get machinedeployment <cluster-name>-worker -n cpaas-system
   ```

**预期结果**：`MachineDeployment` 报告新的副本数就绪；在业务集群上 `ac get nodes`（先 `ac config sync`、`ac config use-cluster <cluster-name>`）新节点 `Ready`。

**缩容**：缩容删除 worker 节点及其 ECS 实例；模板中的 `dataVolumes[]` 不保留，池管理持久盘仍由池跟踪，对应主机名条目留在池中即可复用。先确认负载可容忍节点丢失、没有关键数据只存放在被删节点上。

```bash
ac config use-cluster global
ac patch machinedeployment <cluster-name>-worker -n cpaas-system \
  --type='json' -p='[{"op": "replace", "path": "/spec/replicas", "value": <new-replica-count>}]'
ac get machines.cluster.x-k8s.io -n cpaas-system -w
```

**预期结果**：机器数量与新副本数一致。

### 新增 worker 节点组

用于需要独立地址、flavor 或可用区的 worker。YAML：[new-worker-group.yaml](new-worker-group.yaml)。

1. **准备子网**：节点组使用的每个子网都必须在 `HCSCluster <cluster-name>` 的 `spec.network.subnets` 中（`create` 不再修改这个列表）。未列出时先在 VPC 中创建子网，再加入：

   ```bash
   ac config use-cluster global
   ac -n cpaas-system patch hcscluster <cluster-name> --type=json \
     -p='[{"op":"add","path":"/spec/network/subnets/-","value":{"name":"<subnet-name>"}}]'
   ac -n cpaas-system get hcscluster <cluster-name> \
     -o jsonpath='{.status.conditions[?(@.type=="SubnetReady")].status}{"\n"}{.spec.network.subnets[*].id}{"\n"}'
   ```

   **预期结果**：状态为 `True`，每个子网都有 ID。

2. **读取已有组的值**：

   ```bash
   ac config use-cluster global
   ac -n cpaas-system get machinedeployment <cluster-name>-worker \
     -o jsonpath='{.spec.template.spec.version}{"\n"}{.spec.template.spec.infrastructureRef.name}{"\n"}{.spec.template.spec.bootstrap.configRef.name}{"\n"}'
   ac -n cpaas-system get hcsmachinetemplate <machine-template-name> -o yaml
   ac -n cpaas-system get kubeadmconfigtemplate <bootstrap-template-name> -o yaml
   ```

   第一条输出 `<kubernetes-version>`、`<machine-template-name>`、`<bootstrap-template-name>`。

3. **填写 [new-worker-group.yaml](new-worker-group.yaml)**，按下表改值：

   | 占位符 | 对象与字段 | 含义与约束 | 规划行 |
   |---|---|---|---|
   | `<cluster-name>` | 所有对象的标签、名称前缀、`clusterName` | 业务集群名 | CL-11 |
   | `<new-group>` | 各对象 `metadata.name` | DNS-1123 label，未被其他组使用；`control-plane` 保留 | WW-18 |
   | `<replicas>` | `MachineDeployment.spec.replicas` | 不能超过池中的条目数 | WW-19 |
   | `<worker-hostname-1>` / `<worker-ip-1>` | `HCSMachineConfigPool.spec.configs[]` | 至少 `replicas` 个条目，主机名和地址不与其他池重复；每个条目都重复写 `persistentDisks` | WW-20 |
   | `<subnet-name>` | `configs[].networks[].subnetName` | 已在 `HCSCluster <cluster-name>` 的子网列表中；`subnetName` 与 `subnetId` 二选一 | WW-21 |
   | `<disk-type>` | `persistentDisks[].type`、`rootVolume.type`、`dataVolumes[].type` | `SSD`、`SAS` 或 `SATA` | WW-22 |
   | `<vm-image-name>` | `HCSMachineTemplate.spec.template.spec.imageName` | 取自 `<machine-template-name>`，与 `<kubernetes-version>` 匹配 | WW-23 |
   | `<instance-flavor>` / `<availability-zone>` | `.flavorName` / `.availabilityZone` | API 值；组内所有 worker 用同一可用区 | WW-24 / WW-25 |
   | `<ssh-public-key>` | `KubeadmConfigTemplate` `users[].sshAuthorizedKeys` | 以已有 bootstrap 模板为准 | WW-26 |
   | `<kubernetes-version>` | `MachineDeployment.spec.template.spec.version` | 第 2 步读出的值 | WW-27 |

   - 不要设置 `providerID` 或 `serverId`。`/var/cpaas` 放在 `persistentDisks[]`，不要放在 `dataVolumes[]`。
   - **原文不一致（保留）**：原文说明 Kubernetes 1.35 及以上的 kubelet 配置补丁需要 `"imagePullCredentialsVerificationPolicy": "NeverVerify"`，而原文示例的补丁没有这一项；ACP 4.5 对应 Kubernetes 1.36。`<bootstrap-template-name>` 中与示例不同的字段以它为准，所以 `KubeadmConfigTemplate` 以第 2 步读出的已有模板为准。

4. **应用并观察**：

   ```bash
   ac config use-cluster global
   ac apply -f new-worker-group.yaml
   ac -n cpaas-system get machines.cluster.x-k8s.io \
     -l cluster.x-k8s.io/deployment-name=<cluster-name>-<new-group> -w
   ```

   **预期结果**：每个 `Machine` 为 `Running`，`ac get nodes` 中新节点 `Ready`。原文：`ac` 的 `destroy` 只删除 `ac` 渲染的对象，自己创建的模板需自行删除。

### 替换 worker（修改机器规格）与更新 bootstrap 模板

- 改 CPU、内存、磁盘、镜像：导出当前 `HCSMachineTemplate`，改名并删除服务端字段（同 [替换控制面节点](#替换控制面节点修改机器规格)），`ac apply` 后执行：

  ```bash
  ac patch machinedeployment <cluster-name>-worker -n cpaas-system \
    --type='merge' -p='{"spec":{"template":{"spec":{"infrastructureRef":{"name":"<new-template>"}}}}}'
  ```

- 改 kubelet 设置或加入命令：新建 `KubeadmConfigTemplate`（原地修改不会滚动现有机器），再执行：

  ```bash
  ac patch machinedeployment <cluster-name>-worker -n cpaas-system \
    --type='merge' -p='{"spec":{"template":{"spec":{"bootstrap":{"configRef":{"name":"<new-bootstrap-template>"}}}}}}'
  ```

  保留 kubelet 补丁文件 `/etc/kubernetes/patches/kubeletconfiguration0+strategic.json` 的现有条目（包括证书路径），只改需要的部分。

两种情况都用 `ac get machines.cluster.x-k8s.io -n cpaas-system -w` 观察，每台机器运行在新模板上后完成。只改机器规格，不要修改 `MachineDeployment` 的 `spec.version`。

### MachineHealthCheck

**控制面**：[machinehealthcheck-control-plane.yaml](machinehealthcheck-control-plane.yaml)，`<cluster-name>` 填业务集群名（CL-11），名称见 WCP-17。

- 定义在管理集群（`global`）上，作用于该业务集群：节点 `Ready` 为 `Unknown` 或 `"False"` 持续 `600s` 后 Machine 被修复（默认创建新 Machine 替换）。
- 前提：管理集群上至少已有一个 `MachineDeployment` 或 `KubeadmControlPlane`。
- 创建命令原文未给出（文档未说明）：`ac apply -f <file>`。
- 它依赖 Cluster API 滚动更新：原来挂载的盘被移除，新机器上换成新盘。
- 风险：不健康节点恰为 etcd leader 且其 `kubelet` 不可用时，自动修复可能失败；超时过短或配置错误可能移除多个控制面节点，破坏 etcd quorum。

**worker**：[machinehealthcheck-worker.yaml](machinehealthcheck-worker.yaml)，`<cluster-name>` 填业务集群名（CL-11），名称见 WW-17。

- 选择器为 `cluster.x-k8s.io/deployment-name` 存在，即各 `MachineDeployment` 的 Machine；`nodeStartupTimeout: 30m`；`Ready` 为 `Unknown` 或 `"False"` 持续 `600s` 视为不健康。
- 定义在管理集群（`global`）上，作用于该业务集群。
- 前提与风险同上；原文未说明池管理持久盘（var-cpaas）在此场景下是否随替换保留。

## 7. 重跑 create 的规则

`create` 只用于创建。不要对已存在的集群运行它；修改运行中的集群见第 6 节 [部署后运维](#6-部署后运维)。集群创建完成前 `create` 中断时，重跑同一命令，已完成的工作跳过。在同一目录重跑时：

- 会重建被删除的对象，但 Secret 只创建一次，之后不再改动。
- 不会覆盖被其他工具修改过的字段；渲染值不同时报字段属于其他 manager 并停止。不要删除错误中提到的对象。
- `HCSCluster` 已存在后不再修改其子网列表（`spec.network.subnets`）。
- `manifests/` 已存在时询问是否复用：回车复用；改了 `install-config.yaml` 后答 `n`；非终端时传 `--reuse-manifests=true|false`。复用时忽略 `install-config.yaml`，跳过应用前的检查。
- 不要编辑 `manifests/` 中的文件。

## 8. 删除业务集群

> 删除集群会删除每个节点的持久盘和 raw 盘，数据不可恢复。其他需要保留的盘，先在 HCS 中从实例上卸载：仍挂在实例上的盘会随实例一起删除。
>
> **4.5.1**：`destroy` 默认删除每个节点的持久盘和 raw 盘。在 HCS 上 `--reclaim-disks=false` 不受支持（命令报错且不删除任何资源），不能靠它保留磁盘；要保留的盘只能先在 HCS 中从实例上卸载。

```bash
ac config use-cluster global
ac adm alpha cluster destroy --dir <install-dir>      # preferred: manifests/ records what ac rendered
ac adm alpha cluster destroy --cluster <cluster-name> # without the directory
```

- `destroy` 列出将删除的内容，要求输入集群名确认；`--yes` 跳过确认，非终端输入时必须使用。中断后重跑，从中断处继续。
- 删除：实例、控制面 ELB（释放 VIP、L4、L7 地址）、控制面 server group，以及带集群归属标签的对象（包括 `ac` 渲染的加密 Secret）。
- 保留：凭据 Secret、仓库 Secret、HCS 的 VPC、子网、安全组、镜像；自己创建的模板（如新增节点组时创建的对象）需自行删除。
- `--cluster global` 会被拒绝。`Cluster` 一直停在 `Deleting` 时见第 9 节。

## 9. 排障

「联系技术支持」时附上相关命令输出和日志。

常用诊断命令（已登录平台的机器上）：

```bash
ac config use-cluster global
ac adm alpha cluster status --cluster <cluster-name>
ac -n cpaas-system logs deployment/cluster-api-provider-hcs-manager --tail=50
ac describe hcsmachine <machine-name> -n cpaas-system
```

### 业务集群创建

| 阶段 | 现象 | 原因 | 处理 |
|---|---|---|---|
| 预检 | 无法访问 IAM 端点 | 凭据 Secret 中 `externalGlobalDomain` 或 `schema` 错误，或运行 `ac` 的机器无法访问 IAM 端点 | 检查 Secret 中的值；确认运行 `ac` 的机器能解析并访问 `iam-apigateway-proxy.<externalGlobalDomain>` 的 `TCP/443`（`http` 时 `TCP/80`）。然后重跑 `create` |
| `[1/4] CAPI Cluster` | 一直 `NotFound` | 集群名不对 | `ac get clusters.cluster.x-k8s.io -n cpaas-system` 核对 |
| `[2/4]` / `[3/4]` | `KubeadmControlPlane` 或 `MachineDeployment` 不就绪 | 配额、地址占用、名称错误等 | 读 provider 日志；配额或地址问题在 HCS 中释放；否则带日志联系技术支持。主机名错误记录在所属 `Machine` 上 |
| `[2/4]` | `KubeadmControlPlane` 不就绪，实例为 `ACTIVE`，池中主机名带点 | `global` 上的 provider 早于 v1.0.1 | 在节点上执行 `hostname`；返回完整带点名称时升级 provider，再按原文 FQDN 迁移页（https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/migrate-hcs-node-fqdn-hostname.html ）处理；前提不满足时联系技术支持 |
| 验证 | `ControlPlaneHAReady` 不为 `True` | — | `False ControlPlaneHAPending`：读 message，等待其提到的操作完成；`False ControlPlaneHAFailed`：检查 HCS 容量和策略（`anti-affinity` 下主机不足时 ECS 创建失败）；仍不行联系技术支持 |
| `[4/4] ClusterView` | 不就绪，或集群停在 `Provisioned` 且节点 `NotReady` | CNI 未部署、导入未完成 | 见下节 |
| 交接后 | 节点因 Kube-OVN 未安装而 `NotReady`，provider 日志无 `sentry` 错误 | 核心插件交接未完成 | 执行下方 `CoreAddonsHandedOff` 检查 |
| 重跑 | `create` 报字段属于其他 manager | 字段被其他工具修改过 | 不要删除错误中提到的对象；`create` 只用于创建 |

Kube-OVN 未安装时的检查（provider 交接集群后平台安装 Kube-OVN 和 CoreDNS）：

```bash
ac -n cpaas-system get hcscluster <cluster-name> \
  -o jsonpath='{range .status.conditions[?(@.type=="CoreAddonsHandedOff")]}{.status}{" "}{.reason}{" "}{.message}{"\n"}{end}'
```

| 结果 | 处理 |
|---|---|
| `False CoreAddonsHandoffPending` 或 `False CoreDNSSkipPhasePending` | 读 message，等待其提到的操作完成；不完成时联系技术支持 |
| `False CoreAddonsHandoffBlocked`，或 `True` 但 Kube-OVN 仍未安装 | 带 message 联系技术支持 |

### 业务集群停在 Provisioned 或 Deleting

**停在 Provisioned**：`Cluster.status.phase` 为 `Provisioned`；`KubeadmControlPlane.status.ready` 为 `true`；`Machine` 为 `Running` 但 `NodeHealthy` 为 `False`（`NodeConditionsFailed`）；节点 `NotReady`；provider 日志反复出现 `ServiceAccount "sentry" not found`。HCS 上 `KubeadmControlPlane` 不就绪且池中主机名带点时不适用（见上节）。

```bash
ac config use-cluster global
ac get clusters.cluster.x-k8s.io <cluster-name> -n <namespace> -o wide
ac get kubeadmcontrolplane -n <namespace>
ac get machinedeployment -n <namespace>
ac get machine -n <namespace> \
  -l cluster.x-k8s.io/cluster-name=<cluster-name> \
  -o jsonpath='{range .items[*]}{.metadata.name}{" phase="}{.status.phase}{" "}{range .status.conditions[*]}{.type}={.status} {end}{"\n"}{end}'
ac logs -n cpaas-system <infra-provider-manager-pod> --tail=200 | \
  grep -E 'ServiceAccount|sentry|<cluster-name>'
```

`<namespace>` 对 `ac` 创建的集群为 `cpaas-system`。日志反复出现 `ServiceAccount "sentry" not found` 时，再检查导入（平台集群记录、`capi.cpaas.io/imported` 标签、`ClusterCredential`、业务集群中的 `cpaas-system/sentry` ServiceAccount），完整命令见 https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/troubleshooting/troubleshoot-cluster-not-ready.html 。四项都通过说明导入已完成；任一项失败时联系技术支持。不要自行删除重建集群（会删除 IaaS 上的虚拟机）；重启 `global` 上的 cluster-transformer Pod 不会重新导入集群。

**停在 Deleting**：`Cluster.status.phase` 为 `Deleting` 且不推进；finalizer 仍含 `capi.cpaas.io/imported`；`HCSMachine`、`HCSCluster`、`KubeadmControlPlane`、`MachineDeployment`、`Machine` 都已不存在；HCS 中该集群的 VM 已不存在。

```bash
ac config use-cluster global
ac get clusters.cluster.x-k8s.io <cluster-name> -n <namespace> \
  -o jsonpath='finalizers={.metadata.finalizers} infrastructureRef={.spec.infrastructureRef.kind} controlPlaneRef={.spec.controlPlaneRef.kind}{"\n"}'
ac get machines.cluster.x-k8s.io,machinedeployments,kubeadmcontrolplanes -n <namespace>
ac get hcsmachines,hcsclusters -n <namespace>
```

| 结果 | 处理 |
|---|---|
| finalizer 含 `capi.cpaas.io/imported`，两个引用都已设置，且无残留资源和 VM | 带两项检查的输出联系技术支持 |
| 仍有资源或 VM 残留 | 删除仍在进行或停在该资源上，按 provider 排障处理 |
| 两个引用都为空 | 该集群以第三方集群方式接入，本节不适用 |
| finalizer 不含 `capi.cpaas.io/imported` | 本节不适用，联系技术支持 |

不要自行移除 `Cluster` 的 finalizer。完整说明见 https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/troubleshooting/troubleshoot-cluster-stuck-deleting.html 。

### 专用镜像仓库

仅当业务集群使用专用仓库（REG-04）时适用。

| 阶段 | 现象 | 原因 | 处理 |
|---|---|---|---|
| 预检 | `Secret cpaas-system/public-registry-credential …: the workload cluster registry cannot be derived` | 未设 `registrySecretRef` 时无法推导仓库 | 联系技术支持 |
| 预检 | `Secret cpaas-system/<registry-credential-name> does not exist …` | Secret 未创建 | 创建 Secret 后重跑 `create` |
| 预检 | `… must have label capi.cpaas.io/provider="registry-credential" …` | 缺标签 | 按 Create a Registry Credential 加上标签后重跑 |
| 预检 | `… has no "registry" key …`、`… has an invalid "registry" value …`、`… keys "username" and "password" must either both be set or both be empty` | Secret 内容不合规 | 修正 Secret 后重跑 |
| 预检 | `cluster.registrySecretRef.namespace must be "cpaas-system" …` | 命名空间错误 | `namespace: cpaas-system`，Secret 建在该命名空间 |
| 运行 | 控制面就绪但平台 Pod `ImagePullBackOff` | 仓库不可达或内容不全 | 在业务集群节点上重做仓库连通性检查，确认仓库内容和 Secret 中的凭据 |
| 运行 | 平台集群记录上的 `cpaas.io/registry-address` 为空 | Secret 名称、命名空间或标签不对 | 确认后仍为空时联系技术支持 |

完整列表见 https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/prepare/workload-cluster-image-registry.html （Troubleshooting 一节）。

### 节点运维

```bash
ac config use-cluster global
ac logs -n cpaas-system deployment/cluster-api-provider-hcs-manager
ac describe hcsmachine <machine-name> -n cpaas-system
```

| 阶段 | 现象 | 原因 | 处理 |
|---|---|---|---|
| 扩容 / 新增节点组 | 节点加入集群失败 | 镜像与 Kubernetes 版本不匹配、节点不互通、配置池没有未使用条目 | 逐项确认并修正 |
| 扩容 / 新增节点组 | 机器停在 provisioning | HCS 资源、凭据或权限问题 | 读控制器日志，确认 HCS 资源、凭据和权限 |
| 新节点 | `hostname` 返回带点全名，或 `hostname -f` 报 `Name or service not known` | 控制器早于 v1.0.1 等 | 查 `/var/log/cloud-init.log`、`/var/lib/cloud/instance/user-data.txt`，确认控制器为 v1.0.1+ |
| 新增节点组 | 子网不可用 | 子网不在 `HCSCluster.spec.network.subnets` 中 | patch `HCSCluster` 并确认 `SubnetReady` 为 `True`（见 [新增 worker 节点组](#新增-worker-节点组)） |
| 节点替换 | 因可用区冲突失败 | 已有池管理持久盘把替换实例锁定在该盘的可用区 | 使用与盘一致的可用区，或联系技术支持 |

## 参考来源

- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/prepare/workload-cluster-image-registry.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/reference.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/deleting.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/troubleshooting.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/troubleshooting/troubleshoot-cluster-not-ready.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/troubleshooting/troubleshoot-cluster-stuck-deleting.html
- https://docs.alauda.io/container_platform/4.5/install/prepare/communication_matrix.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/huawei-cloud-stack.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/machine-health-check.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/migrate-hcs-node-fqdn-hostname.html
- https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html
- https://docs.alauda.io/container_platform/4.5/overview/release_notes.html

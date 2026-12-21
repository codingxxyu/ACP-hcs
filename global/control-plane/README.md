# global 集群：控制面

控制面的字段写在 [../install-config.yaml](../install-config.yaml) 的 `controlPlane` 段和 `provider.hcs.elb`、`provider.hcs.controlPlaneHA`；逐字段的改值说明见 [../README.md](../README.md#控制面-controlplane)，取值记在 [docs/02-environment-plan.md](../../docs/02-environment-plan.md#global-控制面)。

| 文件 | 用途 | 何时用 |
|---|---|---|
| [machinehealthcheck-control-plane.yaml](machinehealthcheck-control-plane.yaml) | 控制面 MachineHealthCheck | 安装完成后，需要自动修复不健康控制面节点时 |

## 控制面 ELB 与 VIP

字段：`provider.hcs.elb`（原文编号 6）。

| 字段 | 说明 | 规划行 |
|---|---|---|
| `vipAddress` | 控制面 VIP，VIP 子网内的 IPv4 | NET-04 |
| `vipSubnetName` | 可选，默认 `provider.hcs.network.subnetName` | NET-05 |
| `l4.ips`、`l7.ips` | L4、L7 Hybrid Load Balancing 地址，各恰好 2 个互不相同的 IPv4 | NET-06、NET-08 |
| `l4.subnetName`、`l7.subnetName` | 可选，默认 `provider.hcs.network.subnetName` | NET-07、NET-09 |

- ELB 由 provider 创建并拥有其 VIP；Cluster Endpoint 由 provider 根据 ELB 设置，`ac` 不在 `HCSCluster` 中写 `controlPlaneEndpoint`。不需要自备负载均衡器；`cluster.network.loadBalancer` 会被拒绝。
- `global` 集群的 ELB 监听 `6443`、`11780`、`11443`、`2379`、`443`，安全组需放行 ELB 到控制面节点的这些端口（`11443` 的原文不一致见 [docs/01-prerequisites.md](../../docs/01-prerequisites.md#6-网络连通性)）。
- 以下两条原文写在业务集群参考页，`global` 的字段表链接到同一页但没有单独重复：不要设置 `provider.hcs.elb.vipDomainName`；集群创建后不要在 provider 创建的 ELB 上关闭 Hybrid Load Balancing。
- 集群创建后 Cluster Endpoint 不能更改（它是 API server 证书、kubeconfig 以及 `global` 连接的一部分）。
- bootstrap 节点安装期间要访问 VIP 的 `TCP/6443`，必须在集群 VPC 内，否则停在第 5 阶段。
- 删除 `global` 时 ELB 及其监听、后端池、健康检查一起删除，释放 VIP、L4、L7 地址。

## controlPlaneHA 与 server group

字段：`provider.hcs.controlPlaneHA`（原文编号 9，规划行 GCP-03），默认启用、`soft-anti-affinity`。

| 策略 | 行为 | 影响 |
|---|---|---|
| `soft-anti-affinity`（默认） | 尽力而为的反亲和，HCS 尽量把控制面实例放在不同主机 | 希望分散但不希望规则阻塞 ECS 创建时使用；最终仍可能同主机 |
| `anti-affinity` | 强制反亲和，HCS 必须把控制面实例放在不同主机 | 需要严格主机隔离时使用；HCS 找不到满足规则的容量时 ECS 创建失败 |

- `enabled: false` 时由 HCS 自由放置。
- server group 只作用于控制面，不作用于 worker 节点组；只在一个可用区内跨主机分散，不跨可用区。
- 在已有集群上启用或修改策略，不会移动正在运行的控制面实例；只有之后新建的实例加入 server group。全部实例替换前，`ControlPlaneHAReady` 可能一直为 `False`、原因 `ControlPlaneHAPending`。集群创建后修改该设置的对象路径文档未说明。

检查（原文命令写在业务集群页，`global` 的 `HCSCluster` 名为 `global`，按同样写法检查，推断）：

```bash
ac config use-cluster global
ac -n cpaas-system get hcscluster global \
  -o jsonpath='{range .status.conditions[?(@.type=="ControlPlaneHAReady")]}{.status}{" "}{.reason}{" "}{.message}{"\n"}{end}'
```

| 结果 | 处理 |
|---|---|
| `True ControlPlaneHAReady` | 无需处理 |
| `False ControlPlaneHAPending` | 读 message，等它提到的控制面机器或 ECS 操作完成；一直不完成时联系技术支持 |
| `False ControlPlaneHAFailed` | 读 message，检查 HCS 容量和策略：`anti-affinity` 下主机数量不足时 ECS 创建失败；都正确时联系技术支持 |

## 可用区

- 所有控制面节点在同一个可用区：`ac` 为控制面渲染一个 `HCSMachineTemplate`，它为由它创建的所有机器选一个可用区。
- 可用区取 `controlPlane.hcs.availabilityZone`（GCP-05），未设置时取 `provider.hcs.availabilityZone`（HCS-11），都未设置时 provider 选 HCS 报告的第一个可用区。provider 拒绝 HCS 未返回的名称；不可用的可用区中 ECS 创建会失败。
- 已有的池管理持久盘会把替换实例锁定在该盘所在可用区；如果模板显式选择了其他可用区，替换会因可用区冲突失败。

## 磁盘

| 列表 | 盘 | 挂载点 | 渲染到 | 实例被替换时 |
|---|---|---|---|---|
| `ephemeral` | `var-lib-containerd`、`var-lib-kubelet`、`var-lib-etcd` | `/var/lib/containerd`、`/var/lib/kubelet`、`/var/lib/etcd`（xfs） | `HCSMachineTemplate.spec.template.spec.dataVolumes[]` | 随新 ECS 重建为空盘 |
| `persistent` | `var-cpaas` | `/var/cpaas`（xfs） | `HCSMachineConfigPool.spec.configs[].persistentDisks[]`，slot `0` | 从旧 ECS 卸载，挂到替换实例 |
| `rawDisks` | 自定名称 | 无（不格式化、不挂载） | 同上，slot 接在 `var-cpaas` 之后，按声明顺序 | 同 `persistent` |

- `/var/cpaas` 保存平台状态和日志，按平台监控、日志和插件数据估算大小（GCP-09）。
- `persistent` 或 `rawDisks` 新建 EVS 时 `sizeGiB` 必须在 `10`–`32768`；`ac` 不检查，超出时 provider 在创建节点时报错。
- 启用 raw 盘、第二网卡见 [../README.md 启用可选拓扑](../README.md#启用可选拓扑)。

## 主机名

`hosts[].hostname` 必须是集群内唯一的 DNS-1123 subdomain（小写字母、数字、`-`、`.`；以字母或数字开头和结尾；最多 253 字符），其他值 `ac` 拒绝。

| `hostname` 值 | 节点 `hostname` | 节点 `hostname -f` | provider 写入的 `/etc/hosts` |
|---|---|---|---|
| `master-1`（无点） | `master-1` | `master-1` | 不写 |
| `master-1.example.org`（带点） | `master-1` | `master-1.example.org` | `127.0.1.1 master-1.example.org master-1` |

依赖 FQDN 解析的应用（`hostname -f`、带 SAN 的证书、日志标签）使用带点形式。

FQDN 主机名迁移（Configure FQDN Hostname on Existing HCS Clusters）只用于 `cluster-api-provider-hcs` v1.0.1 之前创建的集群；用 4.5 的 `ac` 新装的集群不需要。原文该页的前提写的是「existing workload cluster」，对 `global` 是否适用原文未说明。原文见 [migrate-hcs-node-fqdn-hostname.md](../../reference/source-docs-en/configure/nodes/alauda_os/migrate-hcs-node-fqdn-hostname.md)。

## 渲染出的对象

`ac` 从 `controlPlane` 段渲染以下三个对象，都在 `global` 的 `cpaas-system` 中。原文没有给出完整 YAML，本仓库不提供；用 `ac adm alpha global manifests` 后读 `<install-dir>/manifests/`，或安装后在集群中查看。

| 对象 | 名称 | 内容（按原文） |
|---|---|---|
| `KubeadmControlPlane` | `global-control-plane` | 副本数 `spec.replicas`、机器模板 `spec.machineTemplate.infrastructureRef.name`、滚动策略 `spec.rolloutStrategy.rollingUpdate.maxSurge`（3 副本以上为 `0`）、Kubernetes 版本 `spec.version`；其余字段原文未说明 |
| `HCSMachineTemplate` | `global-control-plane` | 镜像、flavor、可用区、系统盘（`rootVolume`）、ephemeral 盘（`dataVolumes[]`），`configPoolRef` 指向池 |
| `HCSMachineConfigPool` | `global-control-plane` | 每个节点的主机名、网卡与 IP、持久盘和 raw 盘（`spec.configs[]`） |

安装后查看：

```bash
ac config use-cluster global
ac get hcsmachineconfigpool -n cpaas-system
ac -n cpaas-system get kubeadmcontrolplane global-control-plane \
  -o custom-columns='NAME:.metadata.name,TEMPLATE:.spec.machineTemplate.infrastructureRef.name'
```

## 日常运维

原文节点管理页按 `<cluster-name>` 通用写法描述，并写明管理 `global` 自身节点时 provider 须已装在 `global` 上（用 `ac` 安装在 HCS 上的 `global` 已具备）；原文没有逐项列出 `global` 的例外。对 `global`：在已登录平台的机器上 `ac config use-cluster global`，对象在 `cpaas-system`，`<kcp-name>` 为 `global-control-plane`。

原则：

- 修改运行中的集群改对象，不要改 `install-config.yaml` 后重跑 `create`。
- 只改机器规格；不要修改 `KubeadmControlPlane` 的 `spec.version`，也不要换成其他 Kubernetes 版本的镜像（版本变化由升级完成）。
- 3 副本以上的 `KubeadmControlPlane` 保持 `maxSurge: 0`。

### 替换控制面节点（修改机器规格）

修改 CPU、内存、磁盘、镜像：新建 `HCSMachineTemplate`，把 `KubeadmControlPlane.spec.machineTemplate.infrastructureRef.name` 指向它，控制面逐台替换。原文步骤以 worker 为例写出，控制面「use the same steps and patch `KubeadmControlPlane.spec.machineTemplate.infrastructureRef.name` instead」。`dataVolumes[]` 在替换时不保留；`/var/cpaas` 在池的 `persistentDisks[]` 中，保持 `maxSurge: 0` 且池中没有空闲条目时由替换节点接管。

1. 导出当前模板：

   ```bash
   ac config use-cluster global
   ac get hcsmachinetemplate <current-template> -n cpaas-system -o yaml > new-template.yaml
   ```

2. 编辑 `new-template.yaml`：可修改 `imageName`、`flavorName`、`rootVolume.size`、`dataVolumes`；`metadata.name` 改为新名称；不设置 `spec.template.spec.providerID`、`spec.template.spec.serverId`；删除 `metadata.resourceVersion`、`metadata.uid`、`metadata.generation`、`metadata.creationTimestamp`、`metadata.managedFields`、`kubectl.kubernetes.io/last-applied-configuration` 注解和 `status`。
3. 应用并切换（控制面的 patch 写法取自原文 FQDN 迁移页）：

   ```bash
   ac config use-cluster global
   ac apply -f new-template.yaml -n cpaas-system
   ac patch kubeadmcontrolplane global-control-plane -n cpaas-system --type='merge' \
     -p='{"spec":{"machineTemplate":{"infrastructureRef":{"name":"<new-cp-template>"}}}}'
   ac get kubeadmcontrolplane global-control-plane -n cpaas-system -w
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

### MachineHealthCheck

文件：[machinehealthcheck-control-plane.yaml](machinehealthcheck-control-plane.yaml)，`<cluster-name>` 填 `global`，名称见 GCP-17。

- 定义在管理集群上，作用于某个集群；对 `global` 自身，管理集群就是 `global`。节点 `Ready` 为 `Unknown` 或 `"False"` 持续 `600s` 后 Machine 被修复（默认创建新 Machine 替换）。
- 前提：管理集群上至少已有一个 `MachineDeployment` 或 `KubeadmControlPlane`；用于 `global` 自身时，基础设施 provider 和 Cluster Bootstrap Provider 必须已装在 `global` 上。
- 创建命令原文未给出（文档未说明）。
- 它依赖 Cluster API 滚动更新：原来挂载的盘被移除，新机器上换成新盘。
- 风险：不健康节点恰为 etcd leader 且其 `kubelet` 不可用时，自动修复可能失败；超时过短或配置错误可能移除多个控制面节点，破坏 etcd quorum。

## 参考来源

- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/install/prepare/communication_matrix.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/troubleshooting.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/huawei-cloud-stack.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/machine-health-check.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/migrate-hcs-node-fqdn-hostname.html

# 业务集群：worker 节点

worker 字段写在 [../install-config.yaml](../install-config.yaml) 的 `computes[]` 段；改值说明见 [../README.md](../README.md#worker-computes)，取值记在 [docs/02-environment-plan.md](../../docs/02-environment-plan.md#workload-worker)。`computes` 可省略，省略时集群只运行在控制面节点上。与 `global` worker 的差异：没有 `deployMode`；对象名前缀为 `<cluster-name>-`。

| 文件 | 用途 | 何时用 |
|---|---|---|
| [new-worker-group.yaml](new-worker-group.yaml) | 新增 worker 节点组的四个对象 | 集群运行后需要独立地址、flavor 或可用区的 worker 时 |
| [machinehealthcheck-worker.yaml](machinehealthcheck-worker.yaml) | worker MachineHealthCheck | 集群运行后需要自动修复不健康 worker 时 |

## 节点组与可用区

- `ac` 为每个 worker 节点组渲染一个 `HCSMachineTemplate`，它为该组所有机器选一个可用区：一个节点组的所有副本在同一个可用区，单个节点组不会自动跨可用区。
- 不同节点组可以选不同可用区：在 `computes[]` 中写多个条目，每个条目取消注释 `hcs` 块并设置不同的 `availabilityZone`（WW-05）。原文没有给出多可用区的完整示例。
- 未设置时取 `provider.hcs.availabilityZone`（HCS-12），再未设置时 provider 选 HCS 报告的第一个可用区。provider 拒绝 HCS 未返回的名称。
- 已存在的池管理持久盘会把替换实例锁定在该盘所在可用区；之后若模板改选其他可用区，替换会因可用区冲突失败。
- server group（`controlPlaneHA`）只作用于控制面，不作用于 worker。

## 磁盘

| 列表 | 盘 | 挂载点 | 渲染到 | 实例被替换时 |
|---|---|---|---|---|
| `ephemeral` | `var-lib-containerd`、`var-lib-kubelet` | `/var/lib/containerd`、`/var/lib/kubelet`（xfs） | `HCSMachineTemplate.spec.template.spec.dataVolumes[]` | 随新 ECS 重建为空盘 |
| `persistent` | `var-cpaas` | `/var/cpaas`（xfs） | `HCSMachineConfigPool.spec.configs[].persistentDisks[]`，slot `0` | 从旧 ECS 卸载，挂到替换实例 |
| `rawDisks` | 自定名称 | 无 | 同上，slot 接在 `var-cpaas` 之后 | 同 `persistent` |

`persistent` 或 `rawDisks` 新建 EVS 时 `sizeGiB` 必须在 `10`–`32768`；`ac` 不检查，超出时 provider 在创建节点时报错。

## 渲染出的对象

每个 `computes` 条目渲染一套对象，都在 `global` 的 `cpaas-system` 中（`<group>` = `computes[].name`，模板为 `worker`）。`MachineDeployment` 和 `KubeadmConfigTemplate` 原文没有给出渲染结果，本仓库不提供；用 `ac adm alpha cluster manifests` 后读 `<install-dir>/manifests/`。

| 对象 | 名称 | 内容（按原文） |
|---|---|---|
| `MachineDeployment` | `<cluster-name>-<group>` | 副本数、滚动策略（`maxSurge: 0`）、Kubernetes 版本、指向 bootstrap 模板和机器模板 |
| `HCSMachineTemplate` | `<cluster-name>-<group>` | 镜像、flavor、可用区、系统盘、ephemeral 盘，`configPoolRef` |
| `HCSMachineConfigPool` | `<cluster-name>-<group>` | 每个主机的主机名、网卡与 IP、持久盘、raw 盘 |
| `KubeadmConfigTemplate` | `<cluster-name>-<group>-config` | 节点加入时的引导配置 |

原文给出了一个 worker 主机渲染出的 `HCSMachineConfigPool` 和 `HCSMachineTemplate` 示例，见 [install-config-parameters.md](../../reference/source-docs-en/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.md)（Machine Config Pools 一节）。

安装后查看：

```bash
ac config use-cluster global
ac get hcsmachineconfigpool <cluster-name>-worker -n cpaas-system -o yaml
ac -n cpaas-system get machinedeployment <cluster-name>-worker \
  -o jsonpath='{.spec.template.spec.version}{"\n"}{.spec.template.spec.infrastructureRef.name}{"\n"}{.spec.template.spec.bootstrap.configRef.name}{"\n"}'
```

## 日常运维

所有命令在已登录平台的机器上执行（`ac config use-cluster global`），对象在 `cpaas-system`。用 `ac` 创建的集群，节点组的 `MachineDeployment`、`HCSMachineConfigPool`、`HCSMachineTemplate` 名为 `<cluster-name>-<group>`，`KubeadmConfigTemplate` 名为 `<cluster-name>-<group>-config`；下面用组 `worker`。`ac adm alpha cluster create` 只负责创建：不要改 `install-config.yaml` 后重跑 `create` 来扩容或加组。YAML 示例只替换 `<>` 中的值。

### 扩容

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

### 缩容

缩容删除 worker 节点及其 ECS 实例；模板中的 `dataVolumes[]` 不保留，池管理持久盘仍由池跟踪，对应主机名条目留在池中即可复用。先确认负载可容忍节点丢失、没有关键数据只存放在被删节点上。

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

3. **填写 new-worker-group.yaml**，按下表改值：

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

- 改 CPU、内存、磁盘、镜像：导出当前 `HCSMachineTemplate`，改名并删除服务端字段（同 [控制面替换步骤](../control-plane/README.md#替换控制面节点修改机器规格)），`ac apply` 后执行：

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

文件：[machinehealthcheck-worker.yaml](machinehealthcheck-worker.yaml)，`<cluster-name>` 填业务集群名（CL-11），名称见 WW-17。

- 选择器为 `cluster.x-k8s.io/deployment-name` 存在，即各 `MachineDeployment` 的 Machine；`nodeStartupTimeout: 30m`；`Ready` 为 `Unknown` 或 `"False"` 持续 `600s` 视为不健康。
- 定义在管理集群（`global`）上，作用于该业务集群。
- 前提：管理集群上至少已有一个 `MachineDeployment` 或 `KubeadmControlPlane`。
- 创建命令原文未给出（文档未说明）。
- 它依赖 Cluster API 滚动更新：原来挂载的盘被移除，新机器上换成新盘。

## 参考来源

- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/reference.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/huawei-cloud-stack.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/machine-health-check.html

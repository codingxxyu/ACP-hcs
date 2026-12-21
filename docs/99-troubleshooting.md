# 排障

`global` 安装与业务集群创建的常见问题。「联系技术支持」时附上相关命令输出和日志。

## 常用诊断命令

`global` 安装期间（bootstrap 节点上，读取 bootstrap 集群）：

```bash
<extract-dir>/res/<arch>/ac adm alpha global status
<extract-dir>/res/<arch>/ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system get pods
<extract-dir>/res/<arch>/ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system logs deployment/cluster-api-provider-hcs-manager --tail=50
```

- 安装日志：`<install-dir>/logs/ac.log`；平台安装器日志：`/var/cpaas/data/installer.log`。
- 平台装好后一段时间，安装会删除 `/var/cpaas/data/alauda.kubeconfig`。文件不存在时，等 `create` 停止后重跑 `create`，它会重新导出该文件并继续。

`global` 安装后、业务集群创建时（已登录平台的机器上）：

```bash
ac config use-cluster global
ac adm alpha cluster status --cluster <cluster-name>
ac -n cpaas-system logs deployment/cluster-api-provider-hcs-manager --tail=50
ac describe hcsmachine <machine-name> -n cpaas-system
```

## global 安装

下表中 `ac` 指 bootstrap 节点上的 `<extract-dir>/res/<arch>/ac`，`--kubeconfig /var/cpaas/data/alauda.kubeconfig` 指向 bootstrap 集群。

| 阶段 | 现象 | 原因 | 处理 |
|---|---|---|---|
| 预检 | 无法访问 IAM 端点 | `externalGlobalDomain` 或 `schema` 错误，或 bootstrap 节点无法解析/访问 IAM 端点 | 检查 `install-config.yaml` 中的 `externalGlobalDomain`、`schema`；确认 bootstrap 节点能解析并访问 `iam-apigateway-proxy.<externalGlobalDomain>` 的 `TCP/443`（`http` 时 `TCP/80`）。然后重跑 `create` |
| 1 | `setup.sh` 预检报错退出 | bootstrap 节点不满足 OS 条件（swap、AppArmor、容器运行时、`/etc/cni`、`resolv.conf` 等） | 主机未改动。修复报出的原因后重跑 `create` |
| 1 | `setup.sh` 在预检之后报错退出 | — | 在 `setup.sh` 所在目录执行 `bash cleanup.sh -y`，再重跑 `create`。`cleanup.sh -y` 会重启主机并删除 `/root/.kube` |
| 1 | 仓库检查失败 | `global.registry` 错误 | 修正后运行错误输出中带 `--reuse-manifests=false` 的命令 |
| 提交安装时 | 报 `conflict with prepared input` | bootstrap 集群启动后 `global.registry`（地址或凭据）被修改，该值已固定 | 恢复原值后重跑 `create`；要用新值，先在 `setup.sh` 目录执行 `bash cleanup.sh -y`，再重跑 |
| 2 | `ProvidersReady` 不推进 | provider 镜像或 chart 拉取失败等 | `ac --kubeconfig /var/cpaas/data/alauda.kubeconfig get apprelease -A` 和 `ac --kubeconfig /var/cpaas/data/alauda.kubeconfig get pods -A` 检查；拉不到镜像或 chart 时重新上传 payload 后重跑 `create`；否则联系技术支持 |
| 4 | `MachinesProvisioned` 不推进 | 凭据或镜像/flavor/可用区/VPC/子网/安全组名称错误；配额不足；地址被占用 | 读 provider 日志（见上）。提示配额或地址占用时在 HCS 中释放；否则带日志联系技术支持。也可 `ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system describe machine <name>` |
| 4–5 | 实例已创建但一直不加入 | 节点到 Cluster Endpoint `TCP/6443` 或镜像仓库不通 | 检查子网和安全组下节点到 Cluster Endpoint `TCP/6443` 和仓库的连通性并修复；都通时联系技术支持 |
| 5 | `ControlPlaneReady` 不推进 | bootstrap 节点不在集群 VPC 内，或到 VIP `TCP/6443` 不通 | 确认 bootstrap 节点在集群 VPC 内；在其他 VPC 时联系技术支持。在同一 VPC 时检查到 VIP `TCP/6443` 的连通性并修复；能通时联系技术支持。可 `ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system describe kubeadmcontrolplane global-control-plane` 查看 conditions |
| 5 | 显示 `readyReplicas: 0` | 正常：第 6 阶段安装网络插件前节点为 NotReady | 继续等待 |
| 6 | `PlatformInstalled` 停滞 | 安装器错误 | 读 `/var/cpaas/data/installer.log` 最后几行和最新错误，修复其指出的原因，安装器会自动重试；无法判断时联系技术支持 |
| 8 | 报没有运行中的安装器 Pod | `ac` 需先复制安装器日志才删除 bootstrap 集群 | 等 `ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system get pods` 显示 `cpaas-installer` Pod `Running` 后重跑 `create`；不恢复则联系技术支持 |
| 8 | 在等待 provider | — | 依次执行 `ac login https://<platform-address> --name <session-name>`、`ac config use-cluster global`、`ac get moduleconfigs \| grep cluster-api-provider`。两个 provider 都在时继续等；否则联系技术支持 |
| 任意 | 节点拉不到镜像 | 节点网络到仓库不通，或 payload 不完整 | 检查节点网络到仓库的连通性；payload 不完整时重新上传 |
| 任意 | `create` 因中断、报错、阶段超时停止 | — | 用同一命令重跑，已完成的工作跳过 |

## 业务集群创建

| 阶段 | 现象 | 原因 | 处理 |
|---|---|---|---|
| 预检 | 无法访问 IAM 端点 | 凭据 Secret 中 `externalGlobalDomain` 或 `schema` 错误，或运行 `ac` 的机器无法访问 IAM 端点 | 检查 Secret 中的值；确认运行 `ac` 的机器能解析并访问 `iam-apigateway-proxy.<externalGlobalDomain>` 的 `TCP/443`（`http` 时 `TCP/80`）。然后重跑 `create` |
| `[1/4] CAPI Cluster` | 一直 `NotFound` | 集群名不对 | `ac get clusters.cluster.x-k8s.io -n cpaas-system` 核对 |
| `[2/4]` / `[3/4]` | `KubeadmControlPlane` 或 `MachineDeployment` 不就绪 | 配额、地址占用、名称错误等 | 读 provider 日志；配额或地址问题在 HCS 中释放；否则带日志联系技术支持。主机名错误记录在所属 `Machine` 上 |
| `[2/4]` | `KubeadmControlPlane` 不就绪，实例为 `ACTIVE`，池中主机名带点 | `global` 上的 provider 早于 v1.0.1 | 在节点上执行 `hostname`；返回完整带点名称时升级 provider，再按原文 FQDN 迁移页（[migrate-hcs-node-fqdn-hostname.md](../reference/source-docs-en/configure/nodes/alauda_os/migrate-hcs-node-fqdn-hostname.md)）处理；前提不满足时联系技术支持 |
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

## 业务集群停在 Provisioned 或 Deleting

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

`<namespace>` 对 `ac` 创建的集群为 `cpaas-system`。日志反复出现 `ServiceAccount "sentry" not found` 时，再检查导入（平台集群记录、`capi.cpaas.io/imported` 标签、`ClusterCredential`、业务集群中的 `cpaas-system/sentry` ServiceAccount），完整命令见 [troubleshoot-cluster-not-ready.md](../reference/source-docs-en/workload_clusters/alauda_os/troubleshooting/troubleshoot-cluster-not-ready.md)。四项都通过说明导入已完成；任一项失败时联系技术支持。不要自行删除重建集群（会删除 IaaS 上的虚拟机）；重启 `global` 上的 cluster-transformer Pod 不会重新导入集群。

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

不要自行移除 `Cluster` 的 finalizer。完整说明见 [troubleshoot-cluster-stuck-deleting.md](../reference/source-docs-en/workload_clusters/alauda_os/troubleshooting/troubleshoot-cluster-stuck-deleting.md)。

## 专用镜像仓库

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

完整列表见 [workload-cluster-image-registry.md](../reference/source-docs-en/workload_clusters/alauda_os/prepare/workload-cluster-image-registry.md)（Troubleshooting 一节）。

## 节点运维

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
| 新增节点组 | 子网不可用 | 子网不在 `HCSCluster.spec.network.subnets` 中 | patch `HCSCluster` 并确认 `SubnetReady` 为 `True`（[global/worker/README.md](../global/worker/README.md#新增-worker-节点组)、[workload/worker/README.md](../workload/worker/README.md#新增-worker-节点组)） |
| 节点替换 | 因可用区冲突失败 | 已有池管理持久盘把替换实例锁定在该盘的可用区 | 使用与盘一致的可用区，或联系技术支持 |

## 参考来源

- https://docs.alauda.io/container_platform/4.5/install/alauda_os/troubleshooting.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/troubleshooting.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/troubleshooting.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/troubleshooting/troubleshoot-cluster-not-ready.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/troubleshooting/troubleshoot-cluster-stuck-deleting.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/prepare/workload-cluster-image-registry.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/huawei-cloud-stack.html

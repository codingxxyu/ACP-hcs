# 部署业务集群（workload）

> **Technology Preview**：`ac adm alpha cluster create` 属于 `ac adm alpha` 命令，Release Notes 标注为 Technology Preview。4.5 起 HCS 业务集群不能从 Web Console 创建。

`ac` 从一个 `install-config.yaml` 渲染 Cluster API 和 HCS 对象，应用到 `global` 集群，并报告创建阶段。所有对象位于 **`global` 集群**的 `cpaas-system`；机器由 `global` 上的 HCS Provider 创建和维护。不需要 bootstrap 节点。

| 文件 | 用途 |
|---|---|
| [install-config.yaml](install-config.yaml) | 完整模板，复制到该集群的 `<install-dir>` 后填写 |
| [hcs-credential.env.example](hcs-credential.env.example) | HCS 凭据模板；复制为 `hcs-credential.env`（被 `.gitignore` 忽略）后创建凭据 Secret |
| [hcs-image-configmap.yaml.example](hcs-image-configmap.yaml.example) | image ConfigMap 模板：为每个上传到 HCS 的镜像登记，供平台升级定位镜像 |
| [control-plane/README.md](control-plane/README.md) | 控制面：ELB/VIP、`controlPlaneHA`、可用区、磁盘、主机名、渲染对象、日常运维、MachineHealthCheck |
| [worker/README.md](worker/README.md) | worker：节点组、可用区、磁盘、渲染对象、扩缩容、新增节点组、MachineHealthCheck |

原文没有给出 YAML 的对象：HCS 凭据 Secret 本身（原文用 env 文件 + 命令创建）、image ConfigMap、RegistryCredential Secret。本仓库不提供它们的 YAML，下文给出原文的做法和地址。

## 前提

- [ ] `global` 集群已按 [global/README.md](../global/README.md) 部署并验证。
- [ ] [docs/01-prerequisites.md](../docs/01-prerequisites.md) 第 5、6、8 节全部勾选。
- [ ] [docs/02-environment-plan.md](../docs/02-environment-plan.md) 中 workload 相关的「必改」行已填写。
- [ ] 运行 `ac` 的机器已以平台管理员登录：

  ```bash
  ac login https://<platform-address> --name <session-name>
  ac config use-cluster global
  ```

- [ ] `global` 上已有两个 provider（用 `ac` 安装在 HCS 上的 `global` 已具备）：

  ```bash
  ac get moduleconfigs | grep cluster-api-provider
  ```

## 步骤 1. 在 global 上创建 HCS 凭据 Secret

业务集群通过名称引用 `global` 集群 `cpaas-system` 中的凭据 Secret，自身不保存内联凭据。

1. 从模板生成 env 文件（去掉注释行；`ac` 是否忽略 `--from-env-file` 中以 `#` 开头的行原文未说明，本仓库辅助命令）：

   ```bash
   grep -v '^#' workload/hcs-credential.env.example > hcs-credential.env
   ```

2. 在编辑器中填入 HCS-01 ~ HCS-06，不要在 shell 提示符下输入（shell 会把 secret key 记进历史）。每行 `key=value`，不要加引号（`ac` 会把引号当作值的一部分）；值中可以含 `=`，只有每行第一个 `=` 分隔键和值。
3. 创建 Secret 并删除文件（原文命令，`<credential-secret-name>` 见 CL-15）：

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

## 步骤 2. 为镜像登记 image ConfigMap

上传镜像到 HCS 的同时，在 `global` 上为每个镜像登记一个 ConfigMap。创建集群不读取这些 ConfigMap，但平台升级只能从它们获知各 Kubernetes 版本的镜像（ACP 无法发现 HCS 项目中的镜像）；不登记，以后升级找不到镜像。原文写明「每个 HCS 集群都需要」，包括用 YAML 创建的集群。

模板见本仓库 [hcs-image-configmap.yaml.example](hcs-image-configmap.yaml.example)（4.5.1 生成器输出的逐字内容）。操作为：

1. 复制 `hcs-image-configmap.yaml.example` 为 `hcs-image-configmap.yaml`，按文件头「使用前必改」清单填值（占位符 IMG-01 ~ IMG-07，见 [02-environment-plan.md](../docs/02-environment-plan.md#image-configmap)）。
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
| 占位符 | `<os>`（`m55`/`ko`/`ku`）；`<acp-version>`（如 `v4.5.1`）；`<kubernetes-version>`、`<etcd-tag>` 取自 Version Mapping（4.5.1 = v1.36.4-acp.4 / v3.6.13-acp.6，见 https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html#version-mapping）；`<architecture>` 为 `x86_64` 或 `aarch64` |
| 数量规则 | 每个镜像一个；每种架构一个；每个 ACP 版本每种架构只登记一个镜像；保留早期 ACP 版本的 ConfigMap |
| 混合架构 | 混合 x86_64 与 aarch64 节点池的集群，每个 image ConfigMap 都必须设置 `architecture` |

`global` 自身使用的镜像（HCS-07）：该要求写在业务集群前置条件页，`global` 的安装页没有提到。按「每个 HCS 集群都需要」理解，`global` 的镜像也应登记（推断，原文未对 `global` 单独说明）。HCS-07 与 HCS-08 是同一个镜像时只登记一次。

**检查**：

```bash
ac config use-cluster global
ac -n cpaas-system get cm -l cpaas.io/hcs-vm-template -L cpaas.io/hcs-vm-template
```

**预期结果**：有 ConfigMap 的 `HCS-VM-TEMPLATE` 列等于你的镜像名。没有时创建它。

## 步骤 3. 确认镜像仓库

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
2. 创建 RegistryCredential Secret（名称 REG-05）。原文要求：带标签 `capi.cpaas.io/provider=registry-credential`；有 `registry` 键（地址不带 scheme 和 `/v2/`）；`username`、`password` 同时设置或同时省略。创建步骤在 Create a Registry Credential（https://docs.alauda.io/container_platform/4.5/workload_clusters/how_to/create_registry_credential.html ，副本未包含），Secret 的 YAML 原文未在副本中给出。
3. 在步骤 4 中取消 `install-config.yaml` 的 `registrySecretRef` 注释块，`name` 填 REG-05，`namespace` 保持 `cpaas-system`。

绑定覆盖平台在业务集群上安装和管理的组件（如 Kube-OVN 和下发的平台模块）；不覆盖 kubeadm 管理的镜像（kube-apiserver、kube-controller-manager、kube-scheduler、etcd、CoreDNS、kube-proxy，由 Alauda OS 镜像预置）、pause 镜像和业务负载镜像。

## 步骤 4. 复制并修改 install-config.yaml

1. 为该集群建安装目录（EXE-04），复制模板并设为私有：

   ```bash
   mkdir -p <install-dir>
   cp workload/install-config.yaml <install-dir>/install-config.yaml
   chmod 600 <install-dir>/install-config.yaml
   ```

2. 按文件头「使用前必改」清单和每行的 `[必改]` / `[按需]` 标记，用 [docs/02-environment-plan.md](../docs/02-environment-plan.md) 中的值替换。字段含义见下文 [install-config.yaml 改值说明](#install-configyaml-改值说明)；第二网卡、raw 盘、节点组单独放置的写法同 [global/README.md 启用可选拓扑](../global/README.md#启用可选拓扑)。
3. `credentialRef.name` 填步骤 1 的 Secret 名（CL-15）。

**检查**：没有遗留占位符（本仓库辅助命令）：

```bash
grep -nE '^[^#]*<[^>]+>' <install-dir>/install-config.yaml
```

**预期结果**：无输出。文件中不能出现 `global` 段和 `deployMode`，出现会被拒绝。

## 步骤 5. （可选）渲染 manifests 检查

```bash
ac config use-cluster global
ac adm alpha cluster manifests --dir <install-dir> --provider hcs
```

**预期结果**：`<install-dir>/manifests/` 中每个对象一个文件（见 [渲染出的对象](#渲染出的对象)），不应用任何对象。

## 步骤 6. 创建集群

```bash
ac config use-cluster global
ac adm alpha cluster create --dir <install-dir> --provider hcs
```

- `ac` 先检查平台的 Kubernetes 和 Kube-OVN 版本、provider、镜像仓库、凭据 Secret 及其 IAM 端点；任一检查失败则不做变更，错误给出原因。
- 执行前确认凭据正确，镜像、flavor、可用区、VPC、子网、安全组名称正确。
- 不需要设置 Kubernetes、etcd、Kube-OVN 版本：`ac` 安装平台支持的最新 Kubernetes 版本（`kube-public/base-component-version` ConfigMap 的默认条目）及匹配的 etcd tag，并打印 `Pinning Kubernetes <version>, etcd <tag>`；Kube-OVN 版本取自 `global` 的 Kube-OVN 插件。镜像（HCS-08）必须携带该 Kubernetes 版本。
- `create` 在对象应用后返回，集群继续构建；加 `--wait` 等待所有阶段就绪；`--timeout`（默认 `2h`）只限制等待时间。

**预期结果**：命令打印 `Pinning Kubernetes <version>, etcd <tag>` 并无错误返回。

## 步骤 7. 监控创建

```bash
ac config use-cluster global
ac adm alpha cluster status --cluster <cluster-name>                      # prints the four stages once
ac adm alpha cluster wait-for install-complete --cluster <cluster-name>   # waits until all four are ready
```

四个阶段：`[1/4] CAPI Cluster`、`[2/4] KubeadmControlPlane`、`[3/4] MachineDeployment`、`[4/4] ClusterView`。provider 交接集群后，平台安装 Kube-OVN 和 CoreDNS。

**预期结果**：四个阶段全部就绪。否则按 [99-troubleshooting.md](../docs/99-troubleshooting.md#业务集群创建) 处理。

## 步骤 8. 验证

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

   **预期结果**：`True ControlPlaneHAReady`。其他结果见 [control-plane/README.md](control-plane/README.md#controlplaneha-与-server-group)。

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

## 步骤 9. 保留安装目录

保留 `<install-dir>/manifests/`，或在 `install-config.yaml` 中设置 `cluster.encryptionProviderConfig`（CL-14）。自动生成的加密密钥只保存在 `manifests/` 中；两者都没做而重新渲染时会生成新密钥，`manifests/` 不再记录集群实际使用的密钥。把整个 `<install-dir>` 复制到安全位置（不要提交到本仓库）。

**检查**：备份中有 `install-config.yaml`、`manifests/`、`logs/ac.log`。

## 重跑 create 的规则

`create` 只用于创建。不要对已存在的集群运行它；修改运行中的集群见 [control-plane/README.md](control-plane/README.md) 和 [worker/README.md](worker/README.md)。集群创建完成前 `create` 中断时，重跑同一命令，已完成的工作跳过。在同一目录重跑时：

- 会重建被删除的对象，但 Secret 只创建一次，之后不再改动。
- 不会覆盖被其他工具修改过的字段；渲染值不同时报字段属于其他 manager 并停止。不要删除错误中提到的对象。
- `HCSCluster` 已存在后不再修改其子网列表（`spec.network.subnets`）。
- `manifests/` 已存在时询问是否复用：回车复用；改了 `install-config.yaml` 后答 `n`；非终端时传 `--reuse-manifests=true|false`。复用时忽略 `install-config.yaml`，跳过应用前的检查。
- 不要编辑 `manifests/` 中的文件。

## 删除业务集群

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
- `--cluster global` 会被拒绝。`Cluster` 一直停在 `Deleting` 时见 [99-troubleshooting.md](../docs/99-troubleshooting.md#业务集群停在-provisioned-或-deleting)。

## install-config.yaml 改值说明

「取值来源」列为 [docs/02-environment-plan.md](../docs/02-environment-plan.md) 中的行名，「(n)」为原文模板编号。与 `global` 的文件不同：没有 `global` 段、`deployMode` 和 `provider.hcs.credential`。

### 通用与 provider.hcs

| 字段路径 | 是否必改 | 含义与约束 | 取值来源 |
|---|---|---|---|
| `cluster.clusterName` | 必改 | DNS-1123 subdomain，最多 63 字符；不能是 `global`，不能以 `global-` 开头。`Cluster` 和 `HCSCluster` 用此名，其他对象以 `<cluster-name>-` 为前缀 | [CL-11](../docs/02-environment-plan.md#平台与集群) |
| `cluster.sshKeys` | 必改 | 所有节点 `boot` 用户的 SSH 公钥 | CL-12 |
| `cluster.registrySecretRef` | 按需 | 选择专用仓库，需平台 v4.4.0+；`name` 最多 63 字符；`namespace` 只能是 `cpaas-system`；默认用 `global` 的仓库 | [REG-04 / REG-05](../docs/02-environment-plan.md#镜像仓库) |
| `cluster.encryptionProviderConfig` | 按需 | 16/24/32 字节 aescbc 密钥的 base64；默认生成且只保存在 `<install-dir>/manifests/` | CL-14 |
| `cluster.ntpServers` | 按需 | 写入 `chronyd`，优先于镜像中的时间源 | CL-13 |
| `cluster.network.podCIDR` / `serviceCIDR` / `kubeOVN.joinCIDR` | 按需 | 默认 `10.199.0.0/16` / `10.96.0.0/12` / `100.64.0.0/16`；三者互不重叠，且不与主机网络或同一 `global` 下其他集群的 CIDR 重叠；不允许 `loadBalancer` | [NET-30 ~ NET-32](../docs/02-environment-plan.md#网络) |
| `provider.hcs.imageName` (1) | 必改 | 必须携带 `ac` 将安装的 Kubernetes 版本；Alauda OS 版本与 ACP 版本匹配 | [HCS-08](../docs/02-environment-plan.md#hcs-平台) |
| `provider.hcs.flavorName` (2) | 必改 | 默认 flavor（API 名称）；`cpuCore`、`memoryGiB` 被拒绝 | HCS-10 |
| `provider.hcs.availabilityZone` (3) | 按需 | 默认 HCS 报告的第一个可用区 | HCS-12 |
| `provider.hcs.network` (4) | 必改 | `vpcName`、`securityGroupName` 全局生效；`subnetName` 为主网卡默认子网；所有子网必须属于该 VPC | NET-21 ~ NET-23 |
| `provider.hcs.elb` (5) | 必改 | 同 `global`；不要设置 `vipDomainName`。详见 [control-plane/README.md](control-plane/README.md#控制面-elb-与-vip) | NET-24 ~ NET-29 |
| `provider.hcs.rootDisk` (6) | 必改 | `type` 默认 `SSD`；`sizeGiB` 大于 0 | HCS-14 |
| `provider.hcs.diskType` (7) | 按需 | 默认 `SSD` | HCS-16 |
| `provider.hcs.controlPlaneHA` (8) | 按需 | 默认启用、`soft-anti-affinity` | WCP-03 |
| `credentialRef.name` / `namespace` | 必改 / 不改 | 步骤 1 的 Secret 名；`namespace` 只能是 `cpaas-system`；`ac` 不渲染也不删除它 | CL-15 |

### 控制面 controlPlane

| 字段路径 | 是否必改 | 含义与约束 | 取值来源 |
|---|---|---|---|
| `controlPlane.replicas` | 按需 | `1` 或 `3` 及以上奇数；单节点仅测试、不能升级 | [WCP-01](../docs/02-environment-plan.md#workload-控制面) |
| `controlPlane.hcs` (9) | 按需 | 覆盖 `flavorName`、`availabilityZone`、`rootDisk`、`subnetName`；组内 `rootDisk` 需同时写 `type` 和 `sizeGiB` | WCP-04 ~ WCP-07 |
| `controlPlane.network.additions` (10)(11) | 按需 | 附加网卡，按顺序对应 `hosts[].additionalIps`；`gateway`、`dns`、`mask` 被拒绝 | WCP-12 |
| `controlPlane.disks.ephemeral` (12) | 按需（只改大小） | `var-lib-containerd`、`var-lib-kubelet`、`var-lib-etcd`，随实例重建 | WCP-08 |
| `controlPlane.disks.persistent` (13) | 按需（只改大小） | `var-cpaas`，实例替换时保留；新建 EVS 时 `10`–`32768` | WCP-09 |
| `controlPlane.disks.rawDisks` (14) | 按需 | 供 TopoLVM 的裸块卷；其他磁盘名被拒绝 | WCP-10 |
| `controlPlane.disks.hcs.type` (15) | 按需 | 覆盖 `provider.hcs.diskType` | WCP-11 |
| `controlPlane.hosts` (16) | 必改 | 每节点一项，至少 `replicas` 项；主机名规则见 [control-plane/README.md](control-plane/README.md#主机名) | WCP-13 ~ WCP-16 |

### Worker computes

| 字段路径 | 是否必改 | 含义与约束 | 取值来源 |
|---|---|---|---|
| `computes[].name` | 按需 | DNS-1123 label，组间唯一；`control-plane` 保留；渲染对象名为 `<cluster-name>-<name>` | [WW-01](../docs/02-environment-plan.md#workload-worker) |
| `computes[].replicas` | 按需 | 默认 `0`，不能为负 | WW-02 |
| `computes[].hcs` | 按需 | 节点组覆盖，规则同 `controlPlane.hcs` | WW-04 ~ WW-07 |
| `computes[].network.additions` | 按需 | 同控制面 | WW-12 |
| `computes[].disks.ephemeral` (17) | 按需（只改大小） | 没有 `var-lib-etcd` | WW-08 |
| `computes[].disks.persistent` / `rawDisks` / `hcs.type` | 按需 | 同控制面 | WW-09 ~ WW-11 |
| `computes[].hosts` | 必改 | 至少 `replicas` 项；主机名、IP 不能与其他节点组重复 | WW-13 ~ WW-16 |

## 渲染出的对象

`ac` 把应用的对象写到 `<install-dir>/manifests/`，每个对象一个文件，都在 `global` 的 `cpaas-system`。原文没有给出完整 YAML，本仓库不提供。

| 对象 | 名称 | 说明 |
|---|---|---|
| `Secret` | `<cluster-name>-encryption-provider-config` | 加密配置，`HCSCluster` 引用 |
| `Cluster` | `<cluster-name>` | 标签 `cluster-type: HCS` |
| `HCSCluster` | `<cluster-name>` | VPC、子网清单、安全组、控制面 ELB、`controlPlaneHA`、`identityRef`；无 `controlPlaneEndpoint` |
| `HCSMachineConfigPool`、`HCSMachineTemplate`、`KubeadmControlPlane` | `<cluster-name>-control-plane` | 见 [control-plane/README.md](control-plane/README.md#渲染出的对象) |
| `HCSMachineConfigPool`、`HCSMachineTemplate`、`MachineDeployment` | `<cluster-name>-<group>` | 见 [worker/README.md](worker/README.md#渲染出的对象) |
| `KubeadmConfigTemplate` | `<cluster-name>-<group>-config` | |

凭据 Secret 和仓库 Secret 由用户管理，`ac` 不渲染也不删除。每个节点组、以及 3 副本以上的控制面，都按一次一台替换（`maxSurge: 0`），替换不需要额外 IP。

## 参考来源

- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/prepare/workload-cluster-image-registry.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/reference.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/deleting.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/troubleshooting.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/troubleshooting.html
- https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html
- https://docs.alauda.io/container_platform/4.5/overview/release_notes.html

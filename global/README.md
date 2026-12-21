# 部署 global 集群

> **Technology Preview**：`ac adm alpha global create` 属于 `ac adm alpha` 命令，Release Notes 标注为 Technology Preview。

在 bootstrap 节点上运行一次 `ac adm alpha global create`：`ac` 在 HCS 上创建 ECS 实例和控制面 ELB，安装平台，再把集群从临时 bootstrap 集群交接给 `global` 自身。完成后 `global` 的 Cluster API 对象在它自己的 `cpaas-system` 中，由它自己的 HCS Provider 管理。

| 文件 | 用途 |
|---|---|
| [install-config.yaml](install-config.yaml) | 完整模板，复制到 bootstrap 节点的 `<install-dir>` 后填写 |
| [control-plane/README.md](control-plane/README.md) | 控制面：ELB/VIP、`controlPlaneHA`、可用区、磁盘、主机名、渲染对象、日常运维、MachineHealthCheck |
| [worker/README.md](worker/README.md) | worker：节点组、可用区、磁盘、渲染对象、扩缩容、新增节点组、MachineHealthCheck |

本页命令中的 `<extract-dir>`、`<arch>`、`<install-dir>` 等取值见 [docs/02-environment-plan.md](../docs/02-environment-plan.md#执行环境)。

## 前提

- [ ] [docs/01-prerequisites.md](../docs/01-prerequisites.md) 第 1–7 节全部勾选。
- [ ] [docs/02-environment-plan.md](../docs/02-environment-plan.md) 中 global 相关的「必改」行已填写。
- [ ] 外部镜像仓库中已有目标版本的完整 payload。

## 步骤 1. 准备 bootstrap 节点

1. 按 [docs/01-prerequisites.md 第 3 节](../docs/01-prerequisites.md#3-bootstrap-节点) 准备主机，放在 `global` 集群所在的 VPC（NET-01）内。
2. 以 `root` 登录，执行该节中的自检命令。

**预期结果**：自检命令输出与注释一致。

**检查**：bootstrap 节点能解析并访问 IAM 端点（本仓库补充的检查方法，原文只写明要求可达）：

```bash
nc -vz iam-apigateway-proxy.<externalGlobalDomain> 443   # schema 为 http 时检查 80
```

输出 `succeeded` 或 `open`。不满足条件时 `setup.sh` 会在改动主机前停止，修复后重跑即可。

## 步骤 2. 解压安装包

1. 把 Core Package 上传到 bootstrap 节点并解压。解压出的 `installer/` 目录记为 `<extract-dir>`（EXE-01）。解压命令文档未给出，按安装包实际格式操作。
2. 把 ACP Common Aligned Extensions 的所有包复制到 `<extract-dir>/plugins/`。
3. 如 payload 尚未上传到外部镜像仓库，从 `<extract-dir>` 上传（步骤见 https://docs.alauda.io/container_platform/4.5/install/prepare/external-platform-image-registry.html#prepare-the-target-version-payload ，副本未包含）。

`ac` 位于 `<extract-dir>/res/<arch>/ac`（`<arch>` 为 `amd64` 或 `arm64`），保持原位使用，不需要安装。

**检查**：

```bash
ls -l <extract-dir>/res/<arch>/ac
ls <extract-dir>/plugins/
```

**预期结果**：`ac` 存在；`plugins/` 中有 Aligned Extensions 的包。

## 步骤 3. 创建安装目录

```bash
mkdir -p <install-dir>     # 原文示例 /root/global-install
```

- `ac` 不会创建该目录，也不会创建 `install-config.yaml`，缺少任一会报错退出。
- 同一次安装的所有 `ac` 命令（包括重跑 `create`）使用同一个目录。
- 安装目录不要放在本仓库的工作区内，以免把密码和 kubeconfig 提交到 Git。

安装后目录内容（除 `install-config.yaml` 外均由 `ac` 写入）：

```text
<install-dir>/
  install-config.yaml       written by you; ac never changes it
  manifests/                the rendered cluster objects
  output/kubeconfig         kubeconfig of the global cluster; it is not renewed automatically
  logs/ac.log               log of every ac run in this directory
  logs/cpaas-installer.log  copy of the platform installer log
```

不要编辑 `manifests/` 中的文件。

## 步骤 4. 复制并修改 install-config.yaml

1. 把本仓库的 [install-config.yaml](install-config.yaml) 传到 bootstrap 节点，复制为 `<install-dir>/install-config.yaml` 并设为私有（在仓库根目录执行）：

   ```bash
   cp global/install-config.yaml <install-dir>/install-config.yaml
   chmod 600 <install-dir>/install-config.yaml
   ```

2. 按文件头「使用前必改」清单和每行的 `[必改]` / `[按需]` 标记，用 [docs/02-environment-plan.md](../docs/02-environment-plan.md) 中的值替换。各字段含义见下文 [install-config.yaml 改值说明](#install-configyaml-改值说明)。
3. 需要第二网卡、raw 盘、节点组单独放置时，按 [启用可选拓扑](#启用可选拓扑) 取消对应注释块。
4. 用自签名证书时删除整个 `global.platform.cert` 字段；仓库匿名访问时同时删除 `global.registry.username` 和 `password`。

**检查**：没有遗留占位符（本仓库辅助命令，只查非注释部分）：

```bash
grep -nE '^[^#]*<[^>]+>' <install-dir>/install-config.yaml
```

**预期结果**：无输出。未知或拼错的字段会让 `ac` 在做任何变更前报错，错误给出字段路径。

## 步骤 5. （可选）渲染 manifests 检查

```bash
<extract-dir>/res/<arch>/ac adm alpha global manifests \
  --dir <install-dir> --provider <baremetal|dcs|vsphere|hcs>
```

HCS 取 `--provider hcs`。该步骤只运行不需要 bootstrap 集群的检查，把对象写到 `<install-dir>/manifests/`，不应用任何对象；`create` 以同样方式渲染。

**预期结果**：命令无错误；`<install-dir>/manifests/` 中出现[渲染对象](#渲染出的对象)。

**检查**：`ls <install-dir>/manifests/`，核对 `HCSMachineConfigPool` 中的主机名、IP、磁盘与规划一致。

`manifests/` 已存在时，`manifests` 和 `create` 会询问是否复用：回车复用；修改 `install-config.yaml` 后答 `n` 重新渲染；非终端输入时传 `--reuse-manifests=true` 或 `--reuse-manifests=false`。

- 复用：按磁盘上的文件应用，跳过渲染时的检查（如凭据是否可用）。`ac` 每次仍读取 `install-config.yaml`、校验文件、检查仓库；`global` 段的修改生效，更改后的基础设施凭据、加密密钥不生效。
- 重新渲染：替换整个 `manifests/`。已应用的 Secret 不变，更改后的基础设施凭据或加密密钥仍不生效。

## 步骤 6. 执行安装

执行前确认凭据正确，镜像、flavor、可用区、VPC、子网、安全组名称正确；错误的凭据或名称会让安装停在第 4 阶段。

```bash
<extract-dir>/res/<arch>/ac adm alpha global create --dir <install-dir> --provider hcs
```

| 参数 | 说明 |
|---|---|
| `--dir` | 安装目录，必填 |
| `--provider` | `hcs`，必须与 `install-config.yaml` 中的 provider 段一致，必填 |
| `--core-package` | 解压后的 Core Package，仅当 `ac` 不在其中运行时需要 |
| `--reuse-manifests` | 是否复用已有 `manifests/` |
| `--timeout` | 每个阶段的最长等待，各阶段分别计时，默认 `2h` |

- `create` 不接受 `--kubeconfig`。
- `ac` 先检查 IAM 端点 `<schema>://iam-apigateway-proxy.<externalGlobalDomain>`；失败则不做任何变更，错误给出端点。
- `create` 中断、报错或某阶段超时后，重新运行同一命令，已完成的工作会跳过。每个错误都会打印继续安装的命令，把其中开头的 `ac` 换成 `<extract-dir>/res/<arch>/ac`。
- 仓库检查失败时，错误还会打印带 `--reuse-manifests=false` 的命令，修正 `global.registry` 后运行它。
- bootstrap 集群启动后不要再改 `global.registry`（否则报 `conflict with prepared input`，见 [99-troubleshooting.md](../docs/99-troubleshooting.md#global-安装)）。
- `HCSCluster` 存在后，`create` 不再修改其子网列表，之后在 `install-config.yaml` 中新增或修改的子网不生效。

**预期结果**：`create` 在安装完成后无错误返回，bootstrap 集群已删除，`<install-dir>/output/kubeconfig` 已生成。

## 步骤 7. 监控安装阶段

在 bootstrap 节点另开终端：

```bash
<extract-dir>/res/<arch>/ac adm alpha global status
```

`status` 不做变更，只在 bootstrap 集群存在时可用，有阶段 `Failed` 时返回非零退出码，无法确认第 8 阶段（由 `create` 确认）。每次运行记录在 `<install-dir>/logs/ac.log`。

| # | 阶段 | 发生的事 | 完成条件 | HCS 上的观察重点 |
|---:|---|---|---|---|
| 1 | `MiniAlaudaReady` | 检查仓库，在 bootstrap 节点启动 bootstrap 集群 | bootstrap 集群和平台安装器运行 | `setup.sh` 预检失败时主机未改动 |
| 2 | `ProvidersReady` | 在 bootstrap 集群安装 Cluster Bootstrap Provider 和 HCS provider | 两个 provider Ready | 镜像或 chart 拉不到时重新上传 payload |
| 3 | `ClusterAccepted` | 应用渲染的对象 | 对象存在且无失败 | |
| 4 | `MachinesProvisioned` | provider 创建 ECS | 各节点组机器数量达标且全部 Running | 凭据、名称、配额、地址冲突在此暴露；看 `cluster-api-provider-hcs-manager` 日志 |
| 5 | `ControlPlaneReady` | 初始化控制面 | Cluster Endpoint 接受连接 | bootstrap 节点需能访问 VIP `TCP/6443`；此阶段 `readyReplicas: 0` 属正常 |
| 6 | `PlatformInstalled` | 在 `global` 上安装平台 | 安装器报告成功 | 看 `/var/cpaas/data/installer.log` |
| 7 | `HandoffVerified` | 交接后检查 `global` | 节点全部 Ready、平台负载运行、provider 资源已在 `global` 上 | |
| 8 | `Finalized` | 在 `global` 安装两个 provider，写 `output/kubeconfig`，收集安装日志，删除 bootstrap 集群 | provider 在 `global` 上 Ready、kubeconfig 可用、bootstrap 集群已删除 | |

安装期间查看 bootstrap 集群中的 Pod 和 provider 日志：

```bash
<extract-dir>/res/<arch>/ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system get pods
<extract-dir>/res/<arch>/ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system logs deployment/cluster-api-provider-hcs-manager --tail=50
```

某阶段不推进时按 [99-troubleshooting.md](../docs/99-troubleshooting.md#global-安装) 处理。

## 步骤 8. 验证

`create` 返回即安装完成，但部分平台组件还需几分钟才能就绪。原文要求先按 Validation 页面的「Additional Checks for Alauda OS」等待，再按该页面验证平台；该页不在副本中，具体检查项见 https://docs.alauda.io/container_platform/4.5/install/validation.html 。以下检查取自副本中的原文命令。

1. **登录平台并确认两个 provider 已在 `global` 上**（原文第 8 阶段排障命令）：

   ```bash
   ac login https://<platform-address> --name <session-name>
   ac config use-cluster global
   ac get moduleconfigs | grep cluster-api-provider
   ```

   **预期结果**：列出两个 provider（Cluster Bootstrap Provider 和 HCS provider）。

2. **机器与节点**（原文节点管理页的验证命令，`<cluster-name>` 为 `global`）：

   ```bash
   ac config use-cluster global
   ac get machines.cluster.x-k8s.io -n cpaas-system
   ac get nodes
   ```

   **预期结果**：每台机器 `Running`；3 个控制面节点和 3 个 worker 节点（按规划数量）全部 `Ready`。

3. **控制面 HA**（`controlPlaneHA.enabled: true`，默认）：原文只在业务集群页给出检查命令（`hcscluster <cluster-name>`）；对 `global`，`HCSCluster` 名为 `global`，按同样写法检查（推断）：

   ```bash
   ac config use-cluster global
   ac -n cpaas-system get hcscluster global \
     -o jsonpath='{range .status.conditions[?(@.type=="ControlPlaneHAReady")]}{.status}{" "}{.reason}{" "}{.message}{"\n"}{end}'
   ```

   **预期结果**：`True ControlPlaneHAReady`。其他结果见 [control-plane/README.md](control-plane/README.md#controlplaneha-与-server-group)。

4. **ELB 监听**：原文的监听检查命令写在外部负载均衡器一节，HCS 上没有单列；这里用于确认 provider 创建的 ELB 在 VIP 上应答：

   ```bash
   nc -vz <control-plane-vip> 6443
   ```

   **预期结果**：`succeeded` 或 `open`。再用浏览器打开 `https://<platform-address>`，能以平台管理员登录。

5. **平台组件、`ClusterModule` 与 Pod**（Validation 页面，`ac` 代替 `kubectl`，仍在 `global` 上）：

   ```bash
   ac config use-cluster global
   # 基础模块已部署且健康，预期输出 Completed Healthy
   ac get clustermodule global \
     -o jsonpath='{.status.base.deployStatus}{" "}{.status.base.runningStatus}{"\n"}'
   # 无 AppRelease 处于失败状态
   ac get apprelease -A
   # 核心与对齐模块报告当前阶段与版本
   ac get moduleinfo -l cpaas.io/cluster-name=global
   # cpaas-system 中关键 Pod 均 Running 或 Completed
   ac get pod -n cpaas-system
   ```

   **预期结果**：`ClusterModule/global` 输出 `Completed Healthy`；`AppRelease` 无失败；关键 Pod `Running` 或 `Completed`。`create` 返回后 Kube-OVN、认证等组件可能仍在启动，`ClusterModule/global` 会短暂显示非 `Completed Healthy`，几分钟内收敛；判定失败前重跑第一条命令直到输出 `Completed Healthy`。

6. **平台镜像源（ProductBase 与仓库）**（Validation 页面）：

   ```bash
   ac get productbase base \
     -o jsonpath='{.spec.registry.address}{"\t"}{.spec.registry.external}{"\n"}'
   # 外部仓库：address = cpaas-registry.cpaas-system，第二个值 = true
   ac -n cpaas-system get registry cpaas-registry \
     -o jsonpath='{.spec.mode}{"\t"}{.spec.endpoints}{"\t"}{.status.phase}{"\n"}'
   # 预期：mirror、准备的仓库地址、Ready
   ac -n cpaas-system get cluster global \
     -o jsonpath='{.metadata.annotations.cpaas\.io/registry-address}{"\n"}'
   # global 记录的仓库地址与 ProductBase 一致
   ac get moduleplugins                # 必需 Extension catalog 条目存在
   ac get pods --all-namespaces | awk '$4 ~ /ImagePullBackOff|ErrImagePull/'   # 无输出
   ```

   使用认证仓库时，确认拉取 Secret 存在（不要打印内容）：`ac -n cpaas-system get secret global-registry-auth`。

   **预期结果**：`ProductBase` 地址为 `cpaas-registry.cpaas-system`、第二个值为 `true`；`registry cpaas-registry` 输出 `mirror`、准备的仓库地址、`Ready`；`global` 记录相同地址；`moduleplugins` 列出必需 Extension；最后一条命令无输出（无 Pod 卡在拉镜像）。`ProductBase.status.artifacts` 中无关 Extension 的 `Absent` 条目不是失败。

7. **Cluster Plugins**（Web Console，无命令行）：打开 **管理员 > Marketplace > Cluster Plugins**，确认必需应用可用且无安装失败。

## 步骤 9. 备份安装目录

`<install-dir>` 保存 `install-config.yaml`、渲染的 manifests、`output/kubeconfig` 和日志的唯一副本；`output/kubeconfig` 和 `logs/` 只存在于此，`output/kubeconfig` 不会自动续期。回收 bootstrap 节点前把整个目录复制到安全位置（不要提交到本仓库）。

**检查**：备份位置中有 `install-config.yaml`、`manifests/`、`output/kubeconfig`、`logs/`。

安装后注意：

- `ac` 把 HCS 凭据保存在 `global` 上的 `global-credential` Secret 中。修改 IaaS 密码时需要更新该 Secret；更新命令文档未说明（业务集群凭据 Secret 的做法是 `ac patch secret ... --type=merge --patch-file=<file>`，是否适用于 `global-credential` 文档未说明）。
- 不要删除 `global` 上的 `global-credential` 和 `global-encryption-provider-config` Secret，否则无法创建新的控制面机器。
- 不要在 `global` 上删除 Cluster API `Cluster` `global`、它的 `KubeadmControlPlane` 或 provider 的基础设施对象，删除会销毁集群机器。
- 修改运行中的集群：改对象，不要改 `install-config.yaml` 后重跑 `create`。见 [control-plane/README.md](control-plane/README.md)、[worker/README.md](worker/README.md)。

下一步：[部署业务集群](../workload/README.md)。

## 删除与重来

### 安装中途失败后重来

| 情况 | 做法 |
|---|---|
| `create` 因中断、报错、阶段超时停止 | 修复原因后用同一命令重跑，已完成的工作跳过 |
| `setup.sh` 在预检之后报错退出 | 在 `setup.sh` 所在目录执行 `bash cleanup.sh -y`，再重跑 `create`。`cleanup.sh -y` 会重启主机并删除 `/root/.kube` |
| 需要改 `global.registry` 而 bootstrap 集群已启动 | 先在 `setup.sh` 目录执行 `bash cleanup.sh -y`，再重跑 `create` |
| 集群从未响应过 | 不能用 `ac` 删除，需在 HCS 侧清理失败的安装 |

### 删除 global 集群

先删除业务集群（[workload/README.md](../workload/README.md#删除业务集群)），再删除 `global`。`destroy` 使用 `global-credential` Secret 中的凭据删除 `global` 集群及其创建的 HCS 资源。

开始前：

- [ ] 平台管理的业务集群已全部删除。平台仍管理任何其他集群（包括部分创建的集群）时 `destroy` 拒绝执行，错误中列出这些集群。
- [ ] 需要保留的、挂在 `global` 实例上的盘已在 HCS 中卸载；仍挂载的盘会随实例删除。
- [ ] 执行机能访问 `global` 集群，并能以 `TCP/443` 访问 `ecs.<region>.<externalGlobalDomain>`、`evs.<region>.<externalGlobalDomain>`、`vpc.<region>.<externalGlobalDomain>`（如 bootstrap 节点）。即使 `schema` 为 `http`，`destroy` 也使用 HTTPS。

```bash
<extract-dir>/res/<arch>/ac adm alpha global destroy --kubeconfig <install-dir>/output/kubeconfig
# 无终端时：
<extract-dir>/res/<arch>/ac adm alpha global destroy --kubeconfig <install-dir>/output/kubeconfig --yes
```

`destroy` 列出每一项，要求输入集群名。删除：`HCSMachineConfigPool` 的持久盘和 raw 盘（先停实例、卸载盘）；集群所有 ECS 实例及其系统盘、数据盘和其他仍挂载的盘；控制面 ELB 及其监听、后端池、健康检查（释放 VIP、L4、L7 地址）；控制面 server group。保留：VPC、子网、安全组及规则、镜像、DNS 记录；挂在其他集群实例上的盘保留并列出；从未记录实例 ID 的 `HCSMachine` 列出，留给用户处理。

- 中断或失败后，在同一机器、以同一用户、用同一 kubeconfig 重跑，`destroy` 从确认时保存的计划继续（计划中含基础设施凭据）；仍有残留时错误给出计划文件路径，清理后删除该文件。
- 集群以 `401`、`403` 或不受信任证书拒绝 kubeconfig 时，`destroy` 不删除任何东西就停止。
- `destroy` 不改动 bootstrap 节点。`ac adm alpha cluster destroy --cluster global` 会被拒绝。

## install-config.yaml 改值说明

「取值来源」列为 [docs/02-environment-plan.md](../docs/02-environment-plan.md) 中的行名。「(n)」为原文模板编号，与 YAML 行注释一致。

### 通用与 provider.hcs

| 字段路径 | 是否必改 | 含义与约束 | 取值来源 |
|---|---|---|---|
| `global.registry.address` | 必改 | 外部镜像仓库 `<host>[:<port>]`，不带 scheme 和 `/v2/`；仓库用 IPv6 时用域名 | [REG-01](../docs/02-environment-plan.md#镜像仓库) |
| `global.registry.username` / `password` | 必改或删除 | 同时设置，或同时删除（匿名）；不能只设一个 | REG-02 / REG-03 |
| `global.platform.address` | 必改 | 域名或 IP，不带 scheme 和端口 | [CL-01](../docs/02-environment-plan.md#平台与集群) |
| `global.platform.username` | 按需 | 默认 `admin@cpaas.io`，小写 | CL-02 |
| `global.platform.password` | 必改 | 8–32 字符，含字母、数字和 `!#$%&()*+=?@^_~-` 中的符号；以 `!`、`*`、`&` 等开头时加引号 | CL-03 |
| `global.platform.extraAddresses` | 按需 | 控制台的其他地址，不带端口；`ac` 不自动加入控制面 VIP | CL-04 |
| `global.platform.cert` | 必改或删除 | PEM（`certificateFile` + `privateKeyFile`）或 PKCS#12（`pkcs12CertificateFile` + `pkcs12Password`，含 CA 链被拒绝）；绝对路径；覆盖 `address` 和 `extraAddresses` 中的域名；删除整个字段即用自签名 | CL-05 ~ CL-08 |
| `cluster.sshKeys` | 必改 | 所有节点 `boot` 用户的 SSH 公钥 | CL-09 |
| `cluster.ntpServers` | 按需 | 写入 `chronyd`，优先于镜像中的时间源；为空时用镜像配置 | CL-10 |
| `cluster.network.podCIDR` / `serviceCIDR` / `kubeOVN.joinCIDR` | 按需 | 默认 `10.199.0.0/16` / `10.96.0.0/12` / `100.64.0.0/16`，三者互不重叠；HCS 上不允许 `loadBalancer`，整段可省略 | [NET-10 ~ NET-12](../docs/02-environment-plan.md#网络) |
| `provider.hcs.credential` (1) | 必改 | `accessKey`、`secretKey`、`projectID`、`region`、`externalGlobalDomain`（不带 scheme）必填；`schema` 默认 `https`。渲染为 `global-credential` Secret；`credentialRef` 被拒绝 | [HCS-01 ~ HCS-06](../docs/02-environment-plan.md#hcs-平台) |
| `provider.hcs.imageName` (2) | 必改 | 上传到 HCS 的 Alauda OS 镜像名；所有节点由它创建；版本与 ACP 匹配 | HCS-07 |
| `provider.hcs.flavorName` (3) | 必改 | 默认 flavor（API 名称）；除非每个节点组都设置 `hcs.flavorName`。节点组上的 `cpuCore`、`memoryGiB` 被拒绝 | HCS-09 |
| `provider.hcs.availabilityZone` (4) | 按需 | 默认可用区；未设置时取 HCS 报告的第一个可用区 | HCS-11 |
| `provider.hcs.network` (5) | 必改 | `vpcName`、`securityGroupName` 作用于所有节点，节点组不能改；`subnetName` 为主网卡默认子网。文件中的所有子网都必须在该 VPC 中，`ac` 把它们汇总到 `HCSCluster` | NET-01 ~ NET-03 |
| `provider.hcs.elb` (6) | 必改 | `vipAddress`（VIP 子网内 IPv4）；`vipSubnetName` 可选；`l4.ips`、`l7.ips` 各恰好 2 个不同 IPv4；`l4/l7.subnetName` 可选。详见 [control-plane/README.md](control-plane/README.md#控制面-elb-与-vip) | NET-04 ~ NET-09 |
| `provider.hcs.rootDisk` (7) | 必改 | 系统盘；`type` 默认 `SSD`（`SSD`/`SAS`/`SATA`）；`sizeGiB` 大于 0 | HCS-13 |
| `provider.hcs.diskType` (8) | 按需 | 数据盘和持久盘的 EVS 类型，默认 `SSD` | HCS-15 |
| `provider.hcs.controlPlaneHA` (9) | 按需 | 默认启用、`soft-anti-affinity`；详见 [control-plane/README.md](control-plane/README.md#controlplaneha-与-server-group) | GCP-03 |

### 控制面 controlPlane

| 字段路径 | 是否必改 | 含义与约束 | 取值来源 |
|---|---|---|---|
| `controlPlane.replicas` | 按需 | `1` 或 `3` 及以上奇数（堆叠 etcd）；单节点仅测试、不能升级 | [GCP-01](../docs/02-environment-plan.md#global-控制面) |
| `controlPlane.deployMode` | 按需 | `normal`（默认）或 `base`。`base` 打标签 `node-role.kubernetes.io/cpaas-system: "true"`，加污点 `node-role.kubernetes.io/control-plane:NoSchedule` 和 `node-role.kubernetes.io/cpaas-system:NoSchedule`；任一组用 `base` 时整个平台以 `base` 模式安装，`base` 组合计至少 1 个副本 | GCP-02 |
| `controlPlane.hcs` (10) | 按需 | 覆盖 `flavorName`、`availabilityZone`、`rootDisk`、`subnetName`；只保留不同的字段；组内 `rootDisk` 需同时写 `type` 和 `sizeGiB` | GCP-04 ~ GCP-07 |
| `controlPlane.network.additions` (11)(12) | 按需 | 附加网卡，按顺序对应 `hosts[].additionalIps`；`gateway`、`dns`、`mask` 被拒绝 | GCP-12 |
| `controlPlane.disks.ephemeral` (13) | 按需（只改大小） | `var-lib-containerd`、`var-lib-kubelet`、`var-lib-etcd`，随实例重建；保留名称 | GCP-08 |
| `controlPlane.disks.persistent` (14) | 按需（只改大小） | `var-cpaas`，实例替换时保留；新建 EVS 时 `10`–`32768`，`ac` 不检查，超出时 provider 在创建节点时报错 | GCP-09 |
| `controlPlane.disks.rawDisks` (15) | 按需 | 供 TopoLVM 的裸块卷；其他磁盘名被拒绝 | GCP-10 |
| `controlPlane.disks.hcs.type` (16) | 按需 | 覆盖 `provider.hcs.diskType` | GCP-11 |
| `controlPlane.hosts` (17) | 必改 | 每节点一项，至少 `replicas` 项；`hostname` 为集群内唯一的 DNS-1123 subdomain；`ip` 为主网卡 IPv4；`additionalIps` 每块附加网卡一个 | GCP-13 ~ GCP-16 |

### Worker computes

`controlPlane` 的字段规则同样适用于每个 `computes[]` 条目，下表只列 worker 自己的字段和规则不同的字段。

| 字段路径 | 是否必改 | 含义与约束 | 取值来源 |
|---|---|---|---|
| `computes[]` | 按需 | 默认 `[]`；省略时平台只运行在控制面节点上 | [GW-01](../docs/02-environment-plan.md#global-worker) |
| `computes[].name` | 按需 | DNS-1123 label，组间唯一；`control-plane` 保留；渲染对象名为 `global-<name>` | GW-01 |
| `computes[].replicas` | 按需 | 默认 `0`，不能为负 | GW-02 |
| `computes[].deployMode` | 按需 | `base` 时打标签 `node-role.kubernetes.io/cpaas-system: "true"`，加污点 `node-role.kubernetes.io/cpaas-system:NoSchedule` | GW-03 |
| `computes[].hcs` | 按需 | 节点组覆盖，规则同 `controlPlane.hcs` | GW-04 ~ GW-07 |
| `computes[].network.additions` | 按需 | 同控制面 | GW-12 |
| `computes[].disks.ephemeral` (18) | 按需（只改大小） | 没有 `var-lib-etcd`；保留 `var-lib-containerd`、`var-lib-kubelet` | GW-08 |
| `computes[].disks.persistent` / `rawDisks` / `hcs.type` | 按需 | 同控制面 | GW-09 ~ GW-11 |
| `computes[].hosts` | 必改 | 至少 `replicas` 项；主机名、IP 不能与其他节点组重复 | GW-13 ~ GW-16 |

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

在模板中操作：把 `network.additions: []` 换成注释中的 `additions:` 块，`subnetName` 填 GCP-12 / GW-12；把每个主机的 `additionalIps: []` 填成 `[<该主机第二块网卡 IP>]`（GCP-16 / GW-16）。provider 只给网卡配子网和静态 IP，不支持声明网卡用途、按网卡设默认网关、静态路由或路由 metric、按网卡设 DNS。

**raw 盘**：把节点组 `disks` 下的 `rawDisks: []` 换成注释中的块（原文示例 `name: data-001`，`sizeGiB: 50`）。raw 盘成为无挂载路径、无文件系统的持久盘，供 TopoLVM 等使用；滚动替换时同一块 EVS 重新挂到新实例，不会被自动格式化或挂载。

**节点组单独放置**：取消节点组的 `hcs` 块注释，只保留与 `provider.hcs` 不同的字段。要把 worker 分布到多个可用区，在 `computes[]` 中写多个条目，每个条目设置不同的 `hcs.availabilityZone`；单个节点组不会自动跨可用区。原文没有给出多可用区的完整示例。

## 渲染出的对象

`ac adm alpha global manifests`（或 `create`）在 `<install-dir>/manifests/` 中写出以下对象，均在 `cpaas-system`。原文没有给出这些对象的完整 YAML，本仓库不提供；以实际渲染结果为准。

| 对象 | 名称 | 说明 |
|---|---|---|
| `Secret` | `global-encryption-provider-config` | 加密配置，`HCSCluster` 引用 |
| `Secret` | `global-credential` | HCS API 凭据，`HCSCluster.spec.identityRef` 引用 |
| `Cluster` | `global` | |
| `HCSCluster` | `global` | 网络、子网、控制面 ELB、`controlPlaneHA`；`ac` 不写 `controlPlaneEndpoint`，由 provider 根据 ELB 设置 |
| `KubeadmControlPlane`、`HCSMachineTemplate`、`HCSMachineConfigPool` | `global-control-plane` | 见 [control-plane/README.md](control-plane/README.md#渲染出的对象) |
| `MachineDeployment`、`HCSMachineTemplate`、`HCSMachineConfigPool` | `global-<group>` | 每个 `computes` 条目一套，见 [worker/README.md](worker/README.md#渲染出的对象) |
| `KubeadmConfigTemplate` | `global-<group>-config` | 每个 `computes` 条目一个 |
| `ConfigMap` | `dcs-import-extra-resources` | 安装器在交接前读取的清单，各 provider 同名 |

## 参考来源

- https://docs.alauda.io/container_platform/4.5/install/alauda_os/
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/reference.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/troubleshooting.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/deleting.html
- https://docs.alauda.io/container_platform/4.5/install/prepare/communication_matrix.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/huawei-cloud-stack.html

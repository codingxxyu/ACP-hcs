# global 集群部署（HCS）

> **本文导航**：本次三节点 Global（单集群、非容灾 PoC）执行 [第一部分](#第一部分本次现场部署三节点-global单集群)；其他环境或通用双集群方案参考 [第二部分](#第二部分通用参考双集群与其他环境)。

> **Technology Preview**：`ac adm alpha global create` 属于 `ac adm alpha` 命令，Release Notes 标注为 Technology Preview。项目立项和合同中需要说明。

用 `ac adm alpha global create` 在 Huawei Cloud Stack（HCS）上安装 Alauda Container Platform（ACP）4.5.1 的 `global` 集群。`ac` 在 HCS 上创建 ECS 实例和控制面 ELB，安装平台，再把集群从临时 bootstrap 集群交接给 `global` 自身。完成后 `global` 的 Cluster API 对象在它自己的 `cpaas-system` 中，由它自己的 HCS Provider 管理。

业务集群（workload）的创建见 [workload/README.md](../workload/README.md)，本文完成后才能开始。

## 文件

编号即执行顺序。通用模板复制一份改完再用，模板本身不含真实值；`02-global-only.yaml` 是本次三节点专用模板，`poc-install/` 两个文件是本次 PoC 已填测试值的专用输入（含测试凭据），直接使用、不要修改。

| 文件 | 用途 | 时机 | 要填的值（行名） |
|---|---|---|---|
| [01-mirror-registry-auth.txt.example](01-mirror-registry-auth.txt.example) | mirror-registry 仓库凭据文件：只有两行，第 1 行用户名、第 2 行密码 | 前置条件 1.2，仅无外部镜像仓库（离线）时 | REG-02 / REG-03 |
| [02-install-config.yaml](02-install-config.yaml) | 完整模板，复制到 bootstrap 节点的 `<install-dir>` 后填写 | 步骤 4 | 文件头「使用前必改」清单 → 参数表行名 |
| [02-global-only.yaml](02-global-only.yaml) | 本次三节点 Global 专用模板（无独立 worker），已预填现场参数，凭据为占位符 | 第一部分，其他环境做同构部署时 | 仓库/平台密码、AK/SK、SSH 公钥 |
| [poc-install/install-config.yaml](poc-install/install-config.yaml) | 本次 PoC 已填测试值的安装配置（含测试 AK/SK、仓库账号、平台密码、公钥） | 第一部分第 3 节，复制到安装目录使用 | 无（全部已填妥） |
| [poc-install/mirror-registry-auth.txt](poc-install/mirror-registry-auth.txt) | 本次 PoC mirror-registry 测试凭据 | 第一部分第 5 节 | 无 |
| [03-machinehealthcheck-control-plane.yaml](03-machinehealthcheck-control-plane.yaml) | 控制面 MachineHealthCheck，安装完成后需要自动修复不健康控制面节点时用 | 部署后运维 | GCP-17；`<cluster-name>` = `global` |
| [04-machinehealthcheck-worker.yaml](04-machinehealthcheck-worker.yaml) | worker MachineHealthCheck，安装完成后用 | 部署后运维 | GW-17；`<cluster-name>` = `global` |
| [05-new-worker-group.yaml](05-new-worker-group.yaml) | 新增 worker 节点组的四个对象，安装后需要独立地址、flavor 或可用区的 worker 时用 | 部署后运维 | GW-18 ~ GW-27 |

### Secret 清单

部署涉及的 Secret（不含业务负载的）：

| Secret | 谁创建 | 来源 / 要填的值 | 说明 |
|---|---|---|---|
| `global-credential` | `ac` 渲染 | [02-install-config.yaml](02-install-config.yaml) 的 `provider.hcs.credential`（HCS-01 ~ HCS-06） | `HCSCluster.spec.identityRef` 引用；修改 IaaS 密码时需要更新（方法原文未说明）；不要删除，否则无法创建新的控制面机器 |
| `global-encryption-provider-config` | `ac` 渲染 | 自动生成 | 加密配置，`HCSCluster` 引用；不要删除 |
| `global-registry-auth` | 安装流程创建 | [02-install-config.yaml](02-install-config.yaml) 的 `global.registry`（REG-02 / REG-03） | 使用认证仓库时在验证阶段确认存在，不要打印内容 |

## 第一部分：本次现场部署（三节点 Global，单集群）

### 1. 部署范围与执行方式

本次为单集群、非容灾部署：三个控制面节点同时承载平台组件，**不创建独立 worker 和业务集群**。156.3.1.50 已由虚拟机占用，保留该虚拟机，新 ELB VIP 规划为 156.3.1.63。

使用 ACP 4.5.1 的 `ac`，安装命令属于 Technology Preview。按编号在同一个 root Bash 会话中分段执行，每段检查通过再继续。第一部分的环境变量、目录与第二部分的通用示例相互独立，不要混用。

### 2. 核对现场地址、资源与网络

| 角色 | 地址 |
|---|---|
| 现有 bootstrap（kind） | 私网 156.3.1.26，EIP 172.27.244.137 |
| global-cp-0 | 156.3.1.60 |
| global-cp-1 | 156.3.1.61 |
| global-cp-2 | 156.3.1.62 |
| ELB VIP 和平台主入口 | 156.3.1.63 |
| 计划使用的 EIP，平台额外入口 | 172.27.245.168 |
| ELB L4 | 156.3.1.64、156.3.1.65 |
| ELB L7 | 156.3.1.66、156.3.1.67 |

原计划的 156.3.1.25 和 156.3.1.56 已分配给 global-master01 和 global-master03。156.3.1.128 尚未核实。新建模式下为 controlPlane.hosts 填写三个空闲 IP，保留现有 ECS。

**子网已确认**。`subnet-ee80` 为 `156.3.1.0/24`，网关 `156.3.1.1`，DNS 为 `172.27.194.10` 和 `172.27.194.11`。DHCP 已启用，自动分配池为 `156.3.1.2–156.3.1.254`，已用 13 / 可用 240（2026-12-23 截图）。IP 地址管理已核对（2026-12-23），规划地址 156.3.1.60 至 156.3.1.67 按原规划使用，未在 HCS 预留。已占用地址：.1 网关、.22（workloadcluster-master02）、.25（global-master01）、.26（kind）、.35（ecs-e698）、.41（elb-Alauda）、.50（global-ha）、.56（global-master03）、.95（workload-ha）、.120（workloadcluster-master01）等，共 14 条记录。

**ELB 地址分工**。控制面只需一个新 ELB，由 HCS Provider 创建。VIP 是访问入口，另外两组地址供混合负载均衡内部使用，四层和七层各两个。现有 `elb-Alauda` 未开启混合负载均衡，已使用 `156.3.1.41`，不要把该地址填入新配置。保留现有实例时确认仍有新建一个 ELB 的配额。**不要预建 ELB 或绑定 VIP**。

平台主地址为 156.3.1.63。172.27.245.168 已写入 global.platform.extraAddresses，仅声明额外入口。安装后按第 8 节绑定。

本次 PoC 在现有 Ubuntu 22.04 主机 `kind` 上执行安装，兼作 mirror-registry（`156.3.1.26:443`，用户 `alauda`）。确认 443 空闲、磁盘至少 500 GB，安装后长期保留该机。它不加入 Global 集群。下表新节点参数参照该机预填，规格和可用区已按截图确认（见下）。

| 参数 | 预填值 |
|---|---|
| VPC / 主子网 / 安全组 | `vpc-uob-ai-coding` / `subnet-ee80`（DHCP 型）/ `default` |
| 可用区 / 规格 | `X86_AZ` / `s2.16u32g.cce.x86`，每节点 16 核、32 GB |

**API 参数已于 2026-12-23 全部确认**，无需再向管理员核对：

| 参数 | 值 | 确认方式 |
|---|---|---|
| projectID | `954be3ca2ea042d9af26f4d46c4e56a7` | 我的设置 → 资源空间，`sa-fb-1_UOB-AI-Coding` 行 ID（勿用企业项目同步状态 ID） |
| region | `sa-fb-1` | kind 上 `nc -vz` 验证 `ecs/evs/vpc.sa-fb-1.fincloud.com` 443 均通 |
| externalGlobalDomain | `fincloud.com` | kind 上 `nc -vz iam-apigateway-proxy.fincloud.com 443` 通（172.27.194.2） |

可用区、规格、镜像、VPC 也已按截图确认（2026-12-23）：现有 global-master01 实例即 `s2.16u32g.cce.x86` / `X86_AZ` / `vpc-uob-ai-coding`；ECS 创建页可选 `X86_AZ`，私有镜像 `alaudaos-4.5.1-x86`（SUSE，系统盘 100 GB，与 `rootDisk.sizeGiB: 100` 一致，静态注入镜像）。控制台为 `https://console.fincloud.com`。

安装期间保持 kind 私网地址固定。按 [Global 前置条件](#1-前置条件) 核对安装包、权限、主机自检和安全组。此配置需要 3 台 ECS（合计 48 核、96 GB）、1 个 ELB、默认 1 个控制面 server group、15 块 SSD 共 1260 GiB（含系统盘，不含 bootstrap），配额已确认满足（2026-12-23）。IMS 镜像已按截图确认：`alaudaos-4.5.1-x86`（SUSE，系统盘 100 GB），规格支持 x86-64-v2。确认预填 Pod、Service、Join 网段与现场路由无冲突。

**集群网段（已预填，不用逐项改）**：Pod CIDR `100.100.10.0/24`、Service CIDR `100.100.20.0/24`、Kube-OVN Join CIDR `100.64.0.0/16`。与客户核对 VPC、专线、VPN、其他集群和已有路由，特别是 100.64.0.0/10 的使用情况。每个 /24 总共只有 256 个地址，可分配数更少；分别统计平台组件、滚动升级峰值所需的 Pod IP 和 ClusterIP，再留扩容余量。容量不足或有重叠时在安装前修改安装 YAML 的 `cluster.network`，扩大掩码范围时重新核对网络边界。

### 3. 准备安装包、安装副本与 SSH 密钥

从 Customer Portal 的 Marketplace → Batch Download → Install 选择 4.5.1 和目标架构，取 Core、Common Aligned 和 Common Agnostic 三组包；OS 下载页取同版 qcow2（已上传 HCS，见第 2 节）。把项目放在 kind 的 /root/ACP_HCS，将 Core 的 tar 归档命名为 /root/packages/core.tar，Aligned 的 tgz 放在 /root/packages/aligned/，Agnostic 放在 /root/packages/agnostic/，另建 /root/packages/publish/ 供第 10 节使用。确认校验值与下载记录一致。

登录 kind（内网 156.3.1.26 或 EIP 172.27.244.137），以 root 操作。首次安装用空目录；`cp -n` 不会覆盖已有文件，重试时保留原安装目录，不要静默复用旧副本。

```bash
umask 077
D=/root/global-install
mkdir -p "$D" /root/.ssh
# 使用仓库中的 PoC 测试配置（Git 克隆已包含，含测试凭据）
cp -n /root/ACP_HCS/global/poc-install/install-config.yaml "$D/install-config.yaml"
chmod 600 "$D/install-config.yaml"
# 已有密钥时跳过生成，查看实际使用的 .pub 文件
test -f /root/.ssh/acp || ssh-keygen -t ed25519 -f /root/.ssh/acp
cat /root/.ssh/acp.pub
```

[PoC 配置](poc-install/install-config.yaml) 已填测试 AK/SK、仓库账号、平台密码和公钥，`projectID`、`region`、`externalGlobalDomain` 也已填妥并实测确认（2026-12-23，见第 2 节参数表），可直接使用，无需再编辑。其他环境请从 [空白凭据模板](02-global-only.yaml) 复制，在安装目录内替换以下字段中带尖括号的内容，保留单引号。值内的单引号写成两个单引号。

| 字段 | 填写内容 |
|---|---|
| global.registry | 仓库地址 host:port、用户名、密码，地址不带协议或路径 |
| global.platform.password | admin@cpaas.io 的密码，8–32 位，含字母、数字和 `!#$%&()*+=?@^_~-` 中的符号。默认使用平台自签证书 |
| cluster.sshKeys | SSH 公钥文件 .pub 的完整一行 |
| provider.hcs.credential | My Settings → Access Keys 取 AK/SK，Resource Spaces 取项目 ID。region API 名、外部根域名（不含协议）本次已确认为 `sa-fb-1` / `fincloud.com`，其他环境向管理员获取 |

### 4. 解压并设置现场命令环境

```bash
tar -xf /root/packages/core.tar -C /root
cp /root/packages/aligned/*.tgz /root/installer/plugins/
ls /root/installer/plugins/
find /root/installer -name product.yaml -exec grep -H -F 1.36.4-acp.4 {} \;
```

若版本字段未直接列出，以 Core 发布清单核对。确认解压路径为 /root/installer，版本匹配且 plugins 内有全部 Aligned 包。**不要复制 Agnostic**（第 10 节通过 Violet 发布）。若重新登录终端，重新执行以下环境设置。

```bash
D=/root/global-install
I=/root/installer
PLATFORM=156.3.1.63          # global.platform.address
REG=156.3.1.26:443           # global.registry.address
USER_REG=alauda              # global.registry.username
REGION=sa-fb-1               # provider.hcs.credential.region
DOMAIN=fincloud.com          # provider.hcs.credential.externalGlobalDomain
case "$(uname -m)" in
  x86_64) ARCH=amd64 ;;
  aarch64) ARCH=arm64 ;;
esac
AC="$I/res/$ARCH/ac"
ls -l "$AC"
getent hosts "$PLATFORM"
nc -vz "iam-apigateway-proxy.$DOMAIN" 443
for api in ecs evs vpc; do nc -vz "$api.$REGION.$DOMAIN" 443; done
```

确认 ac 可执行，平台地址可解析，四个 API 均可达（2026-12-23 已实测通过）。VIP 由后续创建，此时不要求 6443 已监听。

<a id="poc-upload"></a>
### 5. 安装 mirror-registry 并上传 payload

本次 kind 兼作 mirror-registry，使用[仓库测试凭据](poc-install/mirror-registry-auth.txt)，跳过凭据模板复制和编辑。准备 500 GB 以上空间，将同架构 mirror-registry 包解压至 /root/mirror，确认 443 空闲。保留该主机和数据盘，安装后长期保留。使用私有 CA 时将签发链纳入上传机和节点信任，证书 SAN 应覆盖访问地址；若节点无法信任该链，改用已受信的仓库后再安装。

```bash
cd /root/mirror
install -m 600 /root/ACP_HCS/global/poc-install/mirror-registry-auth.txt /root/mirror/mirror-registry-auth.txt
./mirror-registry install --auth-file mirror-registry-auth.txt --data-dir /cpaas/registry --listen 443
```

**上传** 在受控终端运行，关闭命令跟踪。密码由工具作为参数接收，运行期间可能对有权限查看进程的用户可见。

```bash
cd "$I"
curl -sS -o /dev/null -w '%{http_code}\n' "https://$REG/v2/"
```

200 或 401 表示 HTTPS 端点有响应，仍需验证实际推送权限。证书报错先检查域名和 CA。以下两次上传都必须成功。

```bash
(
  set -e
  set +x
  read -rsp '仓库密码 > ' PASS
  echo
  bash res/upload.sh all "$REG" "$USER_REG" "$PASS"
  bash res/upload.sh necessary "$REG" "$USER_REG" "$PASS"
  echo '两次上传成功'
)
```

核对仓库中已有本版产品镜像、版本控制器、安装制品及插件，保留策略不会清理它们。缺包检查 plugins，拒绝推送检查项目路径和写权限。

### 6. 渲染 manifests 并创建 Global

回到安装目录执行以下命令，重新设置 D，避免使用双集群目录。

```bash
D=/root/global-install
AC=/root/installer/res/amd64/ac
"$AC" adm alpha global manifests --dir "$D" --provider hcs
ls "$D/manifests"
```

核对渲染成功、控制面副本数为 3、机器池的三个主机名和 IP 与第 2 节上表一致。配置未变时复用 manifests（回车确认）。若首次创建前修改了安装配置，提示复用时选 n 重新渲染。渲染失败先修复 install-config.yaml，**禁止直接编辑 manifests**。

```bash
"$AC" adm alpha global create --dir "$D" --provider hcs
```

### 7. 监控 8 个阶段

等待安装的 8 个阶段完成。可在 kind 另开终端运行 `"$AC" adm alpha global status` 查看进度（bootstrap 集群存在时可用）。

| # | 阶段 | 发生的事 | 完成条件 |
|---:|---|---|---|
| 1 | `MiniAlaudaReady` | 检查仓库，启动 bootstrap 集群 | bootstrap 集群和平台安装器运行 |
| 2 | `ProvidersReady` | 在 bootstrap 集群安装 Cluster Bootstrap Provider 和 HCS provider | 两个 provider Ready |
| 3 | `ClusterAccepted` | 应用渲染的对象 | 对象存在且无失败 |
| 4 | `MachinesProvisioned` | provider 创建 ECS | 3 台机器全部 Running；凭据、名称、配额、地址冲突在此暴露 |
| 5 | `ControlPlaneReady` | 初始化控制面 | Cluster Endpoint 接受连接；bootstrap 需能访问 VIP `TCP/6443`；此阶段 `readyReplicas: 0` 属正常 |
| 6 | `PlatformInstalled` | 在 `global` 上安装平台 | 安装器报告成功 |
| 7 | `HandoffVerified` | 交接后检查 `global` | 节点全部 Ready、平台负载运行 |
| 8 | `Finalized` | 在 `global` 安装两个 provider，写 output/kubeconfig，删除 bootstrap 集群 | provider Ready、kubeconfig 可用 |

失败时查看安装目录 `$D/logs/ac.log` 和 `cpaas-installer.log`，按 [排障表](#8-排障) 处理。第 4 阶段先核对凭据和资源名称，第 5 阶段检查 kind 到 VIP 的 TCP 6443。**不要删除资源重试**；中断后重跑同一 `create` 命令即可，已完成的工作会跳过。

### 8. 验收、绑定 EIP 并登记 Global 镜像

`create` 返回即安装完成，部分平台组件还需几分钟就绪。先完成以下检查：

1. 从 kind 所在内网打开 `https://156.3.1.63`，确认平台登录正常。在 HCS → 弹性负载均衡 → 负载均衡器中按服务地址 156.3.1.63 找到 ACP 新建的实例，核对 443 监听和后端健康状态。不要操作 156.3.1.41 的 elb-Alauda。
2. 在弹性 IP 列表查看 172.27.245.168 当前归属。若已绑定目标 ELB，直接验证。若绑定 global-ha 或其他资源，确认可以中断原入口并安排切换后才解绑，保留 EIP，不要释放。若还需保留原入口，先停止切换。
3. 在新 ELB 的“基本信息 → 弹性IP → 绑定弹性IP”选择空闲的 172.27.245.168，确认服务地址为 156.3.1.63 后提交。若列表中不可选，核实项目、区域、权限和绑定状态。
4. 从能路由到该 EIP 的客户端登录 `https://172.27.245.168`，确认与内网入口为同一平台。若改用自有证书，IP SAN 需包含两个地址。

```bash
"$AC" login "https://${PLATFORM:?请先设置新 VIP}" --name hcs-global
"$AC" config use-cluster global
"$AC" get moduleconfigs | grep cluster-api-provider
"$AC" get nodes -o wide
"$AC" -n cpaas-system get machines.cluster.x-k8s.io
"$AC" get clustermodule global -o jsonpath='{.status.base.deployStatus}{" "}{.status.base.runningStatus}{"\n"}'
"$AC" -n cpaas-system get registry cpaas-registry -o yaml
"$AC" -n cpaas-system get pods
```

确认 3 台机器 Running、3 个节点 Ready、地址与第 2 节上表一致、两个 provider（Cluster Bootstrap Provider、HCS Infrastructure Provider）已出现在 global 上、基础模块 Completed Healthy、仓库 Ready 且端点为 `156.3.1.26:443`，管理员可登录控制台。

**登记 Global 镜像（供后续升级定位镜像）**。每个上传到 HCS 的镜像都要在 `global` 上登记 image ConfigMap：创建集群不读取它，但以后升级只能靠它找到镜像。从[镜像登记模板](../workload/02-hcs-image-configmap.yaml.example) 复制现场文件并按下表替换所有同名占位符，镜像变体和架构按实际下载包选择。

```bash
umask 077
D=/root/global-install
cp -n /root/ACP_HCS/workload/02-hcs-image-configmap.yaml.example "$D/image.yaml"
vi "$D/image.yaml"
```

| 占位符 | ACP 4.5.1 填法 |
|---|---|
| `<os>` | `m55`、`ko` 或 `ku` |
| `<arch-in-name>` / `<architecture>` | x86 分别填 `x86-64` / `x86_64`，ARM 两处均填 `aarch64` |
| `<acp-version>` | 两处都只填 `4.5.1`，模板已有前缀 v |
| `<image-name>` | 与安装 YAML 的 `provider.hcs.imageName` 完全一致，本次为 `alaudaos-4.5.1-x86` |
| `<kubernetes-version>` / `<etcd-tag>` | 分别填 `v1.36.4-acp.4` / `v3.6.13-acp.6` |

```bash
"$AC" config use-cluster global
"$AC" -n cpaas-system get cm -l cpaas.io/hcs-vm-template -L cpaas.io/hcs-vm-template
"$AC" -n kube-public get cm base-component-version -o yaml
```

确认默认 Kubernetes 版本与镜像一致。同版本同架构已有正确记录时跳过下面的 apply，有冲突时先核实镜像名；以后创建业务集群若共用同一镜像，只登记一次。

```bash
"$AC" apply -f "$D/image.yaml"
"$AC" get -f "$D/image.yaml" -o yaml
```

确认版本标签为 v4.5.1，架构、镜像名与规划一致。

### 9. Provider 与扩展插件安装时机

本次部署**没有手动安装 Provider 的步骤**，各组件的安装时机如下（依据为官方 4.5 文档，链接见下）：

| 组件 | 何时安装 | 要手动做吗 |
|---|---|---|
| Cluster Bootstrap Provider + HCS Infrastructure Provider | `create` 阶段 2（ProvidersReady）自动装入 bootstrap 集群；阶段 8（Finalized）自动装入 `global` | **不用**。官方明确：在 HCS 上用 `ac` 安装的 `global` 已自带这两个 provider |
| Kube-OVN、认证等平台基础组件 | `create` 阶段 6（PlatformInstalled）由平台安装器自动安装 | 不用 |
| 其他扩展 Operator（Aligned 中的 Operator 包 + 全部 Agnostic 包） | 平台安装完成后，按需用 Violet 发布（`violet push`），再在控制台 **管理员 → Marketplace → Cluster Plugins** 安装 | **要，但属于安装后收尾**，不是安装前置。按 [第 10 节](#poc-publish) 执行；本次只建 Global，按交付范围选装 |
| 业务集群所需 provider | 以后在本 `global` 上创建 HCS 业务集群时，两个 provider 已在，直接创建即可 | 不用。只有 global 不在 HCS 上、又要建 HCS 业务集群时，才需手动 `violet push` + Cluster Plugin 补装这两个 provider |

来源：
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/（bootstrap 集群自动安装 provider；安装后 global 自运行两个 provider）
- https://docs.alauda.io/container_platform/4.5/install/next_steps.html（创建业务集群前 provider 要求）
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/prerequisites.html#providers（HCS 上的 global 已自带两个 provider）

<a id="poc-publish"></a>
### 10. 使用 Violet 发布本次扩展

将 Agnostic 包和 Aligned 中的 Operator 包放到 /root/packages/publish/，用 `violet show 包路径` 确认类型和版本。使用 Violet 4.2.13+，在控制台个人资料 → API Tokens 创建短期令牌。以下示例只向 `global` 发布（本次无业务集群）。

```bash
(
  set -e
  set +x
  read -rsp '平台令牌 > ' TOKEN
  echo
  read -rsp '仓库密码 > ' PASS
  echo
  violet push /root/packages/publish --platform-address "https://$PLATFORM" \
    --platform-token "$TOKEN" --clusters "global" \
    --dest-repo "$REG" --username "$USER_REG" --password "$PASS"
)
```

在 OperatorHub 和插件列表核对约定的名称和版本。按交付范围另行安装所需组件。

### 11. 备份与归档

将整个 /root/global-install 备份到已挂载的受控加密存储（示例挂载点 /mnt/backup），保留 manifests、output/kubeconfig 和日志——它们是 `install-config.yaml`、kubeconfig 和日志的唯一副本，kubeconfig 不会自动续期。

```bash
mountpoint -q /mnt/backup &&
tar -C /root -czf "/mnt/backup/acp-global-$(date +%Y%m%d-%H%M%S).tgz" global-install
```

用 `tar -tzf 归档文件路径` 确认 install-config.yaml、manifests/、output/kubeconfig 和 logs/ 都在。归档含密钥和明文凭据，仅限授权管理员访问。将 SSH 私钥单独托管。备份验证前保留 kind；kind 兼作镜像仓库，须长期保留。

## 第二部分：通用参考（双集群与其他环境）

### 部署总览

```text
              HCS（同一 region）global 集群 VPC
 ┌─────────────────────────────────────────────┐
 │ bootstrap 节点（临时，安装完可回收）           │
 │ ELB：VIP + 2×L4 + 2×L7（provider 创建）       │
 │   └─ 3 × 控制面节点（global-control-plane）   │
 │ 3 × worker 节点（global-worker）              │
 └─────────────────────────────────────────────┘
```

| 阶段 | 做什么 | 在哪里执行 |
|---|---|---|
| ① 前置条件 | 逐项检查第 1 节；填写第 2 节环境参数表 | HCS 控制台、bootstrap 节点 |
| ② 部署 | 第 3 节步骤 1-9：bootstrap 节点 → 解压安装包 → 建安装目录 → 填 `install-config.yaml` →（可选）渲染检查 → `create` → 监控 8 个阶段 → 验证 → 备份安装目录 | bootstrap 节点 |
| ③ 运维 | 扩缩容、新增节点组、替换节点、MachineHealthCheck、删除（第 6、7 节） | 已 `ac login` 的机器 |

节点数为模板默认值，按第 2 节参数表调整。出问题查第 8 节排障。

### 1. 前置条件

`ac` 不会创建本页列出的任何 HCS 对象（VPC、子网、安全组及规则、镜像、flavor）。删除集群时这些对象也保留。每项的取值填入第 2 节「环境参数表」（括号中为行名）。

#### 1.1 规划决策

- [ ] 部署架构为 Multi-Cluster：一个 `global` 管理业务集群，`global` 不跑业务负载。
- [ ] 平台访问地址：解析到 `global` 控制面 VIP 的域名，或 VIP 本身（CL-01）。
- [ ] 证书：为平台访问地址准备受信证书和私钥（PEM 证书 + 私钥，或不含 CA 链的 PKCS#12 包；密钥为 RSA 或 ECDSA），或使用平台生成的自签名证书（CL-05 ~ CL-08）。
- [ ] 额外访问地址：仅当有业务集群访问不到平台访问地址，或要用 VIP 打开控制台时准备；`ac` 不会自动加入控制面 VIP（CL-04）。
- [ ] 集群网络：项目预设 `podCIDR: 100.100.10.0/24`、`serviceCIDR: 100.100.20.0/24`、`joinCIDR: 100.64.0.0/16`，按地址冲突和容量调整；三者互不重叠（NET-10 ~ NET-12）。
- [ ] 节点角色：是否需要平台节点隔离（`deployMode: base`，GCP-02 / GW-03）。
- [ ] 控制面 3 个节点。只有一个控制面节点的集群仅用于测试，不能升级（GCP-01）。

**双集群网段（通用示例）**。两套集群的预设网段如下，已错开：

| 集群 | Pod CIDR | Service CIDR | Kube-OVN Join CIDR |
|---|---|---|---|
| Global | 100.100.10.0/24 | 100.100.20.0/24 | 100.64.0.0/16 |
| 业务 | 100.100.30.0/24 | 100.100.40.0/24 | 100.65.0.0/16 |

与客户核对 VPC、专线、VPN、其他集群和已有路由，特别是 100.64.0.0/10 的使用情况。每个 /24 总共只有 256 个地址，可分配数更少。分别统计平台组件、业务、滚动升级峰值所需的 Pod IP 和 ClusterIP，再留扩容余量。容量不足或有重叠时在安装前修改对应安装 YAML 的 `cluster.network`，扩大掩码范围时重新核对网络边界。

#### 1.2 安装包与镜像仓库

- [ ] 从 Customer Portal 下载安装包（**Marketplace** > **Batch Download** > **Install**：选 ACP 版本、匹配的架构、两个扩展场景），或用 Violet CLI v4.2.13+（`violet ac login` 后下载，需能访问 Customer Portal）。下载同一版本、同一 CPU 架构的 Core Package、ACP Common Aligned Extensions、ACP Common Agnostic Extensions。
- [ ] **Agnostic Extensions 不要复制进 `plugins/`**（原文明确）：安装后与 Aligned Extensions 的 Operator 一起通过 Violet 发布（见步骤 9「安装后注意」）。
- [ ] 准备外部平台镜像仓库，并上传目标版本的完整 payload（REG-01 ~ REG-03）。4.5 新安装不支持平台内置 Registry。

  安装包解压并放好 Aligned 包后执行下方[仓库准备与上传](#upload)。先运行 `all`，再运行 `necessary`，两个命令都要传仓库地址、用户名和密码。匿名推送时用户名和密码均传空字符串。两次都成功后检查仓库清单。

- [ ] 无外部仓库时，可在非生产环境按同节安装单实例 mirror-registry，使用 [两行凭据模板](01-mirror-registry-auth.txt.example)。示例监听 443，仓库地址填 `<bootstrap-ip>:443`，该机器须持续运行。

- [ ] 从 Customer Portal 的 OS 下载页下载本版本发布的 Alauda OS 镜像，按节点架构选择，格式选 `qcow2`。

<a id="upload"></a>
**仓库准备与 payload 上传**（通用命令）。**已有仓库直接跳到上传。** 无仓库的测试环境可用单实例 mirror-registry。准备 500 GB 以上空间，将同架构 mirror-registry 包解压至 /root/mirror，确认 443 空闲。凭据文件只写两行，依次是用户名和密码。Global 安装 YAML 中的仓库地址与实际监听地址一致。

```bash
cd /root/mirror
cp -n /root/ACP_HCS/global/01-mirror-registry-auth.txt.example mirror-registry-auth.txt
chmod 600 mirror-registry-auth.txt
vi mirror-registry-auth.txt
./mirror-registry install --auth-file mirror-registry-auth.txt --data-dir /cpaas/registry --listen 443
```

保留该主机和数据盘。使用私有 CA 时将签发链纳入上传机和节点信任，证书 SAN 应覆盖访问地址。若节点无法信任该链，改用已受信的仓库后再安装。

**上传** 在受控终端运行，关闭命令跟踪。密码由工具作为参数接收，运行期间可能对有权限查看进程的用户可见。以下变量按第 3 节步骤 2 的环境设置（`I` 为解压目录、`REG` 为仓库地址、`USER_REG` 为仓库用户名）。

```bash
cd "$I"
curl -sS -o /dev/null -w '%{http_code}\n' "https://$REG/v2/"
```

200 或 401 表示 HTTPS 端点有响应，仍需验证实际推送权限。证书报错先检查域名和 CA。以下两次上传都必须成功。

```bash
(
  set -e
  set +x
  read -rsp '仓库密码 > ' PASS
  echo
  bash res/upload.sh all "$REG" "$USER_REG" "$PASS"
  bash res/upload.sh necessary "$REG" "$USER_REG" "$PASS"
  echo '两次上传成功'
)
```

核对仓库中已有本版产品镜像、版本控制器、安装制品及插件，保留策略不会清理它们。缺包检查 plugins，拒绝推送检查项目路径和写权限。

#### 1.3 bootstrap 节点

临时机器，运行 `ac` 和安装期间的 bootstrap 集群，不加入 `global` 集群。安装完成后可回收（兼作 mirror-registry 时除外），回收前先备份安装目录（步骤 9）。

- [ ] **位于 `global` 集群所在 VPC 内**（NET-01）。安装期间它访问控制面 VIP 的 `TCP/6443`；VIP 是该 VPC 内 ELB 的私网地址，其他 VPC 中的 bootstrap 节点访问不到，安装停在第 5 阶段。
- [ ] 硬件（x86_64 最低）：4 核、8 GB 内存、300 GB 以上磁盘（供解压 Core Package 的目录和 `/var/cpaas` 使用）。arm64 最低 6 核 12 GB，推荐 8 核 16 GB。
- [ ] 若兼作 mirror-registry（安装方法见 1.2「无镜像仓库时」）：最低 4 核 8 GB、500 GB（300 GB 安装 + 200 GB 仓库数据），推荐 8 核 16 GB；数据目录放在 LVM 上；安装后不能回收。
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

另确认能解析并访问 IAM 端点（本仓库补充的检查方法，原文只写明要求可达）：

```bash
nc -vz iam-apigateway-proxy.<externalGlobalDomain> 443   # schema 为 http 时检查 80
```

输出 `succeeded` 或 `open`。

#### 1.4 节点规格与 Alauda OS 镜像

| 项目 | 要求 |
|---|---|
| `global` 节点规格 | Multi-Cluster：3 个控制面节点，x86 按纳管数量选择每台规格，≤10 个用 8 核 16 GB，11–50 个用 16 核 32 GB，51–100 个用 24 核 48 GB。ARM 节点（如 Kunpeng 920）按 x86 配置的 2 倍，至少 1.5 倍。扩展组件需要额外资源 |
| HCS 上的规格 | 由 flavor 决定，节点组上的 `cpuCore`、`memoryGiB` 会被拒绝 |
| CPU 基线 | x86_64 节点的 CPU 必须支持 `x86-64-v2` |
| OS 变体 | Alauda OS M55（`m55`）、KO（`ko`）、KU（`ku`）均支持；变体代码是镜像名的一部分，如 `alaudaos-45.m55.<timestamp>-0` |
| 镜像格式 | `qcow2` |
| 版本匹配 | 基础设施 provider、Alauda OS 镜像、ACP 版本一致。ACP 4.5 对应 Kubernetes 1.36 |
| 混合架构 | 同一集群可混合 x86_64 与 aarch64 节点池；此时每个 image ConfigMap 都必须设置 `architecture`（见 [workload/README.md](../workload/README.md) 步骤 2） |

Kubernetes / containerd / etcd 的 4.5.0 → 4.5.1 版本对照见顶层 README「版本对照」。

#### 1.5 HCS 侧条件

- [ ] **HCS API 凭据**（HCS-01 ~ HCS-06）：`accessKey`、`secretKey`（**My Settings** > **Access Keys**）；`projectID`（**My Settings** > **Resource Spaces** 中的资源空间 ID，不是显示名）；`region`（API 值，租户管理员在界面中查不到，向 HCS 管理员获取）；`externalGlobalDomain`（不带 scheme）；`schema`（`https` 默认，或 `http`）。账号授权逐项核对[项目权限清单](../delivery-checklist.md)第 1 节。
- [ ] **镜像已上传**：把 Alauda OS `qcow2` 上传到 HCS，记下上传时起的确切名称（HCS-07）。镜像架构与 flavor 一致；`global` 的镜像携带 Core Package 的 Kubernetes 版本。
- [ ] **flavor**：控制面和每个 worker 节点组的 ECS flavor，按 API 名称（HCS-09）。租户控制台可能看不到 API 值，向 HCS 管理员获取。
- [ ] **可用区**（如需指定）：API 名称，确认可用；provider 拒绝 HCS 未返回的名称，不可用的可用区中 ECS 创建失败（HCS-11）。
- [ ] **VPC、安全组、子网**：一个 VPC 和一个安全组（作用于所有节点）；集群用到的每个子网（节点子网，以及 ELB、附加网卡、节点组单独使用的子网）都属于该 VPC，并使集群节点互通（NET-01 ~ NET-09）。
- [ ] **安全组规则**：放行节点之间的端口和 Pod/Service 流量，以及 ELB 转发到控制面节点的端口（见 1.6）。Alauda OS 节点的主机防火墙规则由平台维护，无需手工配置。
- [ ] **EVS 磁盘类型** `SSD`、`SAS` 或 `SATA` 在目标可用区可用（HCS-13、HCS-15）。
- [ ] **ELB 地址**：1 个控制面 VIP、恰好 2 个 L4 地址、恰好 2 个 L7 地址，都是空闲 IPv4（NET-04 ~ NET-09）。不需要自备负载均衡器。
- [ ] **节点地址与主机名**：每个节点 1 个空闲静态 IPv4、每块附加网卡 1 个、1 个主机名。HCS 节点只用静态地址。主机名为 DNS-1123 subdomain（小写字母、数字、`-`、`.`；以字母或数字开头和结尾；最多 253 字符），集群内唯一；需要 `hostname -f` 返回 FQDN 时用带点形式（GCP-13 ~ GCP-15、GW-13 ~ GW-15）。
- [ ] **配额**：实例、EVS 磁盘、ELB、server group 的配额已确认（估算见 1.7）。

#### 1.6 网络连通性

所有端口为 TCP，除非另有说明。

| 源 | 目的 | 端口 | 用途 | 何时需要 |
|---|---|---|---|---|
| 运维人员 | bootstrap 节点 | `22` | 执行安装 | 安装期间 |
| bootstrap 节点、`global` 节点 | `ecs.<region>.<externalGlobalDomain>`、`evs.<region>.<externalGlobalDomain>`、`vpc.<region>.<externalGlobalDomain>` | `443`（与 `schema` 无关） | 通过 HCS API 管理资源 | 始终 |
| bootstrap 节点、运行 `ac` 的机器 | `iam-apigateway-proxy.<externalGlobalDomain>` | `443`；`schema` 为 `http` 时 `80` | HCS IAM 端点 | 始终 |
| bootstrap 节点 | `global` VIP | `6443` | `ac` 和 Cluster API 访问 Cluster Endpoint | 安装期间 |
| bootstrap 节点、正在创建的 `global` 节点 | 外部镜像仓库（REG-01） | 仓库地址中的端口 | 拉取平台镜像 | 安装期间 |
| `global` ELB | `global` 控制面节点 | `6443`、`11780`、`11443`、`2379`、`443` | provider 为每个端口创建 ELB 监听，安全组需放行 | 始终 |
| 业务集群 ELB | 业务集群控制面节点 | `6443`、`11780` | 同上（业务集群创建后） | 始终 |
| 用户、运维、外部系统；业务集群节点 | 平台访问地址 / `global` VIP | `443` | Web 控制台、平台 API、Kubernetes API、镜像仓库访问 | 始终 |
| 用户 | 平台访问地址 | `80` | HTTP 访问 | 仅启用 HTTP 时（不推荐） |
| `global` 节点 | `global` VIP | `6443` | API server | 始终 |
| `global` 节点 | 业务集群 VIP | `6443`、`11780` | 管理业务集群、平台流量（如监控） | 业务集群创建后 |
| 业务集群所有节点 | 本集群 VIP | `6443` | kubelet 和组件访问 API server | 业务集群创建后 |
| 每个集群的所有节点 | 同集群其他节点 | Node Ports 及 Pod/Service 流量 | 集群内部流量；Pod/Service 流量不得按端口过滤 | 始终 |
| 所有节点、bootstrap 节点 | DNS 服务器 | `53` UDP/TCP | 名称解析 | 始终 |
| 所有节点 | NTP 服务器 | `123` UDP | 时间同步 | 始终 |
| 每个集群的所有节点 | 该集群使用的镜像仓库 | 仓库地址中的端口 | 拉取镜像 | 始终 |

> **`11443`（原文不一致，保留提示）**：通信矩阵的 HCS 一节写明 provider 为 `global` 集群的 ELB 创建 `11443` 监听；同一页又写明 `11443` 只在集群使用平台内置 Registry 时使用，而 ACP 4.5 新装不部署内置 Registry。新装 `global` 上 `11443` 监听是否实际承载流量，原文未说明。本仓库按原文放行该端口。

**节点端口核对表（默认 Kube-OVN）**。安全组限定同集群节点及安装机来源。Pod、Service 和 CNI 接口内部流量不按端口过滤。Alauda OS 自行维护主机防火墙，不要在节点上手改规则。

| 用途 | 协议与端口 |
|---|---|
| 管理、入口与平台 | TCP 22、443、1936、11780、11782、17472、17946，HTTP 启用时另加 80 |
| Kubernetes、etcd、监控 | TCP 2379、2380、6443、9100、10250、10257、10259 |
| Kube-OVN、路由 | UDP 6081，TCP 6641–6644、7473、10660、10661、10665 |
| 存储按需 | TCP 9000，使用 NFS 时核对 2049 |
| 应用按需 | TCP/UDP 30000–32767 中实际使用的 NodePort，仅对应用客户端开放 |
| 安装机 | 检查 TCP 8080、12080、12443、16443 可用，安装网络可达 |

上表与前面的 ELB、DNS、NTP、仓库规则一起使用。附加网络和第三方扩展按实际监听端口另行核对。

#### 1.7 配额估算（推算）

原文只要求确认实例、EVS 磁盘、ELB、server group 的配额，未给出数值。下表按模板默认值推算（3 控制面 + 3 worker，无 raw 盘、无附加网卡），实际以填好的 `install-config.yaml` 为准：

| 资源 | 计算方式 | 本集群 | 两个集群合计（含业务集群） |
|---|---|---|---|
| ECS 实例 | 控制面 `replicas` + 各 worker 组 `replicas` | 6 | 12 |
| EVS 磁盘（个数） | 控制面每节点：系统盘 1 + ephemeral 3 + `var-cpaas` 1；worker 每节点：系统盘 1 + ephemeral 2 + `var-cpaas` 1 | 3×5 + 3×4 = 27 | 54 |
| EVS 数据盘容量 | 控制面每节点 320 GiB，worker 每节点 300 GiB，另加系统盘 `rootDisk.sizeGiB` × 节点数 | 1860 GiB + 系统盘 | 3720 GiB + 系统盘 |
| ELB | 每个集群 1 个 | 1 | 2 |
| Server group | `controlPlaneHA.enabled: true`（默认）时每个集群 1 个 | 1 | 2 |
| 静态 IPv4 | 节点数 ×（1 + 附加网卡数）+ VIP 1 + L4 2 + L7 2 | 11 | 22（另加 bootstrap 节点 1 个） |

节点逐台替换（`maxSurge: 0`），替换不需要额外 IP。

### 2. 环境参数表（部署前填写）

交付时先填这张表，再用表里的值替换 YAML 占位符。表中「对应位置」`G:` 指 [02-install-config.yaml](02-install-config.yaml)，其他文件写出文件名。

- 「必改」行必须填写；「按需」行有默认值或可选，不填即用默认值或不启用。
- 本表含密码和 AK/SK。填好的表不要提交到仓库，按项目要求另行保存；仓库中只保留空表。
- 获取方式、约束见第 1 节；字段含义见 YAML 行注释和第 4 节改值说明。

#### 执行环境

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| EXE-01 | `<extract-dir>` | bootstrap 节点上 Core Package 解压出的 `installer/` 目录（必改） | `/root/installer` 等 | 所有 `<extract-dir>/res/<arch>/ac` 命令 | |
| EXE-02 | `<arch>` | bootstrap 节点架构（必改） | `amd64` 或 `arm64` | 同上 | |
| EXE-03 | `<install-dir>` | bootstrap 节点上的 global 安装目录（必改） | 原文示例 `/root/global-install` | 命令 `--dir <install-dir>`、`--kubeconfig <install-dir>/output/kubeconfig` | |

#### HCS 平台

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| HCS-01 | HCS Access Key | **My Settings** > **Access Keys**（必改） | `<access-key>` | G: `provider.hcs.credential.accessKey` | |
| HCS-02 | HCS Secret Key | 同上，安全传递（必改） | `<secret-key>` | G: `provider.hcs.credential.secretKey` | |
| HCS-03 | Project ID | **My Settings** > **Resource Spaces** 中的资源空间 ID，不是显示名（必改） | `<project-id>` | G: `provider.hcs.credential.projectID` | |
| HCS-04 | Region | region 的 API 值，租户界面查不到，向 HCS 管理员获取（必改） | `<region>` | G: `provider.hcs.credential.region` | |
| HCS-05 | externalGlobalDomain | HCS 外部域名，不带 scheme（必改） | `<domain>` | G: `provider.hcs.credential.externalGlobalDomain` | |
| HCS-06 | IAM schema | IAM 端点协议（按需） | `https`（默认）/ `http` | G: `provider.hcs.credential.schema` | |
| HCS-07 | global 镜像名 | 上传 Alauda OS `qcow2` 后在 HCS 中的确切名称；携带 Core Package 的 Kubernetes 版本（必改） | 变体代码是镜像名的一部分，如 `alaudaos-45.m55.<timestamp>-0` | G: `provider.hcs.imageName`（`<image-name>`） | |
| HCS-09 | global 默认 flavor | ECS flavor 的 API 名称（必改） | `<flavor-name>` | G: `provider.hcs.flavorName` | |
| HCS-11 | global 默认可用区 | 可用区 API 名称；不填取 HCS 报告的第一个（按需） | `<az>` | G: `provider.hcs.availabilityZone`（模板中为注释） | |
| HCS-13 | global 系统盘 | `sizeGiB` 必改，大于 0；`type` 按需 | `type: SSD`，`sizeGiB: <root-disk-gib>` | G: `provider.hcs.rootDisk.type`、`.sizeGiB` | |
| HCS-15 | global 数据盘类型 | 数据盘和持久盘的 EVS 类型（按需） | `SSD`（默认）/ `SAS` / `SATA` | G: `provider.hcs.diskType` | |

业务集群专用行（HCS-08 / HCS-10 / HCS-12 / HCS-14 / HCS-16）见 [workload/README.md](../workload/README.md#hcs-平台)。

#### 网络

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| NET-01 | VPC | 已存在的 VPC；bootstrap 节点也在该 VPC 内（必改） | `<vpc-name>` | G: `provider.hcs.network.vpcName` | |
| NET-02 | 安全组 | 作用于所有节点，规则见 1.6（必改） | `<security-group>` | G: `provider.hcs.network.securityGroupName` | |
| NET-03 | 节点子网 | 主网卡默认子网（必改） | `<primary-subnet>` | G: `provider.hcs.network.subnetName` | |
| NET-04 | 控制面 VIP | VIP 子网内空闲 IPv4（必改） | `<control-plane-vip>` | G: `provider.hcs.elb.vipAddress` | |
| NET-05 | VIP 子网 | 默认 NET-03（按需） | `<vip-subnet-name>` | G: `provider.hcs.elb.vipSubnetName`（注释） | |
| NET-06 | ELB L4 地址 ×2 | 恰好 2 个互不相同的空闲 IPv4（必改） | `<l4-ip-1>`, `<l4-ip-2>` | G: `provider.hcs.elb.l4.ips` | |
| NET-07 | L4 子网 | 默认 NET-03（按需） | `<subnet-name>` | G: `provider.hcs.elb.l4.subnetName`（注释） | |
| NET-08 | ELB L7 地址 ×2 | 恰好 2 个互不相同的空闲 IPv4（必改） | `<l7-ip-1>`, `<l7-ip-2>` | G: `provider.hcs.elb.l7.ips` | |
| NET-09 | L7 子网 | 默认 NET-03（按需） | `<subnet-name>` | G: `provider.hcs.elb.l7.subnetName`（注释） | |
| NET-10 | Pod CIDR | 不与 Service、join CIDR 及节点网络重叠（按需） | `100.100.10.0/24`（项目预设） | G: `cluster.network.podCIDR` | |
| NET-11 | Service CIDR | 同上（按需） | `100.100.20.0/24`（项目预设） | G: `cluster.network.serviceCIDR` | |
| NET-12 | join CIDR | 同上（按需） | `100.64.0.0/16`（项目预设） | G: `cluster.network.kubeOVN.joinCIDR` | |

下表为通用地址分配示例（非本次现场值）。现场按实际子网逐个填写，列表中不要直接写范围。节点和 ELB 地址均来自 HCS 子网，不能从 Pod、Service 或 Join 网段取值。

| 用途 | Global 示例 | 业务示例 |
|---|---|---|
| VIP | 192.168.10.10 | 192.168.20.10 |
| L4 | `[192.168.10.11, 192.168.10.12]` | `[192.168.20.11, 192.168.20.12]` |
| L7 | `[192.168.10.13, 192.168.10.14]` | `[192.168.20.13, 192.168.20.14]` |
| 控制面 | global-cp-0 至 2，192.168.10.21 至 23 | prod01-cp-0 至 2，192.168.20.21 至 23 |
| worker | global-worker-0 至 2，192.168.10.31 至 33 | prod01-worker-0 至 2，192.168.20.31 至 33 |

#### 平台与集群

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| CL-01 | 平台访问地址 | 域名或 IP，不带 scheme 和端口（必改） | `<platform-domain-or-ip>` | G: `global.platform.address`；`ac login https://<platform-address>` | |
| CL-02 | 平台管理员 | 小写（按需） | `admin@cpaas.io`（默认） | G: `global.platform.username` | |
| CL-03 | 平台管理员密码 | 8–32 字符，含字母、数字和 `!#$%&()*+=?@^_~-` 中的符号（必改） | `<password>` | G: `global.platform.password` | |
| CL-04 | 额外访问地址 | 要用控制面 VIP 打开控制台时列出 VIP（按需） | `[]`（默认） | G: `global.platform.extraAddresses` | |
| CL-05 | 平台证书（PEM） | bootstrap 节点上的绝对路径；自签名时删除 `cert` 字段（必改或删除） | `<console-cert-file>` | G: `global.platform.cert.certificateFile` | |
| CL-06 | 平台私钥（PEM） | 同上，RSA 或 ECDSA | `<console-key-file>` | G: `global.platform.cert.privateKeyFile` | |
| CL-07 | PKCS#12 包 | 代替 CL-05/06；含 CA 链会被拒绝（按需） | `<console-pkcs12-file>` | G: `global.platform.cert.pkcs12CertificateFile`（注释） | |
| CL-08 | PKCS#12 密码 | （按需） | `<password>` | G: `global.platform.cert.pkcs12Password`（注释） | |
| CL-09 | global SSH 公钥 | 节点 `boot` 用户（必改） | `<ssh-public-key>` | G: `cluster.sshKeys` | |
| CL-10 | global NTP | 为空时用镜像的时间配置（按需） | `[]`（默认） | G: `cluster.ntpServers` | |
| CL-16 | global 集群名 | 固定为 `global`，不需填写 | `global` | [05-new-worker-group.yaml](05-new-worker-group.yaml)、[03-machinehealthcheck-control-plane.yaml](03-machinehealthcheck-control-plane.yaml)、[04-machinehealthcheck-worker.yaml](04-machinehealthcheck-worker.yaml) 的 `<cluster-name>` | `global` |

#### 镜像仓库

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| REG-01 | 外部镜像仓库地址 | 不带 scheme 和 `/v2/`；已上传目标版本 payload（必改） | `<host>:<port>` | G: `global.registry.address` | |
| REG-02 | 仓库用户名 | 匿名访问时与 REG-03 一起删除（必改或删除） | `<user>` | G: `global.registry.username` | |
| REG-03 | 仓库密码 | 同上 | `<password>` | G: `global.registry.password` | |

#### global 控制面

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| GCP-01 | 控制面节点数 | `1` 或 `3` 及以上奇数；单节点仅测试、不能升级（按需） | `3`（模板） | G: `controlPlane.replicas` | |
| GCP-02 | deployMode | `normal` / `base`（按需） | `normal`（默认） | G: `controlPlane.deployMode` | |
| GCP-03 | controlPlaneHA | server group 策略（按需） | 启用、`soft-anti-affinity`（默认） | G: `provider.hcs.controlPlaneHA`（注释） | |
| GCP-04 | 控制面 flavor 覆盖 | 不同于 HCS-09 时填写（按需） | `<flavor-name>` | G: `controlPlane.hcs.flavorName`（注释） | |
| GCP-05 | 控制面可用区 | 所有控制面节点在同一可用区（按需） | `<az>` | G: `controlPlane.hcs.availabilityZone`（注释） | |
| GCP-06 | 控制面子网覆盖 | （按需） | `<subnet-name>` | G: `controlPlane.hcs.subnetName`（注释） | |
| GCP-07 | 控制面系统盘覆盖 | 需同时写 `type` 和 `sizeGiB`（按需） | `<root-disk-gib>` | G: `controlPlane.hcs.rootDisk`（注释） | |
| GCP-08 | ephemeral 盘大小 | `var-lib-containerd` / `var-lib-kubelet` / `var-lib-etcd`（按需） | `100` / `100` / `20` GiB | G: `controlPlane.disks.ephemeral[].sizeGiB` | |
| GCP-09 | `var-cpaas` 大小 | `10`–`32768`（按需） | `100` GiB | G: `controlPlane.disks.persistent[].sizeGiB` | |
| GCP-10 | raw 盘 | 名称与大小 `10`–`32768`（按需） | `data-001` / `50` | G: `controlPlane.disks.rawDisks`（注释） | |
| GCP-11 | 控制面磁盘类型覆盖 | （按需） | `SSD` | G: `controlPlane.disks.hcs.type`（注释） | |
| GCP-12 | 附加网卡子网 | （按需） | `<additional-subnet>` | G: `controlPlane.network.additions[].hcs.subnetName`（注释） | |
| GCP-13 | 控制面节点 0 | 主机名 / 主网卡 IPv4（必改） | `<cp-0-hostname>` / `<cp-0-ip>` | G: `controlPlane.hosts[0]` | |
| GCP-14 | 控制面节点 1 | 同上（必改） | `<cp-1-hostname>` / `<cp-1-ip>` | G: `controlPlane.hosts[1]` | |
| GCP-15 | 控制面节点 2 | 同上（必改） | `<cp-2-hostname>` / `<cp-2-ip>` | G: `controlPlane.hosts[2]` | |
| GCP-16 | 附加网卡 IP | 每节点每块附加网卡一个，按顺序（按需） | `[<cp-0-nic2-ip>]` | G: `controlPlane.hosts[].additionalIps` | |
| GCP-17 | 控制面 MHC 名称 | （按需，安装后） | `<control-plane-machinehealthcheck-name>` | [03-machinehealthcheck-control-plane.yaml](03-machinehealthcheck-control-plane.yaml): `metadata.name` | |

#### global worker

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| GW-01 | 节点组名 | DNS-1123 label；`control-plane` 保留（按需） | `worker`（模板） | G: `computes[].name` | |
| GW-02 | worker 节点数 | 不能为负（按需） | `3`（模板） | G: `computes[].replicas` | |
| GW-03 | deployMode | `normal` / `base`（按需） | `normal` | G: `computes[].deployMode` | |
| GW-04 | worker flavor 覆盖 | （按需） | `<flavor-name>` | G: `computes[].hcs.flavorName`（注释） | |
| GW-05 | worker 可用区 | 一个节点组只在一个可用区（按需） | `<az>` | G: `computes[].hcs.availabilityZone`（注释） | |
| GW-06 | worker 子网覆盖 | （按需） | `<subnet-name>` | G: `computes[].hcs.subnetName`（注释） | |
| GW-07 | worker 系统盘覆盖 | （按需） | `<root-disk-gib>` | G: `computes[].hcs.rootDisk`（注释） | |
| GW-08 | ephemeral 盘大小 | `var-lib-containerd` / `var-lib-kubelet`（按需） | `100` / `100` GiB | G: `computes[].disks.ephemeral[].sizeGiB` | |
| GW-09 | `var-cpaas` 大小 | （按需） | `100` GiB | G: `computes[].disks.persistent[].sizeGiB` | |
| GW-10 | raw 盘 | （按需） | `data-001` / `50` | G: `computes[].disks.rawDisks`（注释） | |
| GW-11 | worker 磁盘类型覆盖 | （按需） | `SSD` | G: `computes[].disks.hcs.type`（注释） | |
| GW-12 | 附加网卡子网 | （按需） | `<additional-subnet>` | G: `computes[].network.additions[].hcs.subnetName`（注释） | |
| GW-13 | worker 节点 0 | 主机名 / IPv4（必改） | `<worker-0-hostname>` / `<worker-0-ip>` | G: `computes[].hosts[0]` | |
| GW-14 | worker 节点 1 | 同上（必改） | `<worker-1-hostname>` / `<worker-1-ip>` | G: `computes[].hosts[1]` | |
| GW-15 | worker 节点 2 | 同上（必改） | `<worker-2-hostname>` / `<worker-2-ip>` | G: `computes[].hosts[2]` | |
| GW-16 | 附加网卡 IP | （按需） | `[<worker-0-nic2-ip>]` | G: `computes[].hosts[].additionalIps` | |
| GW-17 | worker MHC 名称 | （按需，安装后） | `<machinehealthcheck-name>` | [04-machinehealthcheck-worker.yaml](04-machinehealthcheck-worker.yaml): `metadata.name` | |
| GW-18 | 新节点组名 | 安装后新增节点组时（按需） | `<new-group>` | [05-new-worker-group.yaml](05-new-worker-group.yaml): 各对象 `metadata.name` | |
| GW-19 | 新节点组节点数 | （按需） | `<replicas>` | 同上 `MachineDeployment.spec.replicas` | |
| GW-20 | 新节点组节点 | 每节点主机名 / IP（按需） | `<worker-hostname-1>` / `<worker-ip-1>` | 同上 `HCSMachineConfigPool.spec.configs[]` | |
| GW-21 | 新节点组子网 | 须在 `HCSCluster global` 的 `spec.network.subnets` 中（按需） | `<subnet-name>` | 同上 `configs[].networks[].subnetName` | |
| GW-22 | 新节点组磁盘类型 | （按需） | `<disk-type>` | 同上 `persistentDisks[].type`、`rootVolume.type`、`dataVolumes[].type` | |
| GW-23 | 新节点组镜像 | 取自已有组机器模板（按需） | `<vm-image-name>` | 同上 `HCSMachineTemplate.spec.template.spec.imageName` | |
| GW-24 | 新节点组 flavor | API 名称（按需） | `<instance-flavor>` | 同上 `.flavorName` | |
| GW-25 | 新节点组可用区 | API 名称（按需） | `<availability-zone>` | 同上 `.availabilityZone` | |
| GW-26 | 新节点组 SSH 公钥 | 以已有 bootstrap 模板为准（按需） | `<ssh-public-key>` | 同上 `KubeadmConfigTemplate` `users[].sshAuthorizedKeys` | |
| GW-27 | Kubernetes 版本 | 从已有 `MachineDeployment` 读出（按需） | `<kubernetes-version>` | 同上 `MachineDeployment.spec.template.spec.version` | |

### 3. 部署步骤

命令中的 `<extract-dir>`、`<arch>`、`<install-dir>` 见第 2 节「执行环境」。安装目录不要放在本仓库的工作区内，以免把密码和 kubeconfig 提交到 Git。

#### 步骤 1. 准备 bootstrap 节点

按 1.3 节准备主机，放在 `global` 集群所在的 VPC（NET-01）内，以 `root` 登录，执行 1.3 节的自检命令。

**预期结果**：自检命令输出与注释一致；IAM 端点检查输出 `succeeded` 或 `open`。不满足条件时 `setup.sh` 会在改动主机前停止，修复后重跑即可。

#### 步骤 2. 解压安装包

1. 把 Core Package 上传到 bootstrap 节点并解压。解压出的 `installer/` 目录记为 `<extract-dir>`（EXE-01）。tar 包可执行 `tar -xf /root/packages/core.tar -C /root`（文件名按实物调整）。
2. 把 ACP Common Aligned Extensions 的所有包复制到 `<extract-dir>/plugins/`。**不要复制 Agnostic Extensions**（安装后通过 Violet 发布，见步骤 9）。
3. 如 payload 尚未上传到外部镜像仓库，按 1.2 节从 `<extract-dir>` 上传。

`ac` 位于 `<extract-dir>/res/<arch>/ac`（`<arch>` 为 `amd64` 或 `arm64`），保持原位使用，不需要安装。

**检查**：

```bash
ls -l <extract-dir>/res/<arch>/ac
ls <extract-dir>/plugins/
```

**预期结果**：`ac` 存在；`plugins/` 中有 Aligned Extensions 的包。

**固定目录写法与版本核对**（本仓库约定，可选）。项目放在 bootstrap 的 /root/ACP_HCS，Core 的 tar 归档为 /root/packages/core.tar，Aligned 的 tgz 在 /root/packages/aligned/，Agnostic 在 /root/packages/agnostic/（不复制进 plugins），/root/packages/publish/ 供 Violet 发布使用。确认校验值与下载记录一致。

```bash
tar -xf /root/packages/core.tar -C /root
cp /root/packages/aligned/*.tgz /root/installer/plugins/
ls /root/installer/plugins/
find /root/installer -name product.yaml -exec grep -H -F 1.36.4-acp.4 {} \;
```

若版本字段未直接列出，以 Core 发布清单核对。确认解压路径为 /root/installer，版本匹配且 plugins 内有全部 Aligned 包。

**可复用命令环境**（通用示例，含双集群变量；重新登录终端后需重新执行）。先将以下示例替换为安装 YAML 中的实际值：

```bash
D=/root/acp-install
I=/root/installer
PLATFORM='acp.example.com'       # global.platform.address
W='prod01'                       # cluster.clusterName（业务集群，供 Violet 双集群发布使用）
REG='registry.example.com:443'   # global.registry.address
USER_REG='registry-user'         # global.registry.username
REGION='region-1'                # provider.hcs.credential.region
DOMAIN='hcs.example.com'         # provider.hcs.credential.externalGlobalDomain
case "$(uname -m)" in
  x86_64) ARCH=amd64 ;;
  aarch64) ARCH=arm64 ;;
esac
AC="$I/res/$ARCH/ac"
ls -l "$AC"
getent hosts "$PLATFORM"
nc -vz "iam-apigateway-proxy.$DOMAIN" 443
for api in ecs evs vpc; do nc -vz "$api.$REGION.$DOMAIN" 443; done
```

确认 ac 可执行，平台域名指向 Global VIP，四个 API 均可达。VIP 由后续创建，此时不要求 6443 已监听。

#### 步骤 3. 创建安装目录

```bash
mkdir -p <install-dir>     # 原文示例 /root/global-install
```

- `ac` 不会创建该目录，也不会创建 `install-config.yaml`，缺少任一会报错退出。
- 同一次安装的所有 `ac` 命令（包括重跑 `create`）使用同一个目录。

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

**固定目录与 SSH 密钥初始化**（本仓库约定，可选）：使用固定目录时 `<install-dir>` 即 `$D/global`。首次安装用空目录，后续重试保留原目录；`cp -n` 不会覆盖已有文件。

```bash
umask 077
D=/root/acp-install
cd /root/ACP_HCS
mkdir -p "$D/global" /root/.ssh
cp -n global/02-install-config.yaml "$D/global/install-config.yaml"
chmod 600 "$D/global/install-config.yaml"
# 已有密钥时跳过生成，查看实际使用的 .pub 文件
test -f /root/.ssh/acp || ssh-keygen -t ed25519 -f /root/.ssh/acp
cat /root/.ssh/acp.pub
```

#### 步骤 4. 复制并修改 install-config.yaml

1. 把本仓库的 [02-install-config.yaml](02-install-config.yaml) 传到 bootstrap 节点，复制为 `<install-dir>/install-config.yaml` 并设为私有：

   ```bash
   cp global/02-install-config.yaml <install-dir>/install-config.yaml
   chmod 600 <install-dir>/install-config.yaml
   ```

2. 按文件头「使用前必改」清单和每行的 `[必改]` / `[按需]` 标记，用第 2 节环境参数表中的值替换。各字段含义见第 4 节 [install-config.yaml 改值说明](#4-install-configyaml-改值说明)。
3. 需要第二网卡、raw 盘、节点组单独放置时，按 [启用可选拓扑](#启用可选拓扑) 取消对应注释块。
4. 用自签名证书时删除整个 `global.platform.cert` 字段；仓库匿名访问时同时删除 `global.registry.username` 和 `password`。

**检查**：没有遗留占位符（本仓库辅助命令，只查非注释部分）：

```bash
grep -nE '^[^#]*<[^>]+>' <install-dir>/install-config.yaml
```

**预期结果**：无输出。未知或拼错的字段会让 `ac` 在做任何变更前报错，错误给出字段路径。

#### 步骤 5. （可选）渲染 manifests 检查

```bash
<extract-dir>/res/<arch>/ac adm alpha global manifests \
  --dir <install-dir> --provider hcs
```

HCS 取 `--provider hcs`。该步骤只运行不需要 bootstrap 集群的检查，把对象写到 `<install-dir>/manifests/`，不应用任何对象；`create` 以同样方式渲染。

**预期结果**：命令无错误；`<install-dir>/manifests/` 中出现[渲染出的对象](#5-渲染出的对象)。

**检查**：`ls <install-dir>/manifests/`，核对 `HCSMachineConfigPool` 中的主机名、IP、磁盘与规划一致。

`manifests/` 已存在时，`manifests` 和 `create` 会询问是否复用：回车复用；修改 `install-config.yaml` 后答 `n` 重新渲染；非终端输入时传 `--reuse-manifests=true` 或 `--reuse-manifests=false`。

- 复用：按磁盘上的文件应用，跳过渲染时的检查（如凭据是否可用）。`ac` 每次仍读取 `install-config.yaml`、校验文件、检查仓库；`global` 段的修改生效，更改后的基础设施凭据、加密密钥不生效。
- 重新渲染：替换整个 `manifests/`。已应用的 Secret 不变，更改后的基础设施凭据或加密密钥仍不生效。

#### 步骤 6. 执行安装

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
- bootstrap 集群启动后不要再改 `global.registry`（否则报 `conflict with prepared input`，见第 8 节）。
- `HCSCluster` 存在后，`create` 不再修改其子网列表，之后在 `install-config.yaml` 中新增或修改的子网不生效。

**预期结果**：`create` 在安装完成后无错误返回，bootstrap 集群已删除，`<install-dir>/output/kubeconfig` 已生成。

#### 步骤 7. 监控安装阶段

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

某阶段不推进时按第 8 节处理。

#### 步骤 8. 验证

`create` 返回即安装完成，但部分平台组件还需几分钟才能就绪。先等基础模块达到 `Completed Healthy`，再完成以下检查。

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

   **预期结果**：`True ControlPlaneHAReady`。其他结果见 [controlPlaneHA 与 server group](#controlplaneha-与-server-group)。

4. **ELB 监听**：原文的监听检查命令写在外部负载均衡器一节，HCS 上没有单列；这里用于确认 provider 创建的 ELB 在 VIP 上应答：

   ```bash
   nc -vz <control-plane-vip> 6443
   ```

   **预期结果**：`succeeded` 或 `open`。再用浏览器打开 `https://<platform-address>`，能以平台管理员登录。

5. **平台组件、`ClusterModule` 与 Pod**（Validation 页面）：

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

#### 步骤 9. 备份安装目录

`<install-dir>` 保存 `install-config.yaml`、渲染的 manifests、`output/kubeconfig` 和日志的唯一副本；`output/kubeconfig` 和 `logs/` 只存在于此，`output/kubeconfig` 不会自动续期。回收 bootstrap 节点前把整个目录复制到安全位置（不要提交到本仓库）。

**检查**：备份位置中有 `install-config.yaml`、`manifests/`、`output/kubeconfig`、`logs/`。

**归档命令**（通用示例，备份到已挂载的受控加密存储，示例挂载点 /mnt/backup）：

```bash
mountpoint -q /mnt/backup &&
tar -C /root -czf "/mnt/backup/acp-$(date +%Y%m%d-%H%M%S).tgz" acp-install
```

用 `tar -tzf 归档文件路径` 确认 install-config.yaml、manifests/ 和日志、Global 的 output/kubeconfig 都在。归档含密钥和明文凭据，仅限授权管理员访问。将 SSH 私钥单独托管。备份验证前保留 bootstrap，兼作仓库时长期保留。

安装后注意：

- **扩展包发布**：ACP Common Agnostic Extensions 和 Aligned Extensions 的 Operator 安装后按下方[发布扩展（Violet）](#publish) 执行并核对 OperatorHub。
- `ac` 把 HCS 凭据保存在 `global` 上的 `global-credential` Secret 中。修改 IaaS 密码时需要更新该 Secret；更新命令文档未说明（业务集群凭据 Secret 的做法是 `ac patch secret ... --type=merge --patch-file=<file>`，是否适用于 `global-credential` 文档未说明）。
- 不要删除 `global` 上的 `global-credential` 和 `global-encryption-provider-config` Secret，否则无法创建新的控制面机器。
- 不要在 `global` 上删除 Cluster API `Cluster` `global`、它的 `KubeadmControlPlane` 或 provider 的基础设施对象，删除会销毁集群机器。
- 修改运行中的集群：改对象，不要改 `install-config.yaml` 后重跑 `create`（见第 6 节）。

<a id="publish"></a>
**发布扩展（Violet）**（通用命令）。将 Agnostic 包和 Aligned 中的 Operator 包放到 /root/packages/publish/，用 `violet show 包路径` 确认类型和版本。使用 Violet 4.2.13+，在控制台个人资料 → API Tokens 创建短期令牌。以下示例向两套集群发布同一批 Operator，只需业务集群时将 clusters 改为 "$W"。集群插件按亲和性分发。

```bash
(
  set -e
  set +x
  read -rsp '平台令牌 > ' TOKEN
  echo
  read -rsp '仓库密码 > ' PASS
  echo
  violet push /root/packages/publish --platform-address "https://$PLATFORM" \
    --platform-token "$TOKEN" --clusters "global,$W" \
    --dest-repo "$REG" --username "$USER_REG" --password "$PASS"
)
```

在 OperatorHub 和插件列表核对约定的名称和版本。按交付范围另行安装所需组件。

下一步：[创建业务集群](../workload/README.md)。

### 4. install-config.yaml 改值说明

每个字段的含义、约束、原文模板编号 `(n)` 和对应行名都已写在 [02-install-config.yaml](02-install-config.yaml) 的行注释中，填写时以注释为准。跨字段规则汇总：

- `global.registry.username` / `password` 同时设置，或同时删除（匿名）；不能只设一个。
- `global.platform.cert` 覆盖 `address` 和 `extraAddresses` 中的域名；用自签名时删除整个 `cert` 字段；PKCS#12 含 CA 链会被拒绝。
- 三个 CIDR 互不重叠；HCS 上不允许 `loadBalancer`（Cluster Endpoint 是 `provider.hcs.elb` 下的 ELB，写了会被拒绝），`cluster.network` 整段可省略。
- `provider.hcs.credential` 渲染为 `global-credential` Secret；写 `credentialRef` 会被拒绝。
- 节点组的 `hcs` 块整体覆盖 `provider.hcs` 同名字段：只保留不同的字段；组内 `rootDisk` 需同时写 `type` 和 `sizeGiB`。
- `disks.ephemeral` / `persistent` 保留名称、只改 `sizeGiB`；`rawDisks` 的其他磁盘名会被拒绝；新建 EVS 的 `sizeGiB` 为 `10`–`32768`。
- `network.additions` 按顺序对应每个主机的 `additionalIps`；`hosts` 至少 `replicas` 项，主机名集群内唯一。
- worker 组没有 `var-lib-etcd`；省略 `computes` 时平台只运行在控制面节点上。
- `controlPlane` 的字段规则同样适用于每个 `computes[]` 条目；`computes[]` 另有 `name`（DNS-1123 label，渲染对象名为 `global-<name>`）、`replicas`（默认 `0`，不能为负）、`deployMode`（`base` 时平台以 `base` 模式安装）。

#### 启用可选拓扑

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

### 5. 渲染出的对象

`ac adm alpha global manifests`（或 `create`）在 `<install-dir>/manifests/` 中写出以下对象，均在 `cpaas-system`。原文没有给出这些对象的完整 YAML，本仓库不提供；以实际渲染结果为准。

| 对象 | 名称 | 说明 |
|---|---|---|
| `Secret` | `global-encryption-provider-config` | 加密配置，`HCSCluster` 引用 |
| `Secret` | `global-credential` | HCS API 凭据，`HCSCluster.spec.identityRef` 引用 |
| `Cluster` | `global` | |
| `HCSCluster` | `global` | 网络、子网、控制面 ELB、`controlPlaneHA`；`ac` 不写 `controlPlaneEndpoint`，由 provider 根据 ELB 设置 |
| `KubeadmControlPlane` | `global-control-plane` | 副本数、机器模板引用、滚动策略（3 副本以上 `maxSurge: 0`）、Kubernetes 版本 |
| `HCSMachineTemplate` | `global-control-plane` | 镜像、flavor、可用区、系统盘（`rootVolume`）、ephemeral 盘（`dataVolumes[]`），`configPoolRef` 指向池 |
| `HCSMachineConfigPool` | `global-control-plane` | 每个节点的主机名、网卡与 IP、持久盘和 raw 盘（`spec.configs[]`） |
| `MachineDeployment` | `global-<group>` | 每个 `computes` 条目一个；副本数、滚动策略（`maxSurge: 0`）、Kubernetes 版本、bootstrap 和机器模板引用 |
| `HCSMachineTemplate` | `global-<group>` | 同控制面 |
| `HCSMachineConfigPool` | `global-<group>` | 同控制面 |
| `KubeadmConfigTemplate` | `global-<group>-config` | 每个 `computes` 条目一个；节点加入时的引导配置 |
| `ConfigMap` | `dcs-import-extra-resources` | 安装器在交接前读取的清单，各 provider 同名 |

可用本目录的新增 worker 组 YAML 对照池和机器模板的字段。首次部署以安装目录 manifests/ 中实际渲染结果为准。

安装后查看：

```bash
ac config use-cluster global
ac get hcsmachineconfigpool -n cpaas-system
ac -n cpaas-system get kubeadmcontrolplane global-control-plane \
  -o custom-columns='NAME:.metadata.name,TEMPLATE:.spec.machineTemplate.infrastructureRef.name'
ac get hcsmachineconfigpool global-worker -n cpaas-system -o yaml
ac -n cpaas-system get machinedeployment global-worker \
  -o jsonpath='{.spec.template.spec.version}{"\n"}{.spec.template.spec.infrastructureRef.name}{"\n"}{.spec.template.spec.bootstrap.configRef.name}{"\n"}'
```

### 6. 部署后运维

以下命令在已登录平台的机器上执行（`ac config use-cluster global`），对象在 `cpaas-system`。`ac adm alpha global create` 只负责创建：修改运行中的集群改对象，不要改 `install-config.yaml` 后重跑 `create`。

#### 控制面 ELB 与 VIP

字段：`provider.hcs.elb`（原文编号 6），各字段与规划行的对应见 [02-install-config.yaml](02-install-config.yaml) 行注释和参数表 NET-04 ~ NET-09。

- ELB 由 provider 创建并拥有其 VIP；Cluster Endpoint 由 provider 根据 ELB 设置，`ac` 不在 `HCSCluster` 中写 `controlPlaneEndpoint`。不需要自备负载均衡器；`cluster.network.loadBalancer` 会被拒绝。
- `global` 集群的 ELB 监听 `6443`、`11780`、`11443`、`2379`、`443`，安全组需放行 ELB 到控制面节点的这些端口（`11443` 的原文不一致见 1.6 节）。
- 以下两条原文写在业务集群参考页，`global` 的字段表链接到同一页但没有单独重复：不要设置 `provider.hcs.elb.vipDomainName`；集群创建后不要在 provider 创建的 ELB 上关闭 Hybrid Load Balancing。
- 集群创建后 Cluster Endpoint 不能更改（它是 API server 证书、kubeconfig 以及 `global` 连接的一部分）。
- bootstrap 节点安装期间要访问 VIP 的 `TCP/6443`，必须在集群 VPC 内，否则停在第 5 阶段。
- 删除 `global` 时 ELB 及其监听、后端池、健康检查一起删除，释放 VIP、L4、L7 地址。

#### controlPlaneHA 与 server group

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

#### 可用区

- 所有控制面节点在同一个可用区：`ac` 为控制面渲染一个 `HCSMachineTemplate`，它为由它创建的所有机器选一个可用区。
- 可用区取 `controlPlane.hcs.availabilityZone`（GCP-05），未设置时取 `provider.hcs.availabilityZone`（HCS-11），都未设置时 provider 选 HCS 报告的第一个可用区。provider 拒绝 HCS 未返回的名称；不可用的可用区中 ECS 创建会失败。
- worker 节点组：一个节点组的所有副本在同一个可用区，单个节点组不会自动跨可用区；不同节点组可以选不同可用区（`computes[].hcs.availabilityZone`，GW-05）。
- 已有的池管理持久盘会把替换实例锁定在该盘所在可用区；如果模板显式选择了其他可用区，替换会因可用区冲突失败。

#### 磁盘

| 列表 | 盘 | 挂载点 | 渲染到 | 实例被替换时 |
|---|---|---|---|---|
| `ephemeral` | `var-lib-containerd`、`var-lib-kubelet`（控制面另有 `var-lib-etcd`） | `/var/lib/containerd`、`/var/lib/kubelet`、`/var/lib/etcd`（xfs） | `HCSMachineTemplate.spec.template.spec.dataVolumes[]` | 随新 ECS 重建为空盘 |
| `persistent` | `var-cpaas` | `/var/cpaas`（xfs） | `HCSMachineConfigPool.spec.configs[].persistentDisks[]`，slot `0` | 从旧 ECS 卸载，挂到替换实例 |
| `rawDisks` | 自定名称 | 无（不格式化、不挂载） | 同上，slot 接在 `var-cpaas` 之后，按声明顺序 | 同 `persistent` |

- `/var/cpaas` 保存平台状态和日志，按平台监控、日志和插件数据估算大小（GCP-09）。
- `persistent` 或 `rawDisks` 新建 EVS 时 `sizeGiB` 必须在 `10`–`32768`；`ac` 不检查，超出时 provider 在创建节点时报错。
- worker 组没有 `var-lib-etcd`。
- 启用 raw 盘、第二网卡见 [启用可选拓扑](#启用可选拓扑)。

#### 主机名

`hosts[].hostname` 必须是集群内唯一的 DNS-1123 subdomain（小写字母、数字、`-`、`.`；以字母或数字开头和结尾；最多 253 字符），其他值 `ac` 拒绝。

| `hostname` 值 | 节点 `hostname` | 节点 `hostname -f` | provider 写入的 `/etc/hosts` |
|---|---|---|---|
| `master-1`（无点） | `master-1` | `master-1` | 不写 |
| `master-1.example.org`（带点） | `master-1` | `master-1.example.org` | `127.0.1.1 master-1.example.org master-1` |

依赖 FQDN 解析的应用（`hostname -f`、带 SAN 的证书、日志标签）使用带点形式。FQDN 主机名迁移只用于 `cluster-api-provider-hcs` v1.0.1 之前创建的集群；用 4.5 的 `ac` 新装的集群不需要。旧版本迁移不属于本次新装。

#### 替换控制面节点（修改机器规格）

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

#### 修改控制面池的规则

- 持久盘条目被 provider 接受后，不要修改 `slot`、`size`、`type`、`format`、`mountPath`；不要删除该条目；不要重命名有持久盘的主机。`rawDisks` 加在列表末尾。
- 可以给已有主机追加 `persistentDisks[]` 条目：provider 创建 EVS 盘，节点替换时才格式化和挂载。
- 可以修改 `mountOptions`（默认 `defaults,noatime`），节点替换后生效。
- 不要在 `persistentDisks[]` 和模板 `dataVolumes[]` 中声明同一挂载路径。
- 手写 `networks[]` 条目时，`subnetName` 与 `subnetId` 二选一。
- 替换节点只有在池中没有空闲条目时才保证接管被替换节点的持久盘（3 节点控制面池恰好 3 个条目）。

#### worker 扩缩容

**扩容**：

1. 查看当前机器：

   ```bash
   ac config use-cluster global
   ac get machines.cluster.x-k8s.io -n cpaas-system -l cluster.x-k8s.io/deployment-name=global-worker
   ```

2. 扩展配置池：每增加一个节点，在池中加一条配置（新主机名、新 IP），并写与现有条目相同的 `persistentDisks[]`（包括 `/var/cpaas`）。现有 `configs[]` 条目及已被接受的 `persistentDisks[]` 保持不变。

   ```bash
   ac config use-cluster global
   ac get hcsmachineconfigpool global-worker -n cpaas-system -o yaml
   # 编辑导出的 YAML，追加条目后：
   ac apply -f <updated-pool-config.yaml>
   ```

3. 修改副本数：

   ```bash
   ac config use-cluster global
   ac patch machinedeployment global-worker -n cpaas-system \
     --type='json' -p='[{"op": "replace", "path": "/spec/replicas", "value": <new-replica-count>}]'
   ```

4. 观察：

   ```bash
   ac get machines.cluster.x-k8s.io -n cpaas-system -w
   ac get machinedeployment global-worker -n cpaas-system
   ```

**预期结果**：`MachineDeployment` 报告新的副本数就绪；`ac get nodes` 中新节点 `Ready`。

**缩容**：缩容删除 worker 节点及其 ECS 实例；模板中的 `dataVolumes[]` 不保留，池管理持久盘仍由池跟踪，对应主机名条目留在池中即可复用。先确认负载可容忍节点丢失、没有关键数据只存放在被删节点上。

```bash
ac config use-cluster global
ac patch machinedeployment global-worker -n cpaas-system \
  --type='json' -p='[{"op": "replace", "path": "/spec/replicas", "value": <new-replica-count>}]'
ac get machines.cluster.x-k8s.io -n cpaas-system -w
```

**预期结果**：机器数量与新副本数一致。

#### 新增 worker 节点组

用于需要独立地址、flavor 或可用区的 worker。YAML：[05-new-worker-group.yaml](05-new-worker-group.yaml)。

1. **准备子网**：节点组使用的每个子网都必须在 `HCSCluster global` 的 `spec.network.subnets` 中（`create` 不再修改这个列表）。未列出时先在 VPC 中创建子网，再加入：

   ```bash
   ac config use-cluster global
   ac -n cpaas-system patch hcscluster global --type=json \
     -p='[{"op":"add","path":"/spec/network/subnets/-","value":{"name":"<subnet-name>"}}]'
   ac -n cpaas-system get hcscluster global \
     -o jsonpath='{.status.conditions[?(@.type=="SubnetReady")].status}{"\n"}{.spec.network.subnets[*].id}{"\n"}'
   ```

   **预期结果**：状态为 `True`，每个子网都有 ID。

2. **读取已有组的值**：

   ```bash
   ac config use-cluster global
   ac -n cpaas-system get machinedeployment global-worker \
     -o jsonpath='{.spec.template.spec.version}{"\n"}{.spec.template.spec.infrastructureRef.name}{"\n"}{.spec.template.spec.bootstrap.configRef.name}{"\n"}'
   ac -n cpaas-system get hcsmachinetemplate <machine-template-name> -o yaml
   ac -n cpaas-system get kubeadmconfigtemplate <bootstrap-template-name> -o yaml
   ```

   第一条输出 `<kubernetes-version>`、`<machine-template-name>`、`<bootstrap-template-name>`。

3. **填写 [05-new-worker-group.yaml](05-new-worker-group.yaml)**：占位符清单、含义与规划行（GW-18 ~ GW-27）见该 YAML 文件头「使用前必改」和各行 `[必改]` 注释，照填即可。

   - 不要设置 `providerID` 或 `serverId`。`/var/cpaas` 放在 `persistentDisks[]`，不要放在 `dataVolumes[]`。
   - **原文不一致（保留）**：原文说明 Kubernetes 1.35 及以上的 kubelet 配置补丁需要 `"imagePullCredentialsVerificationPolicy": "NeverVerify"`，而原文示例的补丁没有这一项；ACP 4.5 对应 Kubernetes 1.36。`<bootstrap-template-name>` 中与示例不同的字段以它为准，所以 `KubeadmConfigTemplate` 以第 2 步读出的已有模板为准。

4. **应用并观察**：

   ```bash
   ac config use-cluster global
   ac apply -f 05-new-worker-group.yaml
   ac -n cpaas-system get machines.cluster.x-k8s.io \
     -l cluster.x-k8s.io/deployment-name=global-<new-group> -w
   ```

**预期结果**：每个 `Machine` 为 `Running`，`ac get nodes` 中新节点 `Ready`。原文：`ac` 的 `destroy` 只删除 `ac` 渲染的对象，自己创建的模板需自行删除。

#### 替换 worker（修改机器规格）与更新 bootstrap 模板

- 改 CPU、内存、磁盘、镜像：导出当前 `HCSMachineTemplate`，改名并删除服务端字段（同 [替换控制面节点](#替换控制面节点修改机器规格)），`ac apply` 后执行：

  ```bash
  ac patch machinedeployment global-worker -n cpaas-system \
    --type='merge' -p='{"spec":{"template":{"spec":{"infrastructureRef":{"name":"<new-template>"}}}}}'
  ```

- 改 kubelet 设置或加入命令：新建 `KubeadmConfigTemplate`（原地修改不会滚动现有机器），再执行：

  ```bash
  ac patch machinedeployment global-worker -n cpaas-system \
    --type='merge' -p='{"spec":{"template":{"spec":{"bootstrap":{"configRef":{"name":"<new-bootstrap-template>"}}}}}}'
  ```

  保留 kubelet 补丁文件 `/etc/kubernetes/patches/kubeletconfiguration0+strategic.json` 的现有条目（包括证书路径），只改需要的部分。

两种情况都用 `ac get machines.cluster.x-k8s.io -n cpaas-system -w` 观察，每台机器运行在新模板上后完成。只改机器规格，不要修改 `MachineDeployment` 的 `spec.version`。

#### MachineHealthCheck

**控制面**：[03-machinehealthcheck-control-plane.yaml](03-machinehealthcheck-control-plane.yaml)，`<cluster-name>` 填 `global`，名称见 GCP-17。

- 定义在管理集群上，作用于某个集群；对 `global` 自身，管理集群就是 `global`。节点 `Ready` 为 `Unknown` 或 `"False"` 持续 `600s` 后 Machine 被修复（默认创建新 Machine 替换）。
- 前提：管理集群上至少已有一个 `MachineDeployment` 或 `KubeadmControlPlane`；用于 `global` 自身时，基础设施 provider 和 Cluster Bootstrap Provider 必须已装在 `global` 上。
- 创建命令原文未给出（文档未说明）：`ac apply -f <file>`。
- 它依赖 Cluster API 滚动更新：原来挂载的盘被移除，新机器上换成新盘。
- 风险：不健康节点恰为 etcd leader 且其 `kubelet` 不可用时，自动修复可能失败；超时过短或配置错误可能移除多个控制面节点，破坏 etcd quorum。

**worker**：[04-machinehealthcheck-worker.yaml](04-machinehealthcheck-worker.yaml)，`<cluster-name>` 填 `global`，名称见 GW-17。

- 选择器为 `cluster.x-k8s.io/deployment-name` 存在，即各 `MachineDeployment` 的 Machine；`nodeStartupTimeout: 30m`；`Ready` 为 `Unknown` 或 `"False"` 持续 `600s` 视为不健康。
- 前提与风险同上；原文未说明池管理持久盘（var-cpaas）在此场景下是否随替换保留。

### 7. 删除与重来

#### 安装中途失败后重来

| 情况 | 做法 |
|---|---|
| `setup.sh` 在预检之后报错退出 | 在 `setup.sh` 所在目录执行 `bash cleanup.sh -y`，再重跑 `create`。`cleanup.sh -y` 会重启主机并删除 `/root/.kube` |
| 需要改 `global.registry` 而 bootstrap 集群已启动 | 先在 `setup.sh` 目录执行 `bash cleanup.sh -y`，再重跑 `create` |
| 集群从未响应过 | 不能用 `ac` 删除，需在 HCS 侧清理失败的安装 |

#### 删除 global 集群

先删除业务集群（[workload/README.md](../workload/README.md) 删除业务集群），再删除 `global`。`destroy` 使用 `global-credential` Secret 中的凭据删除 `global` 集群及其创建的 HCS 资源。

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

### 8. 排障

「联系技术支持」时附上相关命令输出和日志。

安装期间（bootstrap 节点上，读取 bootstrap 集群）：

```bash
<extract-dir>/res/<arch>/ac adm alpha global status
<extract-dir>/res/<arch>/ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system get pods
<extract-dir>/res/<arch>/ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system logs deployment/cluster-api-provider-hcs-manager --tail=50
```

- 安装日志：`<install-dir>/logs/ac.log`；平台安装器日志：`/var/cpaas/data/installer.log`。
- 平台装好后一段时间，安装会删除 `/var/cpaas/data/alauda.kubeconfig`。文件不存在时，等 `create` 停止后重跑 `create`，它会重新导出该文件并继续。

| 阶段 | 现象 | 原因 | 处理 |
|---|---|---|---|
| 预检 | 无法访问 IAM 端点 | `externalGlobalDomain` 或 `schema` 错误，或 bootstrap 节点无法解析/访问 IAM 端点 | 检查 `install-config.yaml` 中的 `externalGlobalDomain`、`schema`；确认 bootstrap 节点能解析并访问 `iam-apigateway-proxy.<externalGlobalDomain>` 的 `TCP/443`（`http` 时 `TCP/80`）。然后重跑 `create` |
| 1 | `setup.sh` 预检报错退出 | bootstrap 节点不满足 OS 条件（swap、AppArmor、容器运行时、`/etc/cni`、`resolv.conf` 等） | 主机未改动。修复报出的原因后重跑 `create` |
| 1 | `setup.sh` 在预检之后报错退出 | — | 在 `setup.sh` 所在目录执行 `bash cleanup.sh -y`，再重跑 `create` |
| 1 | 仓库检查失败 | `global.registry` 错误 | 修正后运行错误输出中带 `--reuse-manifests=false` 的命令 |
| 提交安装时 | 报 `conflict with prepared input` | bootstrap 集群启动后 `global.registry`（地址或凭据）被修改，该值已固定 | 恢复原值后重跑 `create`；要用新值，先在 `setup.sh` 目录执行 `bash cleanup.sh -y`，再重跑 |
| 2 | `ProvidersReady` 不推进 | provider 镜像或 chart 拉取失败等 | `ac --kubeconfig /var/cpaas/data/alauda.kubeconfig get apprelease -A` 和 `... get pods -A` 检查；拉不到镜像或 chart 时重新上传 payload 后重跑 `create`；否则联系技术支持 |
| 4 | `MachinesProvisioned` 不推进 | 凭据或镜像/flavor/可用区/VPC/子网/安全组名称错误；配额不足；地址被占用 | 读 provider 日志（见上）。提示配额或地址占用时在 HCS 中释放；否则带日志联系技术支持。也可 `ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system describe machine <name>` |
| 4–5 | 实例已创建但一直不加入 | 节点到 Cluster Endpoint `TCP/6443` 或镜像仓库不通 | 检查子网和安全组下节点到 Cluster Endpoint `TCP/6443` 和仓库的连通性并修复；都通时联系技术支持 |
| 5 | `ControlPlaneReady` 不推进 | bootstrap 节点不在集群 VPC 内，或到 VIP `TCP/6443` 不通 | 确认 bootstrap 节点在集群 VPC 内；在其他 VPC 时联系技术支持。在同一 VPC 时检查到 VIP `TCP/6443` 的连通性并修复；能通时联系技术支持。可 `ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system describe kubeadmcontrolplane global-control-plane` 查看 conditions |
| 5 | 显示 `readyReplicas: 0` | 正常：第 6 阶段安装网络插件前节点为 NotReady | 继续等待 |
| 6 | `PlatformInstalled` 停滞 | 安装器错误 | 读 `/var/cpaas/data/installer.log` 最后几行和最新错误，修复其指出的原因，安装器会自动重试；无法判断时联系技术支持 |
| 8 | 报没有运行中的安装器 Pod | `ac` 需先复制安装器日志才删除 bootstrap 集群 | 等 `ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system get pods` 显示 `cpaas-installer` Pod `Running` 后重跑 `create`；不恢复则联系技术支持 |
| 8 | 在等待 provider | — | 依次执行 `ac login https://<platform-address> --name <session-name>`、`ac config use-cluster global`、`ac get moduleconfigs \| grep cluster-api-provider`。两个 provider 都在时继续等；否则联系技术支持 |
| 任意 | 节点拉不到镜像 | 节点网络到仓库不通，或 payload 不完整 | 检查节点网络到仓库的连通性；payload 不完整时重新上传 |

节点运维相关（扩容、新增节点组、节点替换）的故障：

```bash
ac config use-cluster global
ac logs -n cpaas-system deployment/cluster-api-provider-hcs-manager
ac describe hcsmachine <machine-name> -n cpaas-system
```

| 现象 | 原因 | 处理 |
|---|---|---|
| 扩容 / 新增节点组时节点加入集群失败 | 镜像与 Kubernetes 版本不匹配、节点不互通、配置池没有未使用条目 | 逐项确认并修正 |
| 扩容 / 新增节点组时机器停在 provisioning | HCS 资源、凭据或权限问题 | 读控制器日志，确认 HCS 资源、凭据和权限 |
| 新节点 `hostname` 返回带点全名，或 `hostname -f` 报 `Name or service not known` | 控制器早于 v1.0.1 等 | 查 `/var/log/cloud-init.log`、`/var/lib/cloud/instance/user-data.txt`，确认控制器为 v1.0.1+ |

其余节点运维故障（子网不可用、替换因可用区冲突失败等）的处理见第 6 节对应小节。

### 参考来源

- https://docs.alauda.io/container_platform/4.5/overview/release_notes.html
- https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/reference.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/troubleshooting.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/deleting.html
- https://docs.alauda.io/container_platform/4.5/install/next_steps.html
- https://docs.alauda.io/container_platform/4.5/install/validation.html
- https://docs.alauda.io/container_platform/4.5/install/prepare/planning.html
- https://docs.alauda.io/container_platform/4.5/install/prepare/communication_matrix.html
- https://docs.alauda.io/container_platform/4.5/install/prepare/external-platform-image-registry.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/huawei-cloud-stack.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/machine-health-check.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/migrate-hcs-node-fqdn-hostname.html
- https://docs.alauda.io/container_platform/4.5/configure/scalability/evaluating_global.html

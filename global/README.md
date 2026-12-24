# 三节点 Global 现场部署

本次在 kind 上以 root 执行。每段命令通过后再继续。按编号使用下表中的文件。其他环境、独立 Worker 或扩容请看[配置与运维参考](reference.md)。

ACP 控制台地址为 `156.3.1.63`，镜像仓库地址为 `156.3.1.26:443`。平台登录使用 [02-install-config.yaml](02-install-config.yaml) 中的管理员账号。仓库命令默认读取第 4 节准备的 `/root/registry.auth`。其他环境请更换测试凭据。

## 1. 部署顺序

| 文件 | 何时使用 | 按项目修改 |
|---|---|---|
| [01-mirror-registry-auth.txt](01-mirror-registry-auth.txt) | 第 4、5 节安装仓库并上传负载 | 第一行用户名、第二行密码，与 02 的 `global.registry` 保持一致 |
| [02-install-config.yaml](02-install-config.yaml) | 第 6 节创建集群 | 见第 2 节，安装目录中的副本必须命名为 `install-config.yaml` |
| [03-hcs-image-configmap.yaml.example](03-hcs-image-configmap.yaml.example) | 第 8 节验收后登记镜像 | IMS 名称、架构、OS 变体和组件版本 |
| [04 控制面健康检查](04-machinehealthcheck-control-plane.yaml) | 可选，集群就绪后 | 集群名、检查名称和超时 |
| [05 新增 Worker 组](05-new-worker-group.yaml) | 可选，扩容时 | 节点组、规格、网络、磁盘和节点地址 |
| [06 Worker 健康检查](06-machinehealthcheck-worker.yaml) | 可选，已有 Worker 时 | 检查名称、集群名及节点组选择条件 |

本次使用 01–03。04–06 按需单独执行，详见[运维参考](reference.md)。

三台新 ECS 同时运行控制面和平台组件，使用一个新 ELB。HCS Provider 自动创建资源。保留原有 ECS 和 `elb-Alauda`，无需另建虚拟机、监听器或 HAProxy。安装后 kind 长期提供仓库服务。

## 2. 现场复核

换项目时，先在 kind 上修改 01 和 02，再准备安装目录。下表字段均在 02 中。修改地址、区域或根域名后，同步更新第 3 节命令变量和后续验收地址。

| 02 中的字段 | 当前值或核对方式 |
|---|---|
| `global.registry` | `156.3.1.26:443`，核对地址和 01 中的认证信息 |
| `global.platform` | `address` 与 ELB VIP 相同，`extraAddresses` 填外部入口。核对管理员账号和密码 |
| `provider.hcs.credential` | 项目 ID `954be3ca2ea042d9af26f4d46c4e56a7`，区域 `sa-fb-1`，根域名 `fincloud.com`，协议 `https`。核对目标项目的 AK/SK |
| `provider.hcs.network` | VPC `vpc-uob-ai-coding`，子网 `subnet-ee80`，安全组 `default` |
| `provider.hcs.imageName / flavorName / availabilityZone` | `alaudaos-4.5.1-x86`、`16vCPUs_32GB_X86`、`az1.x86` |
| `cluster.ntpServers` | 已填 `172.27.194.6`。创建前确认所有节点可访问 UDP 123，kind 需单独同步。换项目时向网络管理员核对地址 |
| `cluster.sshKeys / network` | 更换为现场 SSH 公钥，三个网段见下方 |
| `provider.hcs.rootDisk / diskType`、`controlPlane.disks` | SSD，每台系统盘 100 GiB，containerd、kubelet、etcd、平台数据盘依次为 100、100、20、100 GiB |
| `controlPlane.hosts`、`provider.hcs.elb` | 三台节点与五个 ELB 地址按下表分配。EIP 绑定见第 9 节 |

**核对 HCS 实际参数**：切到目标资源空间，打开申请页，按 F12 → Network → Fetch/XHR，刷新后看 Preview/Response，无需提交订单。

- ECS：在 `flavors` 中按核数和内存定位，取 `name` 和 `availability_zones` 中的目标值。本现场 `X86_AZ` 是显示名，API 值为 `az1.x86`。
- EVS：在 `types` 中取 `volume_types[].name`，核对 `extra_specs` 的 `HW:availability_zone` 或 `RESKEY:availability_zones` 是否包含目标 AZ。不要填 `VBD`、`Thin` 或后端名称。
- IMS：在私有镜像中核对 `name`、架构、启动方式、状态和最小系统盘。项目 ID 取「我的设置 → 资源空间」，不是用户 ID 或租户 ID。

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

- **地址**　在 `vpc-uob-ai-coding` 的 `subnet-ee80`（156.3.1.0/24）复查 .60–.67 全部空闲。这些地址位于 DHCP 池中。保留已占用的 .41 和 .50。按[网络表](reference.md#16-网络连通性)核对安全组。
- **网段**　Pod `100.100.10.0/24`、Service `100.100.20.0/24`、Join `100.64.0.0/16`。确认路由无重叠，两个 /24 分别满足平台和扩展高峰容量。
- **资源**　确认项目 `sa-fb-1_UOB-AI-Coding` 的授权及剩余配额。在 `az1.x86` 使用 `16vCPUs_32GB_X86`，合计 48 核、96 GB、15 块 SSD 共 1260 GiB，另需 1 个 ELB 和 1 个云服务器组。IMS 镜像 `alaudaos-4.5.1-x86` 可用，系统盘 100 GiB。
- **安装机**　kind 保持固定地址，安装空间 300 GB、仓库空间 200 GB。核对下列输出和 [bootstrap 条件](reference.md#13-bootstrap-节点)。

```bash
id -u
date -u
timedatectl status
if command -v chronyc >/dev/null; then chronyc tracking; chronyc sources -v; fi
df -h /root /var /opt
lsblk
swapon -s
grep -v '^ *#' /etc/fstab | grep swap
systemctl is-active apparmor
systemctl is-enabled apparmor
cat /sys/module/apparmor/parameters/enabled
command -v containerd dockerd
ls -ld /etc/cni
cat /etc/resolv.conf
ss -lntp | grep -E ':(443|8080|12080|12443|16443) '
```

先对照可信时间源确认 kind 已同步，新节点上线后逐台复核 `date -u` 和同步状态。预期 root、无 swap 和容器运行时、AppArmor 已禁用、无 /etc/cni、DNS 可用。首次安装仓库前确认 443 空闲。检查无匹配项时 grep 可返回 1。

## 3. 准备安装目录

| 放到 kind 的路径 | 内容 |
|---|---|
| `/root/ACP_HCS/global/` | 本目录，含已填配置和本次测试凭据 |
| `/root/packages/core.tar` | 4.5.1 Core 原始 tar，改名为 core.tar |
| `/root/packages/aligned/` | 同版 Aligned 各个 tgz |
| `/root/packages/` | mirror-registry 原始 tar.gz |
| `/root/packages/agnostic/` | Agnostic 包，安装后按需发布 |

核对下载校验值和 SSH 公钥对应的私钥。首次使用空安装目录。重试时保留原目录，`cp -n` 会跳过已有副本。

```bash
umask 077
D=/root/global-install
mkdir -p "$D"
```

**设置命令环境**。重新登录终端后，先重新执行本段。

```bash
D=/root/global-install
I=/root/installer
PLATFORM=156.3.1.63          # global.platform.address
REG=156.3.1.26:443           # global.registry.address
REGION=sa-fb-1               # provider.hcs.credential.region
DOMAIN=fincloud.com          # provider.hcs.credential.externalGlobalDomain
case "$(uname -m)" in
  x86_64) ARCH=amd64 ;;
  aarch64) ARCH=arm64 ;;
esac
AC="$I/res/$ARCH/ac"
nc -vz "iam-apigateway-proxy.$DOMAIN" 443
for api in ecs evs vpc; do nc -vz "$api.$REGION.$DOMAIN" 443; done
```

端口连通只说明网络可达，另需核对 AK/SK 对目标项目的操作权限。VIP 在创建集群时分配。

<a id="upload"></a>
<a id="poc-upload"></a>
## 4. 创建镜像仓库

在 kind 上用 root 执行。将 `mirror-registry-v3.1.2-5.x86_64.tar.gz` 放在 `/root/packages/`。首次安装默认监听 HTTPS 443，数据写入 `/opt/mirror-registry/data`。确认端口空闲、数据盘挂载正确。已有可用仓库时也要准备 /root/registry.auth，跳过解压和安装。

**解压安装包**

```bash
cd /root/packages
tar -xzf mirror-registry-v3.1.2-5.x86_64.tar.gz
cd mirror-registry-v3.1.2-5.x86_64
```

确认可以覆盖 `/root/registry.auth` 后，复制仓库凭据。用户名和密码须与安装副本中的 `global.registry` 一致。

```bash
install -m 600 /root/ACP_HCS/global/01-mirror-registry-auth.txt /root/registry.auth
```

**安装并验证**。凭据写入成功后再执行。仓库已安装时只执行状态和访问检查。

```bash
./mirror-registry install --auth-file /root/registry.auth
./mirror-registry status
```

确认服务为 `active (running)`。默认安装生成自签 CA，以下命令在 Ubuntu 上信任本机生成的 CA。使用已受信证书时跳过前两行。

```bash
install -m 644 /opt/mirror-registry/conf/ca.crt /usr/local/share/ca-certificates/alauda-registry.crt
update-ca-certificates
(
  set -e
  set +x
  mapfile -t AUTH < /root/registry.auth
  test -n "${AUTH[0]}" && test -n "${AUTH[1]}" || exit 1
  curl -fsS -u "${AUTH[0]}:${AUTH[1]}" "https://$REG/v2/_catalog"
)
```

新仓库返回 `{"repositories":[]}`，已有仓库会列出镜像。401 时核对账号和密码。证书报错时检查 CA 和证书中的访问 IP。还需确认新节点信任该仓库证书。

**使用已有仓库时核对端口**。在仓库主机查看监听端口和服务状态。HTTPS 省略端口仍走 443。使用其他端口时，将 02 的 `global.registry.address` 和第 3 节的 `REG` 同步改成实际的 `主机:端口`，确认节点能访问该端口。上传负载前先用上面的 curl 验证认证和证书，不加 `-k`。

```bash
ss -lntp
./mirror-registry status
```

若已有 Provider Pod 报 `x509: certificate signed by unknown authority`，检查这些 Pod 所在节点的容器运行时是否信任仓库 CA。安装机上的 curl 成功只验证安装机。修改项目 YAML 不会更新已创建的 Pod。

## 5. 解压 Core 并上传平台镜像

### 5.1 准备 Provider 插件

从客户门户下载 ACP 4.5.1 对应架构的全部 ACP Common Aligned Extensions，放入 kind 的 `/root/packages/aligned/`。上传前按发布清单核对以下两个插件，缺包先补齐。

| 插件 | 用途 |
|---|---|
| Alauda Container Platform Cluster Bootstrap Provider（原 Kubeadm Provider） | 初始化 Kubernetes 和管理控制面 |
| Alauda Container Platform Infrastructure Provider for Huawei Cloud Stack（原 HCS Infrastructure Provider） | 创建和管理 HCS 云资源 |

### 5.2 上传安装负载

将全部 Aligned 包复制到 Core 的 `plugins/`，Agnostic 包留到第 10 节发布。

```bash
tar -xf /root/packages/core.tar -C /root
cp /root/packages/aligned/*.tgz "$I/plugins/"
ls -l "$AC" "$I/plugins/"
grep -F 'v1.36.4-acp.4' "$I/res/product.yaml"
```

确认 ac 可执行、版本匹配。上传时使用第 3 节的仓库地址，从 `/root/registry.auth` 读取账号和密码。

<a id="registry-push"></a>

```bash
(
  set -e
  set +x
  cd "$I"
  REGISTRY_ADDRESS="${REG:?请先设置仓库地址}"
  mapfile -t AUTH < /root/registry.auth
  REGISTRY_USERNAME="${AUTH[0]:?缺少仓库用户名}"
  REGISTRY_PASSWORD="${AUTH[1]:?仓库凭据第二行缺少密码}"
  bash res/upload.sh all "$REGISTRY_ADDRESS" "$REGISTRY_USERNAME" "$REGISTRY_PASSWORD"
  bash res/upload.sh necessary "$REGISTRY_ADDRESS" "$REGISTRY_USERNAME" "$REGISTRY_PASSWORD"
  echo 'all 和 necessary 均已成功'
)
```

两次上传都成功后再创建集群。`necessary` 会额外上传安装器等制品。失败时先检查仓库写权限和 plugins 中的包。HCS 由下一节的 `ac` 读取安装副本中的 `global.registry` 认证信息，跳过手动运行 `setup.sh`。

## 6. 渲染 manifests 并创建 Global

把 02 复制为安装器要求的文件名。重试时保留原副本，若 cmp 输出差异，先核对实际安装配置再继续。

```bash
cp -n /root/ACP_HCS/global/02-install-config.yaml "$D/install-config.yaml"
chmod 600 "$D/install-config.yaml"
cmp /root/ACP_HCS/global/02-install-config.yaml "$D/install-config.yaml"
```

先渲染并核对三台机器，再执行创建。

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

## 7. 监控 8 个阶段

**Provider 插件安装由第 6 节的 `ac adm alpha global create` 自动完成。** 第 2 阶段安装到临时 bootstrap 集群，第 8 阶段安装到正式 Global。无需提前手动安装。第 2 阶段停滞时，在 kind 另开终端检查拉取镜像和启动事件。

```bash
/root/installer/res/amd64/ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system get pods
/root/installer/res/amd64/ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system get events --sort-by=.metadata.creationTimestamp | tail -30
```

若提示缺镜像，核对第 5 节插件包和两次上传结果。修复后等原 create 退出再重跑。第 8 阶段等待插件时，按第 8 节登录 Global 查看 ModuleConfig。两项都在则继续等待，缺项联系技术支持。

等待安装的 8 个阶段完成。可在 kind 另开终端运行 `/root/installer/res/amd64/ac adm alpha global status` 查看进度（bootstrap 集群存在时可用）。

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

失败时查看安装目录 `$D/logs/ac.log` 和 `cpaas-installer.log`，按 [排障表](reference.md#8-排障) 处理。第 4 阶段先核对凭据和资源名称，第 5 阶段检查 kind 到 VIP 的 TCP 6443。**不要删除资源重试**；中断后重跑同一 `create` 命令即可，已完成的工作会跳过。

**第 4 阶段停在 1/3**：若首台 ECS 已 `ACTIVE`，但 KCP 报 `EtcdMemberHealthy=Unknown`，且 etcd 日志出现 `x509 ... current time ... is before ...`，先比对 kind 和该节点的 `date -u`。本次首台落后 9 分 39 秒，临时校时后安装继续。漏填 NTP 时的处理见[现场排查记录](../troubleshooting.md#ntp-recovery)。

## 8. 内网验收与镜像登记

先确认内网控制台能登录。若组件仍在启动，等待几分钟后复查。

```bash
"$AC" login "https://${PLATFORM:?请先设置新 VIP}" --name hcs-global
"$AC" config use-cluster global &&
"$AC" get moduleconfigs | grep cluster-api-provider
"$AC" -n cpaas-system get deployments | grep cluster-api-provider
"$AC" get crd hcsclusters.infrastructure.cluster.x-k8s.io hcsmachines.infrastructure.cluster.x-k8s.io hcsmachinetemplates.infrastructure.cluster.x-k8s.io hcsmachineconfigpools.infrastructure.cluster.x-k8s.io
"$AC" get nodes -o wide
"$AC" -n cpaas-system get machines.cluster.x-k8s.io
"$AC" get clustermodule global -o jsonpath='{.status.base.deployStatus}{" "}{.status.base.runningStatus}{"\n"}'
"$AC" -n cpaas-system get registry cpaas-registry -o yaml
"$AC" -n cpaas-system get pods
```

确认 3 台机器 Running、3 个节点 Ready、地址与第 2 节上表一致、两个 provider（Cluster Bootstrap Provider、HCS Infrastructure Provider）均已安装且控制器副本全部 Ready、四项 HCS CRD 均存在、基础模块 Completed Healthy、仓库 Ready 且端点为 `156.3.1.26:443`，管理员可登录控制台。

**登记 Global 镜像（供后续升级定位镜像）**。每个上传到 HCS 的镜像都要在 `global` 上登记 image ConfigMap：创建集群不读取它，但以后升级只能靠它找到镜像。从[镜像登记模板](03-hcs-image-configmap.yaml.example) 复制现场文件并按下表替换所有同名占位符，镜像变体和架构按实际下载包选择。

```bash
umask 077
D=/root/global-install
cp -n /root/ACP_HCS/global/03-hcs-image-configmap.yaml.example "$D/image.yaml"
vi "$D/image.yaml"
```

| 占位符 | ACP 4.5.1 填法 |
|---|---|
| `<os>` | 本次 M55 镜像填 `m55` |
| `<arch-in-name>` / `<architecture>` | x86 分别填 `x86-64` / `x86_64`，ARM 两处均填 `aarch64` |
| `<acp-version>` | 两处都只填 `4.5.1`，模板已有前缀 v |
| `<image-name>` | 与安装 YAML 的 `provider.hcs.imageName` 完全一致，本次为 `alaudaos-4.5.1-x86` |
| `<kubernetes-version>` / `<etcd-tag>` | 分别填 `v1.36.4-acp.4` / `v3.6.13-acp.6` |

```bash
"$AC" config use-cluster global &&
"$AC" -n cpaas-system get cm -l cpaas.io/hcs-vm-template -L cpaas.io/hcs-vm-template
"$AC" -n kube-public get cm base-component-version -o yaml
```

确认默认 Kubernetes 版本与镜像一致。同版本同架构已有正确记录时跳过下面的 apply，有冲突时先核实镜像名；以后创建业务集群若共用同一镜像，只登记一次。

```bash
"$AC" apply -f "$D/image.yaml"
"$AC" get -f "$D/image.yaml" -o yaml
```

确认版本标签为 v4.5.1，架构、镜像名与规划一致。

## 9. 切换外部入口

仅在内网验收通过后操作。`extraAddresses` 声明额外入口，EIP 绑定在 HCS 完成。

1. 在 HCS → 弹性负载均衡 → 负载均衡器中按服务地址 156.3.1.63 找到 ACP 新建的实例，核对 443 监听和后端健康状态。不要操作 156.3.1.41 的 elb-Alauda。
2. 在弹性 IP 列表查看 172.27.245.168 当前归属。若已绑定目标 ELB，直接验证。若绑定 global-ha 或其他资源，确认可以中断原入口并安排切换后才解绑，保留 EIP，不要释放。若还需保留原入口，先停止切换。
3. 在新 ELB 的“基本信息 → 弹性IP → 绑定弹性IP”选择空闲的 172.27.245.168，确认服务地址为 156.3.1.63 后提交。若列表中不可选，核实项目、区域、权限和绑定状态。
4. 从能路由到该 EIP 的客户端登录 `https://172.27.245.168`，确认与内网入口为同一平台。若改用自有证书，IP SAN 需包含两个地址。

若外部验证失败，先通过内网 VIP 确认平台正常，再核对绑定、路由和 443 监听。需要恢复原入口时按事先确认的窗口恢复原绑定。

<a id="poc-publish"></a>
## 10. 按需发布扩展

两个 Provider 随集群创建自动安装。交付范围不含附加组件时直接进入第 11 节。

将 Agnostic 包和 Aligned 中的 Operator 包放到 /root/packages/publish/，用 `violet show 包路径` 确认类型和版本。使用 Violet 4.2.13+，在控制台个人资料 → API Tokens 创建短期令牌。以下示例只向 `global` 发布（本次无业务集群）。

```bash
(
  set -e
  set +x
  read -rsp '平台令牌 > ' TOKEN
  echo
  mapfile -t AUTH < /root/registry.auth
  test -n "${AUTH[0]}" && test -n "${AUTH[1]}" || exit 1
  PASS="${AUTH[1]:?仓库凭据第二行缺少密码}"
  violet push /root/packages/publish --platform-address "https://$PLATFORM" \
    --platform-token "$TOKEN" --clusters "global" \
    --dest-repo "$REG" --username "${AUTH[0]}" --password "$PASS"
)
```

在 OperatorHub 和插件列表核对约定的名称和版本。按交付范围另行安装所需组件。

## 11. 备份与归档

将整个 /root/global-install 备份到已挂载的受控加密存储（示例挂载点 /mnt/backup），保留 manifests、output/kubeconfig 和日志——它们是 `install-config.yaml`、kubeconfig 和日志的唯一副本，kubeconfig 不会自动续期。

```bash
mountpoint -q /mnt/backup &&
tar -C /root -czf "/mnt/backup/acp-global-$(date +%Y%m%d-%H%M%S).tgz" global-install
```

用 `tar -tzf 归档文件路径` 确认 install-config.yaml、manifests/、output/kubeconfig 和 logs/ 都在。归档含密钥和明文凭据，仅限授权管理员访问。将 SSH 私钥单独托管。备份验证前保留 kind；kind 兼作镜像仓库，须长期保留。

# ACP 4.5.1 在 HCS 上的现场部署手册

> **本次只建三节点 Global**，使用[单集群操作步骤](global/global-only.md)和[专用 YAML](global/02-global-only.yaml)。下方通用方案的 worker 和业务集群步骤跳过。

按编号在同一个 root Bash 会话中分段执行。每段检查通过再继续。直接编辑模板的副本，保留仓库原件。安装包、客户账号、网络和实际 IP 需现场提供。安装命令属于 Technology Preview。

**适用范围** 两套集群共用 HCS 项目、VPC、账号、Alauda OS 镜像、SSH 公钥和有认证的外部仓库。每套 3 控制面 + 3 worker、单网卡、SSD，IAM 用 HTTPS，使用平台生成的自签证书和镜像时间源。若需企业证书、独立项目、专用仓库、多网卡或不同节点数，改走 [Global 手工部署](global/README.md) 和 [业务集群手工部署](workload/README.md)。不要把整个目录交给 ac apply。

## 1. 与客户核对资源

- [ ] 按[交付检查单](delivery-checklist.md)确认项目授权和配额。两套共 12 台 ECS、2 个 ELB、2 个控制面 server group。按模板共 54 块 EVS（含 12 块系统盘），数据及持久盘合计 3720 GiB，另加系统盘和扩容余量。确认目标可用区支持所选规格和 SSD。
- [ ] 在 HCS 目标资源空间创建或选定 VPC、子网和安全组，记录精确名称。按 [Global 网络表](global/README.md#16-网络连通性) 和 [业务网络表](workload/README.md) 配置规则。为每套集群留出 11 个空闲 IPv4，分别给 VIP、2 个 L4、2 个 L7 和 6 台 ECS。排除网关和已占用地址，不要预建 ELB 或绑定 VIP。给平台域名建 A 记录指向 Global VIP，或直接使用该 IP。
- [ ] 从 Customer Portal 的 Marketplace → Batch Download → Install 选择 4.5.1 和目标架构，取 Core、Common Aligned 和 Common Agnostic 三组包。OS 下载页取同版 qcow2。在 HCS 镜像服务中从镜像文件创建私有系统盘镜像，选择相符的 CPU 架构、OS 和系统盘容量，确认状态可用、目标项目可见。记录镜像名和变体。核对 Kubernetes 为 v1.36.4-acp.4，etcd 为 v3.6.13-acp.6。
- [ ] 在 Global VPC 准备独立 Linux bootstrap，静态地址，x86 至少 4 核 8 GB、300 GB，ARM 至少 6 核 12 GB。按 [bootstrap 自检](global/README.md#13-bootstrap-节点) 确认无 swap、容器运行时和旧 CNI 配置。准备 tar、curl、nc 和 SSH 工具。检查 DNS、时间同步及仓库证书信任。

| 集群 | Pod CIDR | Service CIDR | Kube-OVN Join CIDR |
|---|---|---|---|
| Global | 100.100.10.0/24 | 100.100.20.0/24 | 100.64.0.0/16 |
| 业务 | 100.100.30.0/24 | 100.100.40.0/24 | 100.65.0.0/16 |

这六段已预填，不用逐项改。与客户核对 VPC、专线、VPN、其他集群和已有路由，特别是 100.64.0.0/10 的使用情况。每个 /24 总共只有 256 个地址，可分配数更少。分别统计平台组件、业务、滚动升级峰值所需的 Pod IP 和 ClusterIP，再留扩容余量。容量不足或有重叠时在安装前修改对应安装 YAML 的 `cluster.network`，扩大掩码范围时重新核对网络边界。

## 2. 复制并修改安装 YAML

把项目放在 bootstrap 的 /root/ACP_HCS。将 Core 的 tar 归档命名为 /root/packages/core.tar，将 Aligned 的 tgz 放在 /root/packages/aligned/，Agnostic 放在 /root/packages/agnostic/。确认校验值与下载记录一致。

首次安装时从 [Global 模板](global/02-install-config.yaml) 和 [业务模板](workload/04-install-config.yaml) 各复制一份。使用空的安装目录，后续重试保留原目录。

```bash
umask 077
D=/root/acp-install
cd /root/ACP_HCS
mkdir -p "$D/global" "$D/workload" /root/.ssh
cp -n global/02-install-config.yaml "$D/global/install-config.yaml"
cp -n workload/04-install-config.yaml "$D/workload/install-config.yaml"
chmod 600 "$D/global/install-config.yaml" "$D/workload/install-config.yaml"
# 已有密钥时跳过生成，查看实际使用的 .pub 文件
test -f /root/.ssh/acp || ssh-keygen -t ed25519 -f /root/.ssh/acp
cat /root/.ssh/acp.pub
vi "$D/global/install-config.yaml"
vi "$D/workload/install-config.yaml"
```

按下表替换未注释行里的 `<...>`，连尖括号一起去掉。保留缩进和列表前的短横线。密码、AK/SK、项目 ID 建议用单引号包住，值里的单引号写成两个单引号。数字字段不加引号。两处 `<password>` 分别对应仓库和平台，逐处填写。

### 两份 YAML 都要修改

| 字段 | 填写方法 |
|---|---|
| `cluster.sshKeys` | 粘贴 .pub 文件完整一行，包括密钥类型。不要填文件路径或私钥 |
| `provider.hcs.imageName`、`flavorName` | 填 HCS 内已上传的镜像名和 ECS 规格 API 名。两套集群可选不同规格 |
| `provider.hcs.network` | `vpcName`、`securityGroupName`、`subnetName` 填对应 VPC、安全组、主子网名称 |
| `provider.hcs.elb` | `vipAddress` 填本集群 VIP，`l4.ips` 和 `l7.ips` 各填两个地址。默认使用主子网 |
| `provider.hcs.rootDisk.sizeGiB` | 按镜像最小容量和现场规划填整数，例如 `100` |
| `controlPlane.hosts`、`computes[0].hosts` | 每组填 3 对 hostname 和 ip。主机名用小写字母、数字和中间连字符。单网卡保留 `additionalIps: []` |
| `cluster.network` | 已按第 1 节预填，保留即可 |

下表演示如何分配地址。现场按实际子网逐个填写，列表中不要直接写范围。节点和 ELB 地址均来自 HCS 子网，不能从 Pod、Service 或 Join 网段取值。

| 用途 | Global 示例 | 业务示例 |
|---|---|---|
| VIP | 192.168.10.10 | 192.168.20.10 |
| L4 | `[192.168.10.11, 192.168.10.12]` | `[192.168.20.11, 192.168.20.12]` |
| L7 | `[192.168.10.13, 192.168.10.14]` | `[192.168.20.13, 192.168.20.14]` |
| 控制面 | global-cp-0 至 2，192.168.10.21 至 23 | prod01-cp-0 至 2，192.168.20.21 至 23 |
| worker | global-worker-0 至 2，192.168.10.31 至 33 | prod01-worker-0 至 2，192.168.20.31 至 33 |

### 仅 Global 修改

- `global.registry` 里填 `address`（例如 `registry.example.com:443`）、`username` 和 `password`。地址不带协议或路径。
- `global.platform.address` 填解析到 Global VIP 的域名或 VIP 本身，不带协议和端口。保留 `username: admin@cpaas.io`，设置 `password`，8–32 位且含字母、数字和 `!#$%&()*+=?@^_~-` 中的符号。使用自签证书时删除整个 `cert:` 块和子项。使用已有 PEM 证书时保留该块，填写证书和私钥在 bootstrap 上的绝对路径。
- `provider.hcs.credential` 里填 `accessKey` 和 `secretKey`（My Settings → Access Keys）、`projectID`（My Settings → Resource Spaces 的 ID）、`region`（区域 API 名）、`externalGlobalDomain`（外部根域名，不带协议），保留 `schema: https`。

### 仅业务集群修改

- `cluster.clusterName` 填业务集群名，例如 `prod01`。使用小写字母、数字和中间连字符，避开 `global` 和 `global-` 前缀。
- 文件末尾的 `credentialRef.name` 填集群名加 `-hcs`，例如 `prod01-hcs`，与第 6 节创建的 Secret 同名。保留 `namespace: cpaas-system`。继承 Global 仓库时保持 `registrySecretRef` 注释。

## 3. 解压并设置命令环境

```bash
tar -xf /root/packages/core.tar -C /root
cp /root/packages/aligned/*.tgz /root/installer/plugins/
ls /root/installer/plugins/
find /root/installer -name product.yaml -exec grep -H -F 1.36.4-acp.4 {} \;
```

若版本字段未直接列出，以 Core 发布清单核对。确认解压路径为 /root/installer，版本匹配且 plugins 内有全部 Aligned 包。不要复制 Agnostic。若重新登录终端，重新执行以下环境设置。

```bash
D=/root/acp-install
I=/root/installer
# 先将以下示例替换为第 2 节 YAML 中的实际值
PLATFORM='acp.example.com'       # global.platform.address
W='prod01'                       # cluster.clusterName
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

<a id="upload"></a>
## 4. 准备仓库并上传

**已有仓库直接跳到上传。** 无仓库的测试环境可用单实例 mirror-registry。准备 500 GB 以上空间，将同架构 mirror-registry 包解压至 /root/mirror，确认 443 空闲。凭据文件只写两行，依次是用户名和密码。Global 安装 YAML 中的仓库地址与实际监听地址一致。

```bash
cd /root/mirror
cp -n /root/ACP_HCS/global/01-mirror-registry-auth.txt.example mirror-registry-auth.txt
chmod 600 mirror-registry-auth.txt
vi mirror-registry-auth.txt
./mirror-registry install --auth-file mirror-registry-auth.txt --data-dir /cpaas/registry --listen 443
```

保留该主机和数据盘。使用私有 CA 时将签发链纳入上传机和节点信任，证书 SAN 应覆盖访问地址。若节点无法信任该链，改用已受信的仓库后再安装。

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

## 5. 创建 Global

```bash
"$AC" adm alpha global manifests --dir "$D/global" --provider hcs
ls "$D/global/manifests"
```

核对生成的机器池、节点地址、镜像和磁盘。检查通过且配置未变时，创建提示复用 manifests 可回车确认。渲染失败先修复，禁止直接编辑 manifests。

```bash
"$AC" adm alpha global create --dir "$D/global" --provider hcs
```

等 8 个阶段完成。失败时查看 global/logs/ac.log 和 cpaas-installer.log，按 [Global 排障](global/README.md#8-排障) 处理。第 4 阶段先核对凭据和资源名称，第 5 阶段检查 bootstrap 到 VIP 的 TCP 6443。不要删除资源重试。

```bash
"$AC" login "https://$PLATFORM" --name hcs-delivery
"$AC" config use-cluster global
"$AC" get moduleconfigs | grep cluster-api-provider
"$AC" get nodes
"$AC" get clustermodule global -o jsonpath='{.status.base.deployStatus}{" "}{.status.base.runningStatus}{"\n"}'
"$AC" -n cpaas-system get registry cpaas-registry -o yaml
"$AC" -n cpaas-system get pods
```

使用 admin@cpaas.io 和设置的管理员密码。确认浏览器可登录，Bootstrap 和 HCS 两个 provider 已出现，6 个节点 Ready，基础模块 Completed Healthy，仓库 Ready 且端点正确，关键 Pod 正常。刚装完可等几分钟复查。

## 6. 在 Global 准备业务集群

从[凭据模板](workload/01-hcs-credential.env.example)和[镜像登记模板](workload/02-hcs-image-configmap.yaml.example)复制现场文件。仅首次执行，编辑完成后再运行创建命令。

```bash
umask 077
cd /root/ACP_HCS
grep -v '^#' workload/01-hcs-credential.env.example > "$D/hcs-credential.env"
chmod 600 "$D/hcs-credential.env"
cp -n workload/02-hcs-image-configmap.yaml.example "$D/image.yaml"
vi "$D/hcs-credential.env"
vi "$D/image.yaml"
```

**hcs-credential.env** 逐行填写第 2 节 Global 的 `provider.hcs.credential` 六个值。保持 `key=value`，等号两边不加空格，不带 YAML 的引号。不要在终端执行这个文件。

**image.yaml** 按下表替换所有同名占位符。镜像变体和架构按实际下载包选择。

| 占位符 | ACP 4.5.1 填法 |
|---|---|
| `<os>` | `m55`、`ko` 或 `ku` |
| `<arch-in-name>` / `<architecture>` | x86 分别填 `x86-64` / `x86_64`，ARM 两处均填 `aarch64` |
| `<acp-version>` | 两处都只填 `4.5.1`，模板已有前缀 v |
| `<image-name>` | 与两份 YAML 的 `provider.hcs.imageName` 完全一致 |
| `<kubernetes-version>` / `<etcd-tag>` | 分别填 `v1.36.4-acp.4` / `v3.6.13-acp.6` |

确认业务 YAML 的 `credentialRef.name` 与下方命令中的 `$W-hcs` 展开后一致。例如 W 为 prod01 时会创建 prod01-hcs。

```bash
"$AC" config use-cluster global &&
"$AC" -n cpaas-system create secret generic "$W-hcs" --from-env-file="$D/hcs-credential.env" &&
"$AC" -n cpaas-system get secret "$W-hcs" &&
rm "$D/hcs-credential.env"
```

只在首次创建 Secret 时执行。若同名对象已存在，先确认归属和凭据引用，避免覆盖。两套集群共用一个镜像，只登记一次。

```bash
"$AC" -n cpaas-system get cm -l cpaas.io/hcs-vm-template -L cpaas.io/hcs-vm-template
"$AC" -n kube-public get cm base-component-version -o yaml
```

确认默认 Kubernetes 版本与镜像一致。同版本同架构已有正确记录时跳过第一条 apply，有冲突时先核实镜像名。

```bash
"$AC" apply -f "$D/image.yaml"
"$AC" get -f "$D/image.yaml" -o yaml
"$AC" adm alpha cluster manifests --dir "$D/workload" --provider hcs
ls "$D/workload/manifests"
```

确认版本标签为 v4.5.1，架构、镜像名和业务机器池与规划一致。业务集群继承 Global 仓库，无需创建专用仓库 Secret。

## 7. 创建并验收业务集群

```bash
"$AC" config use-cluster global &&
"$AC" adm alpha cluster create --dir "$D/workload" --provider hcs
```

创建已提交后只查进度。复用提示同上。若报错，先核对对象是否已存在，再按[业务集群排障](workload/README.md#9-排障)处理。

```bash
"$AC" adm alpha cluster status --cluster "$W"
"$AC" adm alpha cluster wait-for install-complete --cluster "$W"
"$AC" -n cpaas-system get machines.cluster.x-k8s.io
"$AC" config sync
"$AC" config use-cluster "$W" &&
"$AC" get nodes -o wide &&
"$AC" get pods -A
"$AC" config use-cluster global
```

确认 4 阶段全部完成、机器 Running、业务 6 个节点 Ready，IP 对应规划，系统 Pod 无持续拉取失败或反复重启。控制台确认业务集群可访问。失败时保留 workload/logs/ac.log，已创建的集群不要重跑 create。

<a id="publish"></a>
## 8. 发布扩展并归档

将 Agnostic 包和 Aligned 中的 Operator 包放到 /root/packages/publish/，用 `violet show 包路径` 确认类型和版本。使用 Violet 4.2.13+，在控制台个人资料 → API Tokens 创建短期令牌。以下示例向两套集群发布同一批 Operator，只需业务集群时将 clusters 改为 "$W"。集群插件按亲和性分发。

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

在 OperatorHub 和插件列表核对约定的名称和版本。按交付范围另行安装所需组件。将两套安装目录备份到已挂载的受控加密存储，示例挂载点为 /mnt/backup。

```bash
mountpoint -q /mnt/backup &&
tar -C /root -czf "/mnt/backup/acp-$(date +%Y%m%d-%H%M%S).tgz" acp-install
```

用 `tar -tzf 归档文件路径` 确认两个 install-config.yaml、两套 manifests 和日志、Global 的 output/kubeconfig 都在。归档含密钥和明文凭据，仅限授权管理员访问。将 SSH 私钥单独托管。备份验证前保留 bootstrap，兼作仓库时长期保留。

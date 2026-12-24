# HCS 业务集群现场部署

仅在需要新增业务集群时执行。已有 Global 负责创建和管理业务集群，无需再装 bootstrap。以下按共享 Global 仓库、3 个控制面和 3 个 Worker 部署。专用仓库、多网卡、扩容或删除参阅[配置与运维参考](reference.md)。

| 文件 | 使用步骤 | 按项目修改 |
|---|---|---|
| [01-hcs-credential.env.example](01-hcs-credential.env.example) | 第 2 节，复用 Secret 时跳过 | AK/SK、项目 ID、区域、根域名和协议 |
| [02-hcs-image-configmap.yaml.example](02-hcs-image-configmap.yaml.example) | 第 3 节，已登记时跳过 | IMS 名称、架构和版本 |
| [03-registry-credential-secret.yaml.example](03-registry-credential-secret.yaml.example) | 仅专用仓库，在第 4 节前创建 | Secret 名、仓库地址及认证信息。共享仓库跳过 |
| [04-install-config.yaml](04-install-config.yaml) | 第 4 节，创建业务集群 | 集群名、Secret 引用、网段、节点和 ELB，详见第 4 节 |
| [05-machinehealthcheck-control-plane.yaml](05-machinehealthcheck-control-plane.yaml) | 按需启用控制面健康检查 | 集群名、检查名称和超时 |
| [06-machinehealthcheck-worker.yaml](06-machinehealthcheck-worker.yaml) | 按需启用 Worker 健康检查 | 集群名、检查名称和节点组 |
| [07-new-worker-group.yaml](07-new-worker-group.yaml) | 按需扩容 | 节点组、规格、网络和磁盘 |

## 1. 确认具备创建条件

- 从管理机登录平台，确认 ac 可用、Global 已验收，能看到 Cluster Bootstrap 和 HCS 两个 Provider。
- 确认目标项目有 6 台 ECS、27 块 EVS、1 个 ELB 和 1 个控制面云服务器组的配额。按模板数据盘共 1860 GiB，另加系统盘。
- 预留 11 个空闲地址，含 6 个节点、1 个 VIP、2 个 L4 和 2 个 L7。检查[网络连通性](reference.md#13-网络连通性业务集群相关)，尤其是 Global 到业务 VIP 的 TCP 6443、11780。
- 确认业务网段可访问平台和镜像仓库。模板预设 Pod 100.100.30.0/24、Service 100.100.40.0/24、Join 100.65.0.0/16，复核路由冲突和容量。

把本目录复制到管理机。以下路径、平台地址和集群名按现场修改，使用同一 Bash 会话，切换集群失败时停止操作。

```bash
umask 077
SRC=/root/ACP_HCS/workloadcluster
PLATFORM=156.3.1.63
W=prod01
D="/root/$W-install"
mkdir -p "$D"
ac login "https://$PLATFORM" --name hcs-delivery
ac config use-cluster global && ac get moduleconfigs | grep cluster-api-provider
ac -n kube-public get cm base-component-version -o yaml
ac -n cpaas-system get secret public-registry-credential -o jsonpath='{.data.registry}' | base64 -d
echo
```

记下平台默认 Kubernetes 版本和仓库地址。IMS 镜像必须携带相同的 Kubernetes 版本。使用专用仓库时，在第 3 节后完成[专用仓库准备](reference.md#步骤-3-确认镜像仓库)，创建后不能切换绑定。

### 1.1 检查和补装 Provider 插件

在已完成安装的 Global 上检查。两个插件都已就绪时跳过补装。仅有 ModuleConfig 记录但控制器未就绪时，先排查 Pod 事件。

```bash
ac config use-cluster global &&
ac -n cpaas-system get deployments | grep cluster-api-provider
ac get crd hcsclusters.infrastructure.cluster.x-k8s.io hcsmachines.infrastructure.cluster.x-k8s.io hcsmachinetemplates.infrastructure.cluster.x-k8s.io hcsmachineconfigpools.infrastructure.cluster.x-k8s.io
```

1. 在管理员视图进入「Marketplace → Cluster Plugins」，选择 `global`。查找 **Alauda Container Platform Cluster Bootstrap Provider** 和 **Alauda Container Platform Infrastructure Provider for Huawei Cloud Stack**。
2. 插件已上架时直接进入下一步。若缺包，从客户门户的 ACP Common Aligned Extensions 下载与 Global 版本和架构匹配的缺失包。将待发布的 tgz 单独放入 `/root/packages/providers/`。在有 Violet 4.2.13+ 的管理机上执行以下命令。REG 使用第 1 节查到的实际仓库地址，平台令牌从个人资料的 API Tokens 创建。

```bash
(
  set -e
  set +x
  read -rp '仓库地址 > ' REG
  read -rp '仓库用户名 > ' USER_REG
  read -rsp '仓库密码 > ' PASS
  echo
  read -rsp '平台令牌 > ' TOKEN
  echo
  violet push /root/packages/providers --platform-address "https://$PLATFORM" \
    --platform-token "$TOKEN" --clusters global \
    --dest-repo "$REG" --username "$USER_REG" --password "$PASS"
)
```

3. 回到集群插件页面，依次安装缺少的 Bootstrap 和 HCS 插件，目标均选 `global`。安装完成后重新检查 ModuleConfig、Deployment 和 CRD。确认两个插件均已安装、控制器副本全部 Ready、四项 CRD 均存在，再继续。

## 2. 在 Global 准备 HCS 凭据

首次创建用全新的目录。已有集群重试前先看[重跑条件](reference.md#7-重跑-create-的规则)。如复用已经核实的凭据 Secret，跳过本节并在第 4 节填写它的实际名称。

```bash
grep -v '^#' "$SRC/01-hcs-credential.env.example" > "$D/hcs-credential.env"
chmod 600 "$D/hcs-credential.env"
vi "$D/hcs-credential.env"
```

按[凭据模板](01-hcs-credential.env.example)填 AK、SK、资源空间 ID、区域 API 名、外部根域名及协议。每行使用 key=value，不加引号。确认目标 Global 和 Secret 名后执行。

```bash
ac config use-cluster global &&
ac -n cpaas-system create secret generic "$W-hcs" --from-env-file="$D/hcs-credential.env" &&
ac -n cpaas-system get secret "$W-hcs" &&
rm "$D/hcs-credential.env"
```

创建失败时保留文件排查。同名 Secret 已存在时先确认归属和引用关系，不要覆盖共享凭据。

## 3. 核对镜像登记

```bash
ac config use-cluster global &&
ac -n cpaas-system get cm -l cpaas.io/hcs-vm-template -L cpaas.io/hcs-vm-template
```

若 Global 已登记同版本、同架构的同一镜像，跳过下方登记命令。若已有记录指向不同镜像，先核对版本和用途。仅缺少记录时执行以下命令。

```bash
cp -n "$SRC/02-hcs-image-configmap.yaml.example" "$D/image.yaml"
vi "$D/image.yaml"
```

填写 IMS 镜像名、OS 变体和架构。x86 在名称中填 x86-64，在 architecture 中填 x86_64。ACP 4.5.1 的版本占位符只填 4.5.1，Kubernetes 和 etcd 分别填 v1.36.4-acp.4、v3.6.13-acp.6。完整规则见[镜像登记](reference.md#步骤-2-为镜像登记-image-configmap)。

```bash
ac config use-cluster global &&
ac apply -f "$D/image.yaml" &&
ac get -f "$D/image.yaml" -o yaml
```

共享仓库直接进入第 4 节。若使用专用仓库，先按[专用仓库准备](reference.md#步骤-3-确认镜像仓库)用 03 创建 Secret，记录名称供 04 引用。

## 4. 修改并渲染安装配置

```bash
cp -n "$SRC/04-install-config.yaml" "$D/install-config.yaml"
chmod 600 "$D/install-config.yaml"
vi "$D/install-config.yaml"
```

逐项替换[安装模板](04-install-config.yaml)中的占位符，保留 YAML 缩进。文件中的字段编号对应[环境参数表](reference.md#2-环境参数表部署前填写)。

| 字段 | 填写内容 |
|---|---|
| cluster.clusterName、sshKeys | 与 W 一致的实际集群名、完整 SSH 公钥。不要把变量名写进 YAML |
| cluster.ntpServers | 已填 `172.27.194.6`，与 Global 使用同一时间源。确认业务网段可访问 UDP 123，新节点上线后复核同步状态 |
| credentialRef | 第 2 节 Secret 的实际名称，例如 prod01-hcs，命名空间 cpaas-system |
| provider.hcs | 镜像名称、规格 API 名、系统盘大小和磁盘类型 |
| provider.hcs.network、elb | VPC、安全组、主子网、VIP、两组转发地址 |
| controlPlane.hosts、computes[].hosts | 每个节点的唯一主机名和静态 IP，数量与副本数一致 |
| cluster.registrySecretRef | 共享仓库保持注释，专用仓库填写已建的 Secret |

```bash
ac config use-cluster global &&
ac adm alpha cluster manifests --dir "$D" --provider hcs &&
ls "$D/manifests"
```

核对渲染结果中的集群名、凭据引用、节点、网段、ELB 和磁盘。未通过时先改安装副本，不直接编辑 manifests。

## 5. 提交创建并跟踪

```bash
ac config use-cluster global &&
ac adm alpha cluster create --dir "$D" --provider hcs
```

命令返回后集群仍可能正在创建。用以下命令查看进度，避免重复提交。

```bash
ac adm alpha cluster status --cluster "$W"
ac adm alpha cluster wait-for install-complete --cluster "$W"
```

四阶段依次是 CAPI Cluster、KubeadmControlPlane、MachineDeployment、ClusterView。若中断，记录当前阶段和 `$D/logs/ac.log`，按[排障表](reference.md#9-排障)定位。

## 6. 验收并归档

```bash
ac config use-cluster global &&
ac -n cpaas-system get hcscluster "$W" -o jsonpath='{range .status.conditions[?(@.type=="ControlPlaneHAReady")]}{.status}{" "}{.reason}{"\n"}{end}'
ac config sync &&
ac config use-cluster "$W" &&
ac get nodes -o wide &&
ac get pods -A
ac config use-cluster global
```

默认 HA 应报告 True，所有计划节点 Ready，系统 Pod 无持续异常。确认控制台可访问业务集群。使用专用仓库时补做[仓库绑定验证](reference.md#步骤-8-验证)。

将整个安装目录备份到受控存储，确认含 install-config.yaml、manifests 和 logs。自动生成的加密密钥保存在 manifests 中。保留仍被集群引用的 Secret。

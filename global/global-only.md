# 本次部署仅创建 Global 集群

本次为单集群、非容灾部署。156.3.1.50 已由虚拟机占用，保留该虚拟机，新 ELB VIP 规划为 156.3.1.63。

使用 [02-global-only.yaml](02-global-only.yaml)，三个控制面节点同时承载平台组件，不创建独立 worker 和业务集群。使用 ACP 4.5.1 的 ac，安装命令属于 Technology Preview。

## 1. 先核对地址和资源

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

**ELB 地址分工**。控制面只需一个新 ELB，由 HCS Provider 创建。VIP 是访问入口，另外两组地址供混合负载均衡内部使用，四层和七层各两个。现有 `elb-Alauda` 未开启混合负载均衡，已使用 `156.3.1.41`，不要把该地址填入新配置。保留现有实例时确认仍有新建一个 ELB 的配额。

平台主地址为 156.3.1.63。172.27.245.168 已写入 global.platform.extraAddresses，仅声明额外入口。安装后按第 4 节绑定。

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

安装期间保持 kind 私网地址固定。按 [Global 前置条件](README.md#1-前置条件) 核对安装包、权限、主机自检和安全组。此配置需要 3 台 ECS（合计 48 核、96 GB）、1 个 ELB、默认 1 个控制面 server group、15 块 SSD 共 1260 GiB（含系统盘，不含 bootstrap），配额已确认满足（2026-12-23）。IMS 镜像已按截图确认：`alaudaos-4.5.1-x86`（SUSE，系统盘 100 GB），规格支持 x86-64-v2。确认预填 Pod、Service、Join 网段与现场路由无冲突。

## 2. 修改安装副本

登录 kind（内网 156.3.1.26 或 EIP 172.27.244.137），以 root 操作。假设项目放在 /root/ACP_HCS，首次安装用空目录。不要在仓库中写真实凭据。

```bash
umask 077
D=/root/global-install
mkdir -p "$D"
# 使用仓库中的 PoC 测试配置
cp -n /root/ACP_HCS/global/poc-install/install-config.yaml "$D/install-config.yaml"
chmod 600 "$D/install-config.yaml"
vi "$D/install-config.yaml"
```

[PoC 配置](poc-install/install-config.yaml) 已填测试 AK/SK、仓库账号、平台密码和公钥，`projectID`、`region`、`externalGlobalDomain` 也已填妥并实测确认（2026-12-23，见第 1 节参数表），可直接使用。其他环境请从 [空白凭据模板](02-global-only.yaml) 复制，在安装目录内替换以下字段中带尖括号的内容，保留单引号。值内的单引号写成两个单引号。

| 字段 | 填写内容 |
|---|---|
| global.registry | 仓库地址 host:port、用户名、密码，地址不带协议或路径 |
| global.platform.password | admin@cpaas.io 的密码，8–32 位，含字母、数字和 `!#$%&()*+=?@^_~-` 中的符号。默认使用平台自签证书 |
| cluster.sshKeys | SSH 公钥文件 .pub 的完整一行 |
| provider.hcs.credential | My Settings → Access Keys 取 AK/SK，Resource Spaces 取项目 ID。region API 名、外部根域名（不含协议）本次已确认为 `sa-fb-1` / `fincloud.com`，其他环境向管理员获取 |

## 3. 上传、渲染和创建

PoC 使用[仓库测试凭据](poc-install/mirror-registry-auth.txt)。解压 mirror-registry 后执行 `install -m 600 /root/ACP_HCS/global/poc-install/mirror-registry-auth.txt /root/mirror/mirror-registry-auth.txt`，跳过凭据模板复制和编辑。按[现场手册](../deploy.md)第 3、4 节解压、准备仓库并完成两次上传。手册第 3 节的命令变量本次设为 `PLATFORM=156.3.1.63`、`REG=156.3.1.26:443`、`USER_REG=alauda`、`REGION=sa-fb-1`、`DOMAIN=fincloud.com`，忽略 W。回到这里执行以下命令，重新设置 D，避免使用双集群目录。

```bash
D=/root/global-install
AC=/root/installer/res/amd64/ac
"$AC" adm alpha global manifests --dir "$D" --provider hcs
ls "$D/manifests"
```

核对渲染成功、控制面副本数为 3、机器池的三个主机名和 IP 与上表一致。配置未变时复用 manifests。若首次创建前修改了安装配置，提示复用时选 n 重新渲染。

```bash
"$AC" adm alpha global create --dir "$D" --provider hcs
```

## 4. 验收、绑定 EIP 和备份

等待安装的 8 个阶段完成。失败时查看安装目录 logs/ac.log，按[排障表](README.md#8-排障)处理。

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
"$AC" -n cpaas-system get pods
```

确认 3 台机器 Running、3 个节点 Ready、地址与上表一致、两个 provider（Cluster Bootstrap Provider、HCS Infrastructure Provider）已出现在 global 上、基础模块 Completed Healthy，管理员可登录控制台。将整个 /root/global-install 备份到受控加密存储，保留 manifests、output/kubeconfig 和日志。后续升级所需的镜像登记可单独按[镜像登记说明](../workload/README.md#步骤-2-为镜像登记-image-configmap)操作，无需创建业务集群。

## 5. Provider 和扩展插件由谁安装

本次部署**没有手动安装 Provider 的步骤**，各组件的安装时机如下（依据为官方 4.5 文档，链接见下）：

| 组件 | 何时安装 | 要手动做吗 |
|---|---|---|
| Cluster Bootstrap Provider + HCS Infrastructure Provider | `create` 阶段 2（ProvidersReady）自动装入 bootstrap 集群；阶段 8（Finalized）自动装入 `global` | **不用**。官方明确：在 HCS 上用 `ac` 安装的 `global` 已自带这两个 provider |
| Kube-OVN、认证等平台基础组件 | `create` 阶段 6（PlatformInstalled）由平台安装器自动安装 | 不用 |
| 其他扩展 Operator（Aligned 中的 Operator 包 + 全部 Agnostic 包） | 平台安装完成后，按需用 Violet 发布（`violet push`），再在控制台 **管理员 → Marketplace → Cluster Plugins** 安装 | **要，但属于安装后收尾**，不是安装前置。按 [deploy.md 第 8 节](../deploy.md#publish) 执行；本次只建 Global，按交付范围选装 |
| 业务集群所需 provider | 以后在本 `global` 上创建 HCS 业务集群时，两个 provider 已在，直接创建即可 | 不用。只有 global 不在 HCS 上、又要建 HCS 业务集群时，才需手动 `violet push` + Cluster Plugin 补装这两个 provider |

来源：
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/（bootstrap 集群自动安装 provider；安装后 global 自运行两个 provider）
- https://docs.alauda.io/container_platform/4.5/install/next_steps.html（创建业务集群前 provider 要求）
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/prerequisites.html#providers（HCS 上的 global 已自带两个 provider）

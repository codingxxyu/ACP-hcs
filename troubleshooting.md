# ACP 4.5.1 · HCS Global 部署排查记录

> **下次会话从这里开始**：先读「当前进度」，按第 1 节核实现场，只处理最新问题。本文是 PoC 记录，不是每次安装都要执行的步骤。

## 当前进度（2026-12-24）

**现场反馈：恢复安装后已继续向下推进，最终阶段和验收结果待后续记录。** 若再次中断，保留 `/root/global-install/`，先确认原 `create` 是否仍在运行，再按原目录恢复，不重复提交。

- **已核实**：首台 `global-control-plane-xtnz6` 使用 `16vCPUs_32GB_X86`、`az1.x86`、`SSD`，已 `ACTIVE`。第二台补做 `mark-control-plane` 后恢复 `control-plane` 角色，安装继续。
- **已处理的时差**：首台比 kind 落后 9 分 39 秒，手动校时后安装继续。现场已提供内网 NTP `172.27.194.6`，已写入 Global 和业务集群仓库配置；未改现场安装副本，已有节点的持续同步状态待验收。见[漏填 NTP 的处理](#ntp-recovery)。
- **保留现场**：原盘、配置池和现有 Machine 不因排障而删除。完整故障证据见第 4 节；本文不保存密码、AK/SK、Token 或 kubeconfig。
- 本记录依据当日现场截图及本地文件整理，未直连集群。时间以日志的 UTC（`Z`）为准，截图编号仅用于索引。

## 1. 接手时先读现场状态

本次只装三节点 Global，无独立 Worker、业务集群或容灾集群。`kind-node`（内网 `156.3.1.26`）是安装机，兼作长期镜像仓库 `156.3.1.26:443`。临时 bootstrap 集群与这台主机不是同一个生命周期。

在 **kind-node** 上执行下面的只读命令，不在本地 Mac 执行。明确指定临时 bootstrap 的 kubeconfig，避免查到其他集群。若文件不存在，先查安装器进度和日志，不要改用未知的默认上下文。命令不依赖 jq。

```bash
/root/installer/res/amd64/ac adm alpha global status
pgrep -f '[a]c adm alpha global create' || printf '未匹配到本机 create 进程\n'
grep -nE '^[[:space:]]*(availabilityZone|flavorName|imageName|diskType|type):' /root/global-install/install-config.yaml
```

`global status` 仅在 bootstrap 集群存在时可用；未匹配到进程不等于安装成功或失败。保留 `/root/global-install/`，安装日志见 `logs/ac.log` 和 `logs/cpaas-installer.log`。

```bash
(
  export KUBECONFIG=/var/cpaas/data/alauda.kubeconfig
  test -s "$KUBECONFIG" || { printf '未找到 bootstrap kubeconfig，停止查询\n'; exit 1; }
  k() { kubectl -n cpaas-system "$@"; }
  k get machines.cluster.x-k8s.io -l cluster.x-k8s.io/cluster-name=global -o wide
  k get hcsmachine -o custom-columns='NAME:.metadata.name,AZ:.spec.availabilityZone,FLAVOR:.spec.flavorName,IMAGE:.spec.imageName,SERVER:.spec.serverId,READY:.status.ready'
  T=$(k get kubeadmcontrolplane global-control-plane -o jsonpath='{.spec.machineTemplate.infrastructureRef.name}')
  if [ -n "$T" ]; then
    k get hcsmachinetemplate "$T" -o custom-columns='TEMPLATE:.metadata.name,AZ:.spec.template.spec.availabilityZone,FLAVOR:.spec.template.spec.flavorName,POOL:.spec.template.spec.configPoolRef.name'
  fi
  k get hcsmachineconfigpool global-control-plane -o jsonpath='{.status}' | python3 -m json.tool
  k logs deploy/cluster-api-provider-hcs-manager --all-containers=true --since=15m | grep -Ei 'CloudServerCreateFailed|flavor .*not found|persistent disk|volume type|failed to create cloud server' | tail -20
)
```

核对 **安装副本 → KubeadmControlPlane 实际引用的模板 → 当前 HCSMachine** 三处是否一致。机器名可能已经改变，不要固定查旧后缀。再对照配置池的 `usedConfigs`、`persistentDiskStatus`、HCS 控制台的 ECS/EVS 和创建任务。**没有 `volumeID` 或 `ProviderID` 只表示对象未记录 ID，不能证明云上没有资源。** 如果错误变了，先记录新报错，不重复处理旧问题。

## 2. 已核实的规格与 AZ，以及换环境时的查法

截图 38：项目 `flavors` 响应中，同一条记录的 `name`、`id`、`display_name` 都是 `16vCPUs_32GB_X86`，`vcpus: "16"`、`ram: 32768`、`availability_zones: ["az1.x86"]`、`OS-FLV-DISABLED:disabled: false`。架构 `x86_64`，厂商 Intel。这里取 `name`，不假定其他规格的三个字段也相同。

目标字段（仅列 `provider.hcs` 下的两项，非完整安装配置）：

```yaml
flavorName: 16vCPUs_32GB_X86
availabilityZone: az1.x86
```

该规格还标有 `ecs:performancetype=dpdk`、`hw:hugepage_policy=strict`、`hw:mem_page_size=1048576`、`hw:numa_nodes=1`（截图 38）。这些是调度排查线索，不能仅凭规格属性认定大页不足。

### 换环境或 Provider 仍查不到新规格时复核

控制台 `https://console.fincloud.com`，资源空间 `sa-fb-1_UOB-AI-Coding`，企业项目 `UOB-AI-Coding`，Region `sa-fb-1`。确认浏览器与 Provider 对应同一资源空间；控制台用户与安装 AK/SK 的可见范围可能不同。

1. **先找实例的规格 ID。** 打开已有 ECS `workloadcluster-master03`（仅作对照，不是正在装的 Global 节点），F12 → Network → Fetch/XHR，刷新。按实例 ID `01005b21-5a44-4a0b-a554-d1110d3164a9` 或 `servers` 筛选请求。在 Preview/Response 找到该实例，记录 `flavor.id`、`flavor.name`（如有）及 `OS-EXT-AZ:availability_zone` 或 `availability_zone`。如接口只返回 ID，不从显示名推算。
2. **再查当前可选规格。** 打开申请 ECS 页面，选目标 X86 可用区和目标镜像，不提交订单。Network 按 `flavor` 筛选，查看规格列表的 Response。用上一步的 ID 匹配记录，核对 `name`、`vcpus`、`ram`（若单位为 MiB，32 GiB = 32768 MiB）和目标 AZ 可用性。旧实例的规格可能已下架；16 核 32 GB 不一定只有一种规格。
3. **核对 AZ 映射。** 在 Network 找 `availability`、`zones` 等请求，查 `X86_AZ` 对应的 API `zoneName`，与 EVS 的 `az1.x86` 对照。Network 过滤框用于找请求；查响应内容用打开的 Response 内 `Ctrl+F` 或 Network 搜索。若只得到门户展示字段，保留为待核实，不猜映射。
4. **核对镜像。** 在 IMS 私有镜像列表查 `alaudaos-4.5.1-x86` 的 `name`、可用状态、架构、启动方式和最小系统盘。用原始镜像发布信息核对版本。对照 ECS 使用的是另一张镜像 `kubeos-202610100215-x86`，不能照抄。

**判定**：若 HCSMachine 已用新值，Provider 仍对新名称报 `not found`，核对 Provider 与门户的项目、账号权限、规格列表接口和 AZ 过滤条件。若计算与存储返回不同 AZ 标识且找不到映射，将两份脱敏响应交给产研确认，不来回切 AZ。

只记录必要字段，不保存完整 HAR、请求头、Cookie、密码、AK/SK、Token 或 kubeconfig。不要将安装配置全文粘贴到会话。此前有明文凭据出现在终端和截图中，需由凭据负责人安排轮换，并确认安装器和现有集群 Secret 的依赖。

## 3. 仓库、现场和证据对照

| 项目 | 仓库或规划值 | 现场证据与结论 |
|---|---|---|
| 可用区 | `az1.x86` | `X86_AZ` 是控制台显示名。仓库、现场配置、模板和 `xtnz6` 已一致。 |
| 时间同步 | `cluster.ntpServers: ["172.27.194.6"]` | 本次初装时为 `[]`，后补到仓库。kind 单独同步；已有节点需另行核实时间源，不能仅靠编辑安装 YAML 校时。 |
| ECS 规格 | `16vCPUs_32GB_X86` | 旧值 `s2.16u32g.cce.x86` 报 `not found`。仓库、现场配置、模板及 `xtnz6` 现均为新值。 |
| EVS | `rootDisk.type: SSD`、`diskType: SSD` | `types` 响应明确有 `name: SSD`，AZ 列表含 `az1.x86`。先保留 SSD。`Thin` 是分配策略，`VBD/SCSI` 是磁盘模式，均不是卷类型名。 |
| 镜像 | `alaudaos-4.5.1-x86` | 在创建页可见，尚未验证引导。4.5.1 版本基线：Kubernetes `v1.36.4-acp.4`、containerd `2.2.10-9`、etcd `v3.6.13-acp.6`。 |
| 网络 | `vpc-uob-ai-coding` / `subnet-ee80` / `default` | 首次排查时 `VpcReady`、`SubnetReady`、`ClusterSecurityGroupReady`、`LoadBalancerReady` 均为 True，不代表 API Server 已可达。 |
| 资源与入口 | 节点 `156.3.1.60–62`，VIP `.63`，L4 `.64–65`，L7 `.66–67` | 规划每台 16 核 32 GB、5 块 SSD，共 15 块 1260 GiB。外部 EIP `172.27.245.168` 仅在内网验收后安排切换。 |

仓库源文件是 [global/02-install-config.yaml](global/02-install-config.yaml)，现场安装副本是 `/root/global-install/install-config.yaml`。**不要用仓库文件覆盖现场副本。** 现场验证通过后再回填非敏感参数，并同步 [Global 现场手册第 2 节](global/README.md#2-现场复核)。

## 4. 已发生的故障和操作（历史记录，不要照抄重做）

| 2026-12-24 UTC | 证据 | 处理与结果 |
|---|---|---|
| 03:10 起 | 第 4/8 阶段 `0 of 3 machines running`，旧 Machine `global-control-plane-g8h5p`。`nodeRef not set`、`ControlPlaneHAPending` 等待 ECS ID，`clustercache` 访问 VIP 6443 超时。 | 当时首台控制面未就绪，不能仅凭超时判定 ELB 或防火墙故障。先查 HCS Provider。 |
| 03:10:58，04:09:20 仍报错 | `failed to reconcile persistent disks: volume type "SSD" not available in AZ "X86_AZ" (extra_specs missing AZ)` | F12 → 创建云硬盘 → `types` → `volume_types`，SSD 的 `HW:availability_zone` 和 `RESKEY:availability_zones` 都含 `az1.x86`，不含 `X86_AZ`。不是没有 AZ 字段。`business_type_X86_01` 的 `HW:availability_zone` 也是 `az1.x86`。未更换卷类型。 |
| 05:09 前后 | 旧 Machine 被替换，新 Machine `global-control-plane-xtnz6` 的 `spec.availabilityZone` 为 `az1.x86`。 | 池中 `global-cp-0` 仍保留 03:10:58 的 slot 0 旧错，`usedConfigs` 已指向新 Machine。换 Machine 不会自动清除池状态。 |
| 05:11:52 | `persistent disk slot 0 already has status phase="Error" without volumeID; refusing to submit create` | 当时已执行池备份命令，路径 `/root/global-install/hcsmachineconfigpool-before-status-reset.yaml`。随后人工移除当时唯一的旧 Error 记录，回读 `[]`。这不是标准重试步骤，截图未证明云上无残留。 |
| 05:13:48 | 新错误 `flavor s2.16u32g.cce.x86 not found`，退避 2 分钟。 | 已推进至创建 ECS 的规格查找。未见改规格后的结果，也未确认持久盘是否已创建。 |
| 随后（截图 38） | ECS 创建页 Network → `flavors` 返回 `16vCPUs_32GB_X86`，AZ 列表仅含 `az1.x86`。 | 与 EVS 的 SSD 可用区交叉核实。仅查接口，未据此变更集群。 |
| 截图 39–41 | 池中 slot 0 的状态时间为 05:13:34，已记有 `volumeID` 和 `Available`。现场配置及模板已用新规格，`xtnz6` 仍用旧规格。 | 不再适用无 `volumeID` 时的处理。尚无证据显示旧 Machine 已更新或成功创建 ECS。 |
| 截图 42–43 | 对 `xtnz6` 的 JSON Patch 带 `--dry-run=server`，返回 `16vCPUs_32GB_X86 az1.x86`，Machine 仍在 Provisioning。 | 仅验证 API 接受此变更。 |
| 截图 44 | 正式 JSON Patch 检查 `resourceVersion`、AZ 和旧规格后，仅替换 `xtnz6` 的 `spec.flavorName`。 | 返回 `patched`，GET 回读确认新规格已写入，未更换 Machine。 |
| 06:28:17（截图 45） | HCS Provider 查询 ECS `/jobs/2c9b3484a11a396d01a2a6b2d03e74aa`，HTTP 200，INFO 提示仍在等待。 | HTTP 200 只表示查询成功，后续以实际机器状态为准。 |
| 06:29:32–06:38:38（截图 46–47） | `xtnz6` 从 `Provisioning` 转为 `Provisioned`；06:32:43 安装器报 1/3 Running；06:38:38 唯一列出的 HCSMachine 为 `ACTIVE / Ready=true`。 | 首台已通过规格查找并置备。尚无第二台失败的直接证据。 |
| 截图 48 | KCP `ControlPlaneUnhealthy`：旧 `nodeRef not set` 最后出现于 12 分钟前。较新告警 10 分钟内 33 次，最后一次距截图 2m47s：`EtcdMemberHealthy condition is unknown`，`global-cp-0: failed to get etcd status: context deadline exceeded`。 | KCP 预检曾因查询 etcd 超时未通过。`Ready Replicas: 0`、`Up To Date Replicas: 1`，需区分首台本机 etcd 异常与远程检查链路问题。 |
| 截图 49–50 | `global-cp-0` 上 etcd、API Server、controller-manager、scheduler 均 Running，2379、2380、6443、10250 在监听。`etcdctl endpoint status` 经 `127.0.0.1:2379` 返回 Leader=true，Raft index 和 applied index 同为 3171，ERRORS 为空。 | 本机状态查询通过。`crictl` 默认端点弃用警告未阻止查询。 |
| 06:38:25（截图 51） | etcd 拒绝来自 `127.0.0.1`、SNI 为 `etcd-global-cp-0` 的 TLS 连接：`current time 2026-12-24T06:38:25Z is before 2026-12-24T06:42:59Z`。 | 距该证书开始生效还有 274 秒，不是证书过期。另有其他源地址的 TCP reset，不能据此认定 ELB 故障。 |
| 截图 52–53 | `kind-node`：06:53:28 UTC；`global-cp-0`：14:43:01、14:44:01 CST（若为 UTC+8，则为 06:43:01、06:44:01 UTC）。 | 两组读数相差 10m27s 或 9m27s，不能当作精确时差。首台已越过旧证书的生效时间，需确认最新预检是否仍失败。 |
| 截图 54 | SSH 同次采样：kind 06:56:31 → 首台 06:46:52 → kind 06:56:31，均为 UTC。 | 首台比 kind 落后约 579 秒。 |
| 现场反馈（校时后） | 从 kind 经 SSH 将 `global-cp-0` 的系统时间调至 kind 的当前时间，命令见第 5 节。 | 安装开始继续推进。尚未确认已达到 3/3 或已配置持续同步。 |
| 07:12:18（截图 55） | `global-control-plane-62j77`：`CloudServerCreateFailed` → `Common.0021` → `Ecs.0204` → `FSOPS.NOVA.NoValidHost`。 | HCS 报 `No valid host was found. Retry hosts do not meet the requirements`，Provider 退避 2 分钟。具体失败原因待查。 |
| 截图 56 | `xtnz6` 为 Running / ACTIVE，成功实例 UUID `408664c6-c186-4590-bfdb-8e0e6065f389`。`62j77` 对象年龄 13 分钟，仍为 Provisioning，规格和 AZ 与首台一致。 | 对比成功和失败任务的实际放置条件。失败任务已有 UUID，不能把 `serverId=<none>` 当成从未创建过或已清理的证明。 |
| 截图 57–58 | 释放部分资源后复查，原 `ac adm alpha global create` 进程仍在（当时 PID 213443，`pts/0`）。`global status` 显示 `[4/8] MachinesProvisioned Pending`，1/3 Running，`62j77` 仍在 Provisioning。 | `If it is no longer running` 是条件提示，不是进程退出通知。保留原终端。 |
| 07:34:25（截图 59） | 距 07:12:18 已 22 分 07 秒。`reconcileID` 不同，`NoValidHost` 的子任务 ID 和实例 UUID 未变，仍报 `requeueAfter: 2m0s`。 | 当前证据指向旧失败结果再次被报告，未确认释放资源后发起过新建请求。仅凭重复的 ID 无法确认重提逻辑。 |
| 现场反馈、截图 62 | 现场确认本次 `NoValidHost` 是 HCS 配额不足，问题已解决。kind 07:56:14 UTC，SSH 到 `.61` 返回 07:46:35 UTC，返回后 kind 仍为 07:56:14 UTC。 | 第二台也慢 579 秒，待复核校时结果。未证实 Provider 有重试缺陷。 |
| 截图 63 | 两台 Machine 均为 `Running`，两台 HCSMachine 都是 `ACTIVE / Ready=true`。第二台对应 `global-cp-1`，当前列表没有第三台对象。 | 下一步看 KCP 是否仍期望 3 个副本、是否有新的扩容预检告警，并复核时差。暂无第三台 ECS 调度失败的证据。 |
| 08:10:11 UTC（截图 64–65） | kind、`global-cp-0`、`global-cp-1` 的 UTC 一致。`xqsqb` 的 API Server、Controller Manager、Scheduler、etcd 四项 Pod 健康检查同报 `Error, Missing Node`，最近一次距截图 4m29s。 | KCP 检查时未找到对应 Node，不代表四个容器都已退出。核对当前节点身份、KCP 状态及安装器进程。 |
| 截图 66–69 | `global-cp-0` 的 `admin.conf` 查到 `.60`、`.61` 两个 Node，只有首台显示 `control-plane`。两个 etcd Pod 均 1/1 Running；`.61` 的 etcd、apiserver、scheduler 和 controller-manager 容器均 Running。安装器仍报第 4/8 阶段 2/3。 | 不等于 Node 不存在。优先查 `.61` 的 `control-plane-join` 是否走到 `mark-control-plane`，核对 KCP 当前状态；未确认缺标签的具体原因。 |
| 截图 70 | `.61` 的 `kubeadm join` 报 `error executing phase control-plane-join/mark-control-plane: error applying control-plane label and taints: nodes "global-cp-1" not found`。此前 `pause:3.10.2` 拉取提示 `no basic auth credentials`，级别是 WARNING。 | 标记时节点未找到，之后 Global API 已有同名 Node。不能认定由时差或镜像认证直接导致。 |
| 截图 71 | etcd `member list` 显示 `global-cp-0`、`global-cp-1` 两个成员，均为 `started`、`IS LEARNER=false`，客户端地址分别指向 `.60:2379`、`.61:2379`。 | 第二台已是正式 etcd 投票成员，不要 reset、删成员或重建。下一步仅核对并补做失败的标记阶段。 |
| 截图 72 | 实际配置文件为 `/run/kubeadm/kubeadm-join-config.yaml`，并非先前假设的 `kubeadm-join-control-plane.yaml`。检查脚本因此停止，未执行补标记。 | 使用该实际路径补做 `mark-control-plane`；不要打印配置全文。 |
| 截图 73 | 现场反馈后续创建已继续；`global-cp-1` 的 ROLES 已为 `control-plane`。`--show-labels` 输出有换行和截断。 | 角色恢复已确认；不据此补删其他标签。 |
| 截图 74 | 所有已列 AppRelease 为 `Synced / Ready`，但 `prdb base` 为 NotFound。 | 按官方验收，ProductBase 应记录平台镜像源。先查安装器当前阶段和日志，不手工补对象。 |
| 截图 75 及现场反馈 | 最后可见进度为 07:55:22 UTC 的第 4 阶段 2/3 Running；随后现场确认恢复安装后继续向下推进。 | 最终阶段待验收；保留原安装目录，后续继续更新本记录。 |

**不再重复的路径**：控制台密码换 IAM Token 曾报 401，个人设置显示「控制台访问」，原因未证实；单盘详情路径报 `APIGW.0101`，手写 AK/SK 签名查 `types` 报 `APIGW.0301`。这些是临时查询失败，不等价于 Provider 的认证失败。不要反复试密码、关闭 TLS 校验或沿用手写签名脚本。控制台 Network 已成功取得卷类型数据。

## 5. 下一步决策和维护方式

### 2/3 Running：第二台 mark-control-plane 失败

**截图 70 后的优先检查（只读）**：在 `global-cp-0` 上看两个成员是否均已启动、是否仍为 learner、能否查询两端状态。不要仅看容器 Running。

```bash
(
  ETCD=$(sudo crictl ps -q --name '^etcd$' | head -n 1)
  test -n "$ETCD" || exit 1
  e() { sudo crictl exec "$ETCD" etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt --key=/etc/kubernetes/pki/etcd/healthcheck-client.key --command-timeout=5s "$@"; }
  e member list -w table
  e endpoint status --cluster -w table
)
```

在 `kind-node` 查 `.61` 的原始配置路径和本机 `kubeadm` 帮助。只看路径，不要打印引导凭据。

```bash
ssh -i /root/.ssh/id_rsa boot@156.3.1.61 'sudo find /run/kubeadm /etc/kubernetes -iname "*join*" 2>/dev/null; sudo kubeadm join phase control-plane-join mark-control-plane --help | grep -E -- "--config|--control-plane|--node-name|--dry-run"'
```

若有成员缺失、仍是 learner 或端点超时，先查 etcd，不要强行标记角色。若成员、Node 身份和控制面组件都正常，再评估仅恢复失败阶段及后续步骤，核对引导完成状态。当前尚未确认该 ACP 构建的恢复方式。

**待现场执行的定向恢复**：本现场实际路径已由截图 72 确认为 `/run/kubeadm/kubeadm-join-config.yaml`；换环境仍需先确认文件名。Kubernetes [kubeadm join phase](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-join-phase/) 支持单独执行 `control-plane-join/mark-control-plane`。只补标记及等待控制面启动，不重复下载证书、加入 etcd 或完整 join。

```bash
ssh -i /root/.ssh/id_rsa boot@156.3.1.61 '
  C=/run/kubeadm/kubeadm-join-config.yaml
  if ! sudo test -s "$C"; then
    echo "未找到 $C，请发送 sudo ls -l /run/kubeadm/ 的结果"
    exit 1
  fi
  sudo kubeadm join phase control-plane-join mark-control-plane --config "$C" &&
  sudo kubeadm join phase wait-control-plane
'
```

成功后从 kind 用首台 `admin.conf` 复核第二台 ROLES，并观察 KCP 是否创建第三台。若命令失败，保留完整错误，不 reset、不手工补标签。

**核对标签**：角色已恢复但怀疑缺标签时，按 key 精确读取，避免被终端换行误导。

```bash
ssh -i /root/.ssh/id_rsa boot@156.3.1.60 'sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o go-template='"'"'{{range .items}}{{ .metadata.name }}{{"\n  control-plane="}}{{index .metadata.labels "node-role.kubernetes.io/control-plane"}}{{"\n  exclude-from-external-load-balancers="}}{{index .metadata.labels "node.kubernetes.io/exclude-from-external-load-balancers"}}{{"\n  kube-ovn-role="}}{{index .metadata.labels "kube-ovn/role"}}{{"\n  taints="}}{{range .spec.taints}}{{.key}}:{{.effect}} {{end}}{{"\n"}}{{end}}'"'"''
```

若某键为空或显示 `<no value>`，再对照 Provider 和 kubeadm 的最新日志，不凭 `--show-labels` 换行截图直接补标签。

**产品语义与处置**：HCS Provider 管理 ECS 和控制面 ELB；kubeadm 的 `mark-control-plane` 负责控制面角色、排除外部负载均衡标签及控制面污点。KCP 在角色恢复后继续扩容，说明当前扩容门槛不是 exclude 标签。公开资料没有证据表明 HCS Provider 用该标签维护 API ELB 后端；不要到 HCS 手改后端。

若 exclude 标签确实缺失：当前安装通常不受影响；未来标准云 CCM 或 MetalLB 可能把该控制面节点纳入 Service LoadBalancer 候选，产生不希望的控制面流量。上游 kubeadm 在同一 Node Patch 写入 role 与 exclude 标签，正常成功路径不会只补一个。优先重复一次官方 `mark-control-plane` 阶段来对齐标准状态，它是合并补丁，不重建 ECS、不动 etcd；不要重跑完整 join。只有该阶段无法执行时才精确手补 exclude 空值，不用 `--all`。

参考：[kubeadm MarkControlPlane 源码](https://github.com/kubernetes/kubernetes/blob/release-1.36/cmd/kubeadm/app/phases/markcontrolplane/markcontrolplane.go#L30-L66)、[ACP 4.5 HCS 渲染对象](https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html)。这是按上游阶段语义的现场恢复，不声称是 ACP 针对此故障发布的标准 workaround。

截图 66–69 显示第二台已注册但无控制面角色。以下在 kind 上运行。先确认带控制面标签的 Node 列表，再查 `.61` 的引导过程；若日志文件缺失，改查 `sudo journalctl -u cloud-final -b --no-pager`。引导日志可能含凭据，只分享脱敏后的错误片段。

```bash
ssh -i /root/.ssh/id_rsa boot@156.3.1.60 'sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -l node-role.kubernetes.io/control-plane -o name'
ssh -i /root/.ssh/id_rsa boot@156.3.1.61 'sudo cloud-init status --long; sudo grep -Ei "mark-control-plane|control-plane-join|joined the cluster|error execution phase|x509|failed to|timed out|deadline exceeded|learner" /var/log/cloud-init-output.log | tail -30'
```

若 `.61` 缺标签，KCP 可能在按控制面角色筛选时漏掉它；若引导中途失败，先查失败阶段与 etcd 成员状态。不要仅添加标签绕过检查，也不要直接 reset 或重跑 join。

遇到 `Missing Node`，在 kind-node 上先查 bootstrap 管理的 Machine，再经首台的 `admin.conf` 查实际 Global 节点。若首台没有 `kubectl` 或 `admin.conf`，这是查询条件不满足，不能判定节点丢失。不要输出 kubeconfig 内容。

```bash
kubectl --kubeconfig=/var/cpaas/data/alauda.kubeconfig -n cpaas-system get machines.cluster.x-k8s.io -o custom-columns='MACHINE:.metadata.name,NODE:.status.nodeRef.name,UID:.status.nodeRef.uid,PHASE:.status.phase'
ssh -i /root/.ssh/id_rsa boot@156.3.1.60 'sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf --request-timeout=10s get nodes -o custom-columns=NODE:.metadata.name,UID:.metadata.uid,PROVIDER:.spec.providerID'
```

若 Global API 查询成功但缺 `global-cp-1`，查 `.61` 的 `sudo journalctl -u kubelet --since "15 min ago" --no-pager | tail -60`；若同名但 UID 不同，说明引用和实际对象不同，先保留现场。若名称与 UID 一致且仍未扩容，查 KCP 最新条件，勿把历史事件当作当前故障。以下只读检查保留原安装终端。

```bash
(
  export KUBECONFIG=/var/cpaas/data/alauda.kubeconfig
  test -s "$KUBECONFIG" || exit 1
  pgrep -af '[a]c adm alpha global create' || printf '未匹配到 create 进程，核对安装日志\n'
  kubectl -n cpaas-system get kubeadmcontrolplane global-control-plane
  kubectl -n cpaas-system describe kubeadmcontrolplane global-control-plane | sed -n '/^Status:/,$p'
)
date -u
for ip in 156.3.1.60 156.3.1.61; do
  ssh -o ConnectTimeout=5 -i /root/.ssh/id_rsa boot@"$ip" 'hostname; date -u'
done
date -u
```

若 KCP 期望 3 台且预检持续失败，按新告警定位；只有出现新的证书时间错误且确认时差才考虑校时。若 KCP 期望仅 2 台或出现对象创建失败，先核对渲染配置及控制器事件，不手工扩副本。若第三台对象已出现，再看新对象的 Provider 日志。前两台可能已组成双成员 etcd，不要重启或删除其中一台。

### 新控制面 ECS：NoValidHost（本次配额问题已解决，复发时参考）

规格和 AZ 已核对一致。先在 kind 上查当前机器名与配置池、HA 策略，不按创建顺序猜测主机名。若策略字段为空，核对 HCS 实际云服务器组，不能按强反亲和处理。

```bash
kubectl -n cpaas-system get hcsmachineconfigpool global-control-plane -o jsonpath='{range .status.usedConfigs[*]}{.machineRef}{" => "}{.hostname}{"\n"}{end}'
kubectl -n cpaas-system get hcscluster global -o jsonpath='{.spec.controlPlaneHA}{"\n"}'
```

在 kind 上对照 `62j77` 的 ECS 请求时间和路径（只读，去除查询参数）。日志只显示 `subjob failed job_id` 时，不要把它当成 `/jobs/` 后的父任务 ID。

```bash
kubectl -n cpaas-system logs deploy/cluster-api-provider-hcs-manager --since=40m | awk '/global-control-plane-62j77/ && /request:/ {for(i=1;i<=NF;i++) if($i ~ /^https:\/\/ecs\./){sub(/\?.*/, "", $i); print $1, $i}}' | tail -30
```

用 HCS 任务中心交叉确认释放资源后是否新增创建任务。若只查同一已失败任务且没有新任务，保留现场，请 ACP 产研核对失败任务重提逻辑；若新创建任务也失败，再按新任务错误找 HCS 排查。日志无输出或只有路径不能证明是否提交过创建请求。

向 HCS 管理员提供以下信息（重试可能产生新 ID）：

- 2026-12-24 07:12:18 UTC（北京时间 15:12:18），资源空间 `sa-fb-1_UOB-AI-Coding`。
- 失败子任务 ID：`2c9b3483a11a375c01a2a6d67adc7247`；失败实例 UUID：`3c846f3d-d061-4603-b710-196586bd0e97`。
- 请查 Nova Scheduler 的候选主机过滤原因，以及 Compute 是否先构建失败再重调度。若沿用首台规格，核对 `az1.x86` 内单个 NUMA 节点的可用 CPU 与大页、主机聚合、计算服务状态及实际云服务器组策略。租户剩余配额不等于宿主机可调度容量。

已恢复则继续观察当前阶段，不重复提交。若需换规格或调整放置策略，先评估对首台及已创建 EVS 的影响。

<a id="ntp-recovery"></a>
### 漏填 NTP：首台已校时，后续节点先检查

**创建前**：本项目 `cluster.ntpServers` 已填 `172.27.194.6`，确认节点网段可访问该地址的 UDP 123。此字段用于新节点，安装机 kind 单独同步。使用 chrony 的节点可用 `chronyc -n sources -v` 核对当前选中的时间源（`^*`）。

**漏填时**：先检查 kind 和新节点，时间准确且已持续同步就不需要手动调时。若节点落后、etcd 有 `x509 ... is before ...`，优先恢复可信 NTP。

```bash
hostname; date -u '+%F %T UTC'; timedatectl status
if command -v chronyc >/dev/null; then chronyc tracking; chronyc sources -v; fi
```

**临时处理（本次 PoC 已执行）**：只有在暂时无法使用 NTP、已对照可信源确认 kind 时间准确、目标节点确实落后且允许跳时的情况下，才从 kind 单次校时。先核实目标 IP；不要批量执行、向后拨时或在正常运行的集群照搬。

在 kind 比较两机 UTC，校时后用同一条命令复核：

```bash
date -u; ssh -i /root/.ssh/id_rsa boot@156.3.1.60 'date -u'; date -u
```

本次在 kind 执行的命令（双引号使 `$(date +%s)` 在 kind 上求值，修改的是远端 VM 的系统时间）：

```bash
ssh -i /root/.ssh/id_rsa boot@156.3.1.60 "sudo date -u -s @$(date +%s)"
```

第二台（截图 62）若仍慢且满足上述条件，从 kind 单独执行并复核，勿重复校准首台：

```bash
ssh -i /root/.ssh/id_rsa boot@156.3.1.61 "sudo date -u -s @$(date +%s)"
date -u; ssh -i /root/.ssh/id_rsa boot@156.3.1.61 'date -u'; date -u
```

这不是 Kubernetes 专用时钟，也不会配置 NTP。复核 KCP 最新事件及 Machine 数量，后续按现场运维流程为所有节点落实持续同步，不要为补填 NTP 重跑 `create`。

### 如仍卡在 1/3

在 `global-cp-0` 查看最近的证书错误，按日志内时间判断是否仍在发生：

```bash
ETCD=$(sudo crictl ps -q --name '^etcd$' | head -n 1)
if [ -n "$ETCD" ]; then
  sudo crictl logs --tail=300 "$ETCD" 2>&1 | grep -Ei 'x509|failed to verify certificate' | tail -5
fi
```

若已过 06:42:59 UTC 且错误消失、扩容恢复，则该次拒绝是历史事件。若新的 `is before` 时间也随重试后移，重点核对签发端与节点时钟、证书更新及现场 NTP。若两机时间一致但一直报错，继续核对实际证书链及签发来源。不要凭这条历史日志手工设置系统时间。

**再查 KCP。** 在 kind-node 查临时 bootstrap，`get nodes` 默认看到的是 bootstrap 节点，不能据此判断 Global 节点是否注册。

```bash
(
  export KUBECONFIG=/var/cpaas/data/alauda.kubeconfig
  test -s "$KUBECONFIG" || exit 1
  kubectl -n cpaas-system get machines.cluster.x-k8s.io,hcsmachines.infrastructure.cluster.x-k8s.io -o wide
  kubectl -n cpaas-system describe kubeadmcontrolplane global-control-plane | sed -n '/^Status:/,$p'
  nc -vz -w 5 156.3.1.63 6443
)
```

**若仍只有一台且 `EtcdMemberHealthy` 持续超时**：先确认首台实际 IP（规划 `156.3.1.60`），用对应私钥以 `boot` 登录该节点，不要在 kind-node 上检查本机 etcd。以下本机检查在截图 49–50 已通过，仅在需要复查时执行。

```bash
sudo crictl ps -a --name etcd
sudo ss -lntp | grep -E ':(2379|2380|6443|10250) '
ETCD=$(sudo crictl ps -q --name '^etcd$' | head -n 1)
if [ -n "$ETCD" ]; then
  sudo crictl exec "$ETCD" etcdctl --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
    --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
    --command-timeout=5s endpoint status -w table
fi
```

- **容器退出或重启**：用 `sudo crictl logs --tail=80 <最近的容器ID>` 看首条实际错误。本机查状态也超时时，检查 etcd 日志、挂载和 I/O。若报工具或证书文件不存在，先核对运行时、静态 Pod 清单和证书路径，不代表 etcd 故障。
- **本机能返回状态且有 leader、无报错**：查 bootstrap 上 KCP 控制器同一时段日志，核对 Global API 访问及 API Server 到 kubelet 的转发路径。TCP 6443 可达不代表整个链路健康。不要凭超时直接放开 2379 或重置 etcd。
- **有第二个 Machine 但没有对应 HCSMachine**：查新 Machine 的 `infrastructureRef` 及 KCP 事件，不要手工补建对象。若第二台 HCSMachine 已出现但未就绪，再查对应名称的 Provider 日志及池分配，不要只筛 `xtnz6`。
- [ACP 4.5 安装阶段说明](https://docs.alauda.io/container_platform/4.5/install/alauda_os/troubleshooting.html)：第 4 阶段需要所有计划机器 Running。第 5 阶段 `readyReplicas: 0` 可能是等待第 6 阶段安装网络插件，不能单独用它解释第 4 阶段只有 1 台机器。

- **模板已更新**：不要再用 `--reuse-manifests=false` 尝试刷新已有 Machine。该选项替换整个 manifests 目录，不保证更新已实例化对象。见 [ACP 4.5 安装参考](https://docs.alauda.io/container_platform/4.5/install/alauda_os/reference.html#render-manifests)。
- **如何确认生效**：另开终端执行第 1 节，检查模板与 Machine 的 `flavorName`。若模板不可变、出现字段冲突，或模板已新而 Machine 仍旧，停止重复操作，保留日志请产研确认安装中途处理方式。上次池里仍有 2 个空闲配置，不能假设重建一定沿用原盘。[运行中集群的规格变更流程](https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/huawei-cloud-stack.html#changing-machine-infrastructure)不能直接当作首台机器未就绪时的恢复流程。若两者均为新值，按最新 Provider 日志判断。
- **若已有 `volumeID` 或云上已有盘**：保留 `persistentDiskStatus`、`usedConfigs` 以及云盘。不要按数组下标清状态、删除配置池、移除 finalizer 或用 `destroy` 排障。即使只有 Error 也先核对云端创建任务，防止重复建盘或丢失绑定。
- **若 ECS 已创建**：记录 ECS 状态、Machine 的 `providerID` 和 `nodeRef`。若仍卡住，再查节点引导、镜像仓库、ELB 后端及安装机到 `156.3.1.63:6443` 的连通性。第 5 阶段暂时 `readyReplicas: 0` 与第 4 阶段创建 ECS 失败不同。
- **若安装器已退出**：保存报错及其提示的继续命令，确认是否需要复用现有 manifests。按 [现场手册](global/README.md#7-监控-8-个阶段) 和 [Global 排障参考](global/reference.md#8-排障) 从原安装目录继续。不要用重跑 `create` 更新已投入运行的集群。

每轮先更新文首「当前卡点」，再在下面追加一条记录。只有验证成功的参数才回填正式手册。新会话可直接说：**先读根目录 `troubleshooting.md`，从当前进度继续，先核对现场，不重复历史操作。**

```text
时间（含时区） / 安装阶段 / 当前 Machine：
新证据（脱敏）及首条有效错误：
实际执行的操作、变更前后值、备份位置：
结果（云端资源 / Provider / 安装器）及未证实项：
下一步、停止条件、是否已同步仓库：
```

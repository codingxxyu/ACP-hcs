# 环境参数规划表

交付时只填这一张表。表中每一行对应仓库 YAML 中的一个占位符、一个有默认值的字段，或命令中的一个参数；YAML 文件头的「使用前必改」清单和字段注释用「行名」（如 `NET-04`）指向这里。

- 「对应位置」中 `G:` 指 [global/install-config.yaml](../global/install-config.yaml)，`W:` 指 [workload/install-config.yaml](../workload/install-config.yaml)，其他文件写出路径。
- 「必改」行必须填写；「按需」行有默认值或可选，不填即用默认值或不启用。
- 本表含密码和 AK/SK。填好的表不要提交到仓库，按项目要求另行保存；仓库中只保留空表。
- 获取方式、约束见 [01-prerequisites.md](01-prerequisites.md)；字段含义见各 YAML 的行注释和 [global/README.md](../global/README.md#install-configyaml-改值说明)、[workload/README.md](../workload/README.md#install-configyaml-改值说明) 的改值表。

## 执行环境

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| EXE-01 | `<extract-dir>` | bootstrap 节点上 Core Package 解压出的 `installer/` 目录（必改） | `/root/installer` 等 | global 所有 `<extract-dir>/res/<arch>/ac` 命令 | |
| EXE-02 | `<arch>` | bootstrap 节点架构（必改） | `amd64` 或 `arm64` | 同上 | |
| EXE-03 | global `<install-dir>` | bootstrap 节点上的 global 安装目录（必改） | 原文示例 `/root/global-install` | global 命令 `--dir <install-dir>`、`--kubeconfig <install-dir>/output/kubeconfig` | |
| EXE-04 | workload `<install-dir>` | 运行 `ac` 的机器上该业务集群的安装目录（必改） | 每个集群一个目录 | workload 命令 `--dir <install-dir>` | |
| EXE-05 | `<session-name>` | `ac login` 的会话名（必改） | 自定 | `ac login https://<platform-address> --name <session-name>`；`<platform-address>` 取 CL-01 | |

## HCS 平台

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| HCS-01 | HCS Access Key | **My Settings** > **Access Keys**（必改） | `<access-key>` | G: `provider.hcs.credential.accessKey`；`workload/hcs-credential.env.example`: `accessKey` | |
| HCS-02 | HCS Secret Key | 同上，安全传递（必改） | `<secret-key>` | G: `provider.hcs.credential.secretKey`；env: `secretKey` | |
| HCS-03 | Project ID | **My Settings** > **Resource Spaces** 中的资源空间 ID，不是显示名（必改） | `<project-id>` | G: `provider.hcs.credential.projectID`；env: `projectID` | |
| HCS-04 | Region | region 的 API 值，租户界面查不到，向 HCS 管理员获取（必改） | `<region>` | G: `provider.hcs.credential.region`；env: `region` | |
| HCS-05 | externalGlobalDomain | HCS 外部域名，不带 scheme（必改） | `<domain>` | G: `provider.hcs.credential.externalGlobalDomain`；env: `externalGlobalDomain` | |
| HCS-06 | IAM schema | IAM 端点协议（按需） | `https`（默认）/ `http` | G: `provider.hcs.credential.schema`；env: `schema` | |
| HCS-07 | global 镜像名 | 上传 Alauda OS `qcow2` 后在 HCS 中的确切名称；携带 Core Package 的 Kubernetes 版本（必改） | 变体代码是镜像名的一部分，如 `alaudaos-45.m55.<timestamp>-0` | G: `provider.hcs.imageName`（`<image-name>`） | |
| HCS-08 | workload 镜像名 | 携带 `ac` 将安装的 Kubernetes 版本（必改） | 同上 | W: `provider.hcs.imageName`（`<image-name>`） | |
| HCS-09 | global 默认 flavor | ECS flavor 的 API 名称（必改） | `<flavor-name>` | G: `provider.hcs.flavorName` | |
| HCS-10 | workload 默认 flavor | 同上（必改） | `<flavor-name>` | W: `provider.hcs.flavorName` | |
| HCS-11 | global 默认可用区 | 可用区 API 名称；不填取 HCS 报告的第一个（按需） | `<az>` | G: `provider.hcs.availabilityZone`（模板中为注释） | |
| HCS-12 | workload 默认可用区 | 同上（按需） | `<az>` | W: `provider.hcs.availabilityZone`（注释） | |
| HCS-13 | global 系统盘 | `sizeGiB` 必改，大于 0；`type` 按需 | `type: SSD`，`sizeGiB: <root-disk-gib>` | G: `provider.hcs.rootDisk.type`、`.sizeGiB` | |
| HCS-14 | workload 系统盘 | 同上 | 同上 | W: `provider.hcs.rootDisk.type`、`.sizeGiB` | |
| HCS-15 | global 数据盘类型 | 数据盘和持久盘的 EVS 类型（按需） | `SSD`（默认）/ `SAS` / `SATA` | G: `provider.hcs.diskType` | |
| HCS-16 | workload 数据盘类型 | 同上（按需） | 同上 | W: `provider.hcs.diskType` | |

如业务集群使用另一个 HCS 账号，HCS-01 ~ HCS-06 在 `hcs-credential.env` 中填另一组值并另行记录；原文对是否与 `global` 共用账号没有要求。

## 网络

global 集群：

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| NET-01 | VPC | 已存在的 VPC；bootstrap 节点也在该 VPC 内（必改） | `<vpc-name>` | G: `provider.hcs.network.vpcName` | |
| NET-02 | 安全组 | 作用于所有节点，规则见 [01-prerequisites.md](01-prerequisites.md#6-网络连通性)（必改） | `<security-group>` | G: `provider.hcs.network.securityGroupName` | |
| NET-03 | 节点子网 | 主网卡默认子网（必改） | `<primary-subnet>` | G: `provider.hcs.network.subnetName` | |
| NET-04 | 控制面 VIP | VIP 子网内空闲 IPv4（必改） | `<control-plane-vip>` | G: `provider.hcs.elb.vipAddress` | |
| NET-05 | VIP 子网 | 默认 NET-03（按需） | `<vip-subnet-name>` | G: `provider.hcs.elb.vipSubnetName`（注释） | |
| NET-06 | ELB L4 地址 ×2 | 恰好 2 个互不相同的空闲 IPv4（必改） | `<l4-ip-1>`, `<l4-ip-2>` | G: `provider.hcs.elb.l4.ips` | |
| NET-07 | L4 子网 | 默认 NET-03（按需） | `<subnet-name>` | G: `provider.hcs.elb.l4.subnetName`（注释） | |
| NET-08 | ELB L7 地址 ×2 | 恰好 2 个互不相同的空闲 IPv4（必改） | `<l7-ip-1>`, `<l7-ip-2>` | G: `provider.hcs.elb.l7.ips` | |
| NET-09 | L7 子网 | 默认 NET-03（按需） | `<subnet-name>` | G: `provider.hcs.elb.l7.subnetName`（注释） | |
| NET-10 | Pod CIDR | 不与 Service、join CIDR 及节点网络重叠（按需） | `10.199.0.0/16`（默认） | G: `cluster.network.podCIDR` | |
| NET-11 | Service CIDR | 同上（按需） | `10.96.0.0/12`（默认） | G: `cluster.network.serviceCIDR` | |
| NET-12 | join CIDR | 同上（按需） | `100.64.0.0/16`（默认） | G: `cluster.network.kubeOVN.joinCIDR` | |

业务集群：

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| NET-21 | VPC | 已存在的 VPC（必改） | `<vpc-name>` | W: `provider.hcs.network.vpcName` | |
| NET-22 | 安全组 | 作用于所有节点（必改） | `<security-group>` | W: `provider.hcs.network.securityGroupName` | |
| NET-23 | 节点子网 | 主网卡默认子网（必改） | `<primary-subnet>` | W: `provider.hcs.network.subnetName` | |
| NET-24 | 控制面 VIP | VIP 子网内空闲 IPv4；`global` 节点需能访问其 `6443`、`11780`（必改） | `<control-plane-vip>` | W: `provider.hcs.elb.vipAddress` | |
| NET-25 | VIP 子网 | 默认 NET-23（按需） | `<vip-subnet-name>` | W: `provider.hcs.elb.vipSubnetName`（注释） | |
| NET-26 | ELB L4 地址 ×2 | 恰好 2 个互不相同的空闲 IPv4（必改） | `<l4-ip-1>`, `<l4-ip-2>` | W: `provider.hcs.elb.l4.ips` | |
| NET-27 | L4 子网 | 默认 NET-23（按需） | `<subnet-name>` | W: `provider.hcs.elb.l4.subnetName`（注释） | |
| NET-28 | ELB L7 地址 ×2 | 恰好 2 个互不相同的空闲 IPv4（必改） | `<l7-ip-1>`, `<l7-ip-2>` | W: `provider.hcs.elb.l7.ips` | |
| NET-29 | L7 子网 | 默认 NET-23（按需） | `<subnet-name>` | W: `provider.hcs.elb.l7.subnetName`（注释） | |
| NET-30 | Pod CIDR | 不与主机网络、同一 `global` 下其他集群的 CIDR 重叠；是否含 `global` 自身原文未单独说明（按需） | `10.199.0.0/16`（默认） | W: `cluster.network.podCIDR` | |
| NET-31 | Service CIDR | 同上（按需） | `10.96.0.0/12`（默认） | W: `cluster.network.serviceCIDR` | |
| NET-32 | join CIDR | 同上（按需） | `100.64.0.0/16`（默认） | W: `cluster.network.kubeOVN.joinCIDR` | |

NET-30 ~ NET-32 与 NET-10 ~ NET-12 都取默认值时两个集群的 CIDR 相同。原文要求业务集群的 CIDR 不与「同一 `global` 下其他集群」重叠，是否包括 `global` 自身原文未单独说明；规划时按不重叠处理最稳妥。

## 平台与集群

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
| CL-11 | 业务集群名 | DNS-1123 subdomain，最多 63 字符，不能是 `global` 或以 `global-` 开头（必改） | `<cluster-name>` | W: `cluster.clusterName`；workload 下各 YAML 与命令的 `<cluster-name>` | |
| CL-12 | 业务集群 SSH 公钥 | 节点 `boot` 用户（必改） | `<ssh-public-key>` | W: `cluster.sshKeys` | |
| CL-13 | 业务集群 NTP | （按需） | `[]`（默认） | W: `cluster.ntpServers` | |
| CL-14 | 业务集群加密密钥 | 16/24/32 字节 aescbc 密钥的 base64；不填则生成并只保存在 `manifests/`（按需） | `<encryption-key>` | W: `cluster.encryptionProviderConfig`（注释） | |
| CL-15 | HCS 凭据 Secret 名 | `global` 的 `cpaas-system` 中（必改） | `<credential-secret-name>` | W: `credentialRef.name`；`ac create secret generic <credential-secret-name>` | |
| CL-16 | global 集群名 | 固定为 `global`，不需填写 | `global` | `global/` 下 `new-worker-group.yaml`、`machinehealthcheck-*.yaml` 的 `<cluster-name>` | `global` |

## global 控制面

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
| GCP-17 | 控制面 MHC 名称 | （按需，安装后） | `<control-plane-machinehealthcheck-name>` | `global/control-plane/machinehealthcheck-control-plane.yaml`: `metadata.name` | |

## global worker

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
| GW-17 | worker MHC 名称 | （按需，安装后） | `<machinehealthcheck-name>` | `global/worker/machinehealthcheck-worker.yaml`: `metadata.name` | |
| GW-18 | 新节点组名 | 安装后新增节点组时（按需） | `<new-group>` | `global/worker/new-worker-group.yaml`: 各对象 `metadata.name` | |
| GW-19 | 新节点组节点数 | （按需） | `<replicas>` | 同上 `MachineDeployment.spec.replicas` | |
| GW-20 | 新节点组节点 | 每节点主机名 / IP（按需） | `<worker-hostname-1>` / `<worker-ip-1>` | 同上 `HCSMachineConfigPool.spec.configs[]` | |
| GW-21 | 新节点组子网 | 须在 `HCSCluster global` 的 `spec.network.subnets` 中（按需） | `<subnet-name>` | 同上 `configs[].networks[].subnetName` | |
| GW-22 | 新节点组磁盘类型 | （按需） | `<disk-type>` | 同上 `persistentDisks[].type`、`rootVolume.type`、`dataVolumes[].type` | |
| GW-23 | 新节点组镜像 | 取自已有组机器模板（按需） | `<vm-image-name>` | 同上 `HCSMachineTemplate.spec.template.spec.imageName` | |
| GW-24 | 新节点组 flavor | API 名称（按需） | `<instance-flavor>` | 同上 `.flavorName` | |
| GW-25 | 新节点组可用区 | API 名称（按需） | `<availability-zone>` | 同上 `.availabilityZone` | |
| GW-26 | 新节点组 SSH 公钥 | 以已有 bootstrap 模板为准（按需） | `<ssh-public-key>` | 同上 `KubeadmConfigTemplate` `users[].sshAuthorizedKeys` | |
| GW-27 | Kubernetes 版本 | 从已有 `MachineDeployment` 读出（按需） | `<kubernetes-version>` | 同上 `MachineDeployment.spec.template.spec.version` | |

## workload 控制面

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| WCP-01 | 控制面节点数 | `1` 或 `3` 及以上奇数（按需） | `3`（模板） | W: `controlPlane.replicas` | |
| WCP-03 | controlPlaneHA | （按需） | 启用、`soft-anti-affinity`（默认） | W: `provider.hcs.controlPlaneHA`（注释） | |
| WCP-04 | 控制面 flavor 覆盖 | （按需） | `<flavor-name>` | W: `controlPlane.hcs.flavorName`（注释） | |
| WCP-05 | 控制面可用区 | （按需） | `<az>` | W: `controlPlane.hcs.availabilityZone`（注释） | |
| WCP-06 | 控制面子网覆盖 | （按需） | `<subnet-name>` | W: `controlPlane.hcs.subnetName`（注释） | |
| WCP-07 | 控制面系统盘覆盖 | （按需） | `<root-disk-gib>` | W: `controlPlane.hcs.rootDisk`（注释） | |
| WCP-08 | ephemeral 盘大小 | （按需） | `100` / `100` / `20` GiB | W: `controlPlane.disks.ephemeral[].sizeGiB` | |
| WCP-09 | `var-cpaas` 大小 | （按需） | `100` GiB | W: `controlPlane.disks.persistent[].sizeGiB` | |
| WCP-10 | raw 盘 | （按需） | `data-001` / `50` | W: `controlPlane.disks.rawDisks`（注释） | |
| WCP-11 | 控制面磁盘类型覆盖 | （按需） | `SSD` | W: `controlPlane.disks.hcs.type`（注释） | |
| WCP-12 | 附加网卡子网 | （按需） | `<additional-subnet>` | W: `controlPlane.network.additions[].hcs.subnetName`（注释） | |
| WCP-13 | 控制面节点 0 | 主机名 / IPv4（必改） | `<cp-0-hostname>` / `<cp-0-ip>` | W: `controlPlane.hosts[0]` | |
| WCP-14 | 控制面节点 1 | 同上（必改） | `<cp-1-hostname>` / `<cp-1-ip>` | W: `controlPlane.hosts[1]` | |
| WCP-15 | 控制面节点 2 | 同上（必改） | `<cp-2-hostname>` / `<cp-2-ip>` | W: `controlPlane.hosts[2]` | |
| WCP-16 | 附加网卡 IP | （按需） | `[<cp-0-nic2-ip>]` | W: `controlPlane.hosts[].additionalIps` | |
| WCP-17 | 控制面 MHC 名称 | （按需，创建后） | `<control-plane-machinehealthcheck-name>` | `workload/control-plane/machinehealthcheck-control-plane.yaml`: `metadata.name` | |

业务集群没有 `deployMode`，因此没有 WCP-02 / WW-03。

## workload worker

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| WW-01 | 节点组名 | （按需） | `worker`（模板） | W: `computes[].name` | |
| WW-02 | worker 节点数 | （按需） | `3`（模板） | W: `computes[].replicas` | |
| WW-04 | worker flavor 覆盖 | （按需） | `<flavor-name>` | W: `computes[].hcs.flavorName`（注释） | |
| WW-05 | worker 可用区 | （按需） | `<az>` | W: `computes[].hcs.availabilityZone`（注释） | |
| WW-06 | worker 子网覆盖 | （按需） | `<subnet-name>` | W: `computes[].hcs.subnetName`（注释） | |
| WW-07 | worker 系统盘覆盖 | （按需） | `<root-disk-gib>` | W: `computes[].hcs.rootDisk`（注释） | |
| WW-08 | ephemeral 盘大小 | （按需） | `100` / `100` GiB | W: `computes[].disks.ephemeral[].sizeGiB` | |
| WW-09 | `var-cpaas` 大小 | （按需） | `100` GiB | W: `computes[].disks.persistent[].sizeGiB` | |
| WW-10 | raw 盘 | （按需） | `data-001` / `50` | W: `computes[].disks.rawDisks`（注释） | |
| WW-11 | worker 磁盘类型覆盖 | （按需） | `SSD` | W: `computes[].disks.hcs.type`（注释） | |
| WW-12 | 附加网卡子网 | （按需） | `<additional-subnet>` | W: `computes[].network.additions[].hcs.subnetName`（注释） | |
| WW-13 | worker 节点 0 | 主机名 / IPv4（必改） | `<worker-0-hostname>` / `<worker-0-ip>` | W: `computes[].hosts[0]` | |
| WW-14 | worker 节点 1 | 同上（必改） | `<worker-1-hostname>` / `<worker-1-ip>` | W: `computes[].hosts[1]` | |
| WW-15 | worker 节点 2 | 同上（必改） | `<worker-2-hostname>` / `<worker-2-ip>` | W: `computes[].hosts[2]` | |
| WW-16 | 附加网卡 IP | （按需） | `[<worker-0-nic2-ip>]` | W: `computes[].hosts[].additionalIps` | |
| WW-17 | worker MHC 名称 | （按需，创建后） | `<machinehealthcheck-name>` | `workload/worker/machinehealthcheck-worker.yaml`: `metadata.name` | |
| WW-18 | 新节点组名 | 创建后新增节点组时（按需） | `<new-group>` | `workload/worker/new-worker-group.yaml`: 各对象 `metadata.name` | |
| WW-19 | 新节点组节点数 | （按需） | `<replicas>` | 同上 `MachineDeployment.spec.replicas` | |
| WW-20 | 新节点组节点 | 每节点主机名 / IP（按需） | `<worker-hostname-1>` / `<worker-ip-1>` | 同上 `HCSMachineConfigPool.spec.configs[]` | |
| WW-21 | 新节点组子网 | 须在 `HCSCluster <cluster-name>` 的 `spec.network.subnets` 中（按需） | `<subnet-name>` | 同上 `configs[].networks[].subnetName` | |
| WW-22 | 新节点组磁盘类型 | （按需） | `<disk-type>` | 同上 `persistentDisks[].type`、`rootVolume.type`、`dataVolumes[].type` | |
| WW-23 | 新节点组镜像 | 取自已有组机器模板（按需） | `<vm-image-name>` | 同上 `.imageName` | |
| WW-24 | 新节点组 flavor | （按需） | `<instance-flavor>` | 同上 `.flavorName` | |
| WW-25 | 新节点组可用区 | （按需） | `<availability-zone>` | 同上 `.availabilityZone` | |
| WW-26 | 新节点组 SSH 公钥 | （按需） | `<ssh-public-key>` | 同上 `users[].sshAuthorizedKeys` | |
| WW-27 | Kubernetes 版本 | （按需） | `<kubernetes-version>` | 同上 `MachineDeployment.spec.template.spec.version` | |

## 镜像仓库

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| REG-01 | 外部镜像仓库地址 | 不带 scheme 和 `/v2/`；已上传目标版本 payload（必改） | `<host>:<port>` | G: `global.registry.address` | |
| REG-02 | 仓库用户名 | 匿名访问时与 REG-03 一起删除（必改或删除） | `<user>` | G: `global.registry.username` | |
| REG-03 | 仓库密码 | 同上 | `<password>` | G: `global.registry.password` | |
| REG-04 | 业务集群仓库方式 | 继承 `global` 仓库（默认），或专用仓库；创建后不能更换（按需） | 继承 / 专用 | W: 是否启用 `cluster.registrySecretRef` | |
| REG-05 | 专用仓库凭据 Secret 名 | 仅 REG-04 选专用仓库时；最多 63 字符（按需） | `<registry-secret-name>` | W: `cluster.registrySecretRef.name`（注释） | |

## image ConfigMap

每个上传到 HCS 的镜像都要在 `global` 集群 `cpaas-system` 登记一个 image ConfigMap（每镜像一个，每种架构一个）。字段来自 [workload/hcs-image-configmap.yaml.example](../workload/hcs-image-configmap.yaml.example) 的占位符。

| 行名 | 参数 | 说明 | 示例或格式 | 对应位置 | 填写值 |
|---|---|---|---|---|---|
| IMG-01 | OS 变体 | 镜像名的一部分（必改） | `m55` / `ko` / `ku` | `workload/hcs-image-configmap.yaml.example`: `metadata.name` 的 `<os>` | |
| IMG-02 | 架构（名称中） | 名称中 `x86_64` 写作 `x86-64`（必改） | `x86-64` / `aarch64` | 同上：`metadata.name` 的 `<arch-in-name>` | |
| IMG-03 | ACP 版本 | 制作该镜像所用 Alauda OS 镜像的 ACP 版本（必改） | `v4.5.1` | 同上：`metadata.name` 的 `v<acp-version>`；label `cpaas.io/distribution-version` | |
| IMG-04 | 镜像名 | HCS 中的镜像名，须等于 label 值（必改） | global 用 HCS-07，业务集群用 HCS-08 | 同上：label `cpaas.io/hcs-vm-template` | |
| IMG-05 | Kubernetes 版本 | 该 ACP 版本的 Kubernetes 版本（必改） | `v1.36.4-acp.4`（4.5.1） | 同上：`data.kubernetesVersion` | |
| IMG-06 | etcd tag | 该 ACP 版本的 etcd tag（必改） | `v3.6.13-acp.6`（4.5.1） | 同上：`data.etcdTag` | |
| IMG-07 | 架构 | 节点架构（必改） | `x86_64` / `aarch64` | 同上：`data.architecture` | |

`<os>`（IMG-01）取镜像名的变体代码；`<image-name>`（IMG-04）是该镜像在 HCS 中的完整名称，label `cpaas.io/hcs-vm-template` 的值必须等于它。`<kubernetes-version>`（IMG-05）、`<etcd-tag>`（IMG-06）取自 [01-prerequisites.md](01-prerequisites.md#4-节点规格与-alauda-os-镜像) 的版本对照表 4.5.1 列。

## 参考来源

- https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/reference.html
- https://docs.alauda.io/container_platform/4.5/install/alauda_os/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/create_cluster.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/prerequisites.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/reference.html
- https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/reference/install-config-parameters.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/huawei-cloud-stack.html
- https://docs.alauda.io/container_platform/4.5/configure/nodes/alauda_os/machine-health-check.html
- https://docs.alauda.io/container_platform/4.5/overview/alauda_os_support_matrix.html

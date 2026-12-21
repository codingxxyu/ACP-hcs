---
title: "Overview"
product: Alauda Container Platform (ACP)
version: "4.5"
source: https://docs.alauda.io/container_platform/4.5/workload_clusters/alauda_os/huawei-cloud-stack/overview.html
repo: https://github.com/alauda/acp-docs@release-4.5 (593f4f9)
retrieved: 2026-12-04
---

# Huawei Cloud Stack Provider

- [Huawei Cloud Stack](index.md)
- [Reference](reference/index.md)
- [Create a Cluster](create_cluster.md)
- [Delete a Cluster](deleting.md)
- [Parameters](reference/install-config-parameters.md)
- [Prerequisites](prerequisites.md)
- [Troubleshooting](troubleshooting.md)

The Infrastructure Provider for Huawei Cloud Stack (HCS) creates the ECS instances, the EVS disks, and the control plane Elastic Load Balance (ELB) of each cluster in an existing VPC, subnet, and security group.

- You reserve a static IPv4 address for every node and the ELB addresses in advance. You do not prepare a load balancer.
- Persistent disks such as `/var/cpaas` are EVS disks bound to the node's entry in its pool. They move to the replacement instance, so nodes are replaced one at a time.
- Each node group runs in one availability zone. To spread workers across zones, use several worker node groups; see [Availability Zone Placement](./reference/install-config-parameters.mdx#availability-zone-placement).
- By default, the control plane is spread across hosts with an HCS server group.

You create an HCS cluster with ACP CLI (ac) from one `install-config.yaml`; see [Create a Cluster on Huawei Cloud Stack](./create_cluster.mdx). For node operations after the cluster is created, see [Manage Nodes on Huawei Cloud Stack](../../../configure/nodes/alauda_os/huawei-cloud-stack.mdx). Upgrading the platform also upgrades Kubernetes and Alauda OS on HCS clusters; see [Who Upgrades Kubernetes](../../../upgrade/overview.mdx#upgrade-steps-by-node-os).

## Pages in This Section

1. [Prerequisites](./prerequisites.mdx), including [the providers](./prerequisites.mdx#providers)
2. [Create a Cluster](./create_cluster.mdx), with [Parameters](./reference/install-config-parameters.mdx), which describes how the fields act on HCS and which objects are rendered from them
3. [Delete a Cluster](./deleting.mdx)
4. [Troubleshooting](./troubleshooting.mdx)

Related: [Manage Nodes](../../../configure/nodes/alauda_os/huawei-cloud-stack.mdx), [Upgrade Overview](../../../upgrade/overview.mdx#upgrade-steps-by-node-os), [Migrate to Pool-Managed Persistent Disks](../../../upgrade/persistent_disk_migration.mdx), and the [Provider APIs](../../../apis/kubernetes_apis/infrastructure_providers/huawei-cloud-stack/index.mdx).

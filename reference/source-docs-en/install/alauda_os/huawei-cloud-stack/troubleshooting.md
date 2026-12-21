---
title: "Troubleshooting"
product: Alauda Container Platform (ACP)
version: "4.5"
source: https://docs.alauda.io/container_platform/4.5/install/alauda_os/huawei-cloud-stack/troubleshooting.html
repo: https://github.com/alauda/acp-docs@release-4.5 (593f4f9)
retrieved: 2026-12-04
---

# Troubleshooting the `global` Cluster on Huawei Cloud Stack \{#troubleshooting}

For the installation stages and the failures every provider shares, see [Troubleshooting](../troubleshooting.mdx). The following are specific to Huawei Cloud Stack. Run the commands below on the bootstrap node; unless a row says otherwise, they read the bootstrap cluster, which exists until the installation completes. If `/var/cpaas/data/alauda.kubeconfig` is missing, see [Common Failures](../troubleshooting.mdx#common-failures).

| Result | Action |
|---|---|
| Preflight cannot reach the IAM endpoint | Check `externalGlobalDomain` and `schema` in `install-config.yaml`, and that the bootstrap node resolves and reaches `iam-apigateway-proxy.<externalGlobalDomain>` on `TCP/443`, or `TCP/80` for `http`. Then run `create` again. |
| Stage 4 does not advance | Read the provider log: `<extract-dir>/res/<arch>/ac --kubeconfig /var/cpaas/data/alauda.kubeconfig -n cpaas-system logs deployment/cluster-api-provider-hcs-manager --tail=50`. If it names quota or an address that is in use, free it in HCS. Otherwise, contact technical support with the log. |
| Stage 5 does not advance | Check that the bootstrap node is in the VPC of the cluster (see [Prerequisites](./prerequisites.mdx)). If it is in another VPC, contact technical support. Otherwise, check that it reaches the control plane VIP on `TCP/6443`, and fix the network. If it reaches the VIP, contact technical support. |
| An instance is created but never joins | Check that the node reaches the Cluster Endpoint on `TCP/6443` and the registry, through the subnet and the security group, and fix the network. If the node reaches both, contact technical support. |

For provider failures that also apply after installation, see [Troubleshooting Huawei Cloud Stack Workload Clusters](../../../workload_clusters/alauda_os/huawei-cloud-stack/troubleshooting.mdx).

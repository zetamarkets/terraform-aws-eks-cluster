# EKS Auto Mode Migration (No Control Plane Replacement)

This guide explains how to migrate existing clusters managed by this module to EKS Auto Mode without replacing the EKS control plane.

## Scope

This guide covers:

- Enabling EKS Auto Mode on an existing cluster in-place
- Keeping existing worker capacity during migration
- Gradually moving workloads to EKS Auto Mode

This guide does not provide zero-downtime migration for:

- Existing EBS CSI volumes (`ebs.csi.aws.com` -> `ebs.csi.eks.amazonaws.com`)
- Existing AWS Load Balancer Controller resources (`ingress.k8s.aws/*` -> `eks.amazonaws.com/*`)

Those require workload-level migration strategies.

## Prerequisites

1. Use this module version with AWS provider `>= 5.81.0`.
2. Use Kubernetes `1.29` or newer for clusters you want in Auto Mode.
3. Ensure required add-ons for existing clusters are at or above:
   - VPC CNI: `v1.19.0-eksbuild.1`
   - Kube-proxy: version matching your cluster version from AWS minimum matrix
   - EBS CSI Driver: `v1.37.0-eksbuild.1`
   - CSI snapshot controller: `v8.1.0-eksbuild.2`
   - EKS Pod Identity Agent: `v1.3.4-eksbuild.1`

## How This Module Handles Safe Migration

When `auto_mode_config` is set, this module:

- Configures all Auto Mode capabilities together:
  - `compute_config.enabled`
  - `kubernetes_network_config.elastic_load_balancing.enabled`
  - `storage_config.block_storage.enabled`
- Pins `bootstrap_self_managed_addons` to `false` for correct new-cluster creation behavior
- Ignores drift of `bootstrap_self_managed_addons` for existing clusters so Terraform does not replace the control plane

## Step 1: Upgrade Module First

Upgrade to this module version and run a normal `plan`/`apply` without `auto_mode_config` set.

This validates that your current cluster is stable before enabling Auto Mode.

## Step 2: Enable Auto Mode In-Place

Start with no built-in NodePools, so existing node groups continue serving workloads.

```hcl
module "eks_cluster" {
  source = "cloudposse/eks-cluster/aws"

  # ...existing settings...

  auto_mode_config = {
    enabled    = true
    node_pools = []
  }

  # Optional. Default is true.
  # Creates a node IAM role when built-in node_pools are enabled and
  # auto_mode_config.node_role_arn is not provided.
  auto_mode_create_node_iam_role = true
}
```

Apply this change. Your existing node groups can remain active.

## Step 3: Decide Compute Migration Strategy

Choose one strategy:

1. Enable built-in NodePools (`system`, `general-purpose`) later.
2. Create custom Auto Mode `NodeClass` + `NodePool`.

If you use custom `NodeClass` with a custom node IAM role, create an EKS access entry of type `EC2` and associate `AmazonEKSAutoNodePolicy`.

Example using this module’s `access_entry_map`:

```hcl
access_entry_map = {
  (var.auto_mode_node_role_arn) = {
    type = "EC2"
    access_policy_associations = {
      "arn:aws:eks::aws:cluster-access-policy/AmazonEKSAutoNodePolicy" = {}
    }
  }
}
```

## Step 4: Migrate Workloads Gradually

- Managed Node Groups: drain one node group at a time (for example with `eksctl delete nodegroup ...`).
- Karpenter: run side-by-side first, then move workloads by selector/toleration.
- Keep old capacity until replacement pods are healthy.

## Step 5: Retire Old Data Plane Components

After workloads are stable on Auto Mode nodes:

- Remove old managed/self-managed node groups
- Remove old Karpenter setup if applicable
- Migrate storage classes and load balancer ownership with explicit blue/green plans

## Important Caveats

- If `create_eks_service_role = false`, you must update the existing cluster IAM role yourself:
  - Attach `AmazonEKSComputePolicy`, `AmazonEKSBlockStoragePolicy`, `AmazonEKSLoadBalancingPolicy`, `AmazonEKSNetworkingPolicy`, and `AmazonEKSClusterPolicy`
  - Ensure trust policy includes `sts:TagSession`
- Disabling Auto Mode is destructive for Auto Mode-managed compute/load balancers.
- For AWS provider behavior around removing Auto Mode config from Terraform, newer provider versions (6.x) have additional fixes.

The Terraform module is used by the ITGix AWS Landing Zone - https://itgix.com/itgix-landing-zone/

# AWS ECS Terraform Module

This module creates an Amazon ECS cluster with services, task definitions, capacity providers, IAM roles, CloudWatch logging, autoscaling, and security groups. Based on the [terraform-aws-modules/ecs](https://github.com/terraform-aws-modules/terraform-aws-ecs) community module.

Part of the [ITGix AWS Landing Zone](https://itgix.com/itgix-landing-zone/).

## Resources Created

- ECS cluster with configurable settings and Container Insights
- CloudWatch Log Group for cluster logging
- *(Optional)* Capacity providers (Fargate, ASG-based, or ECS Managed Instances)
- *(Optional)* Task execution IAM role and policy
- *(Optional)* Infrastructure IAM role (for ECS Managed Instances)
- *(Optional)* Node IAM role and instance profile (for ECS Managed Instances)
- *(Optional)* Security group for the cluster
- *(Optional)* ECS services with task definitions, container definitions, and autoscaling
- *(Optional)* Per-service IAM roles, security groups, and load balancer configuration

## Submodules

| Module | Description |
|--------|-------------|
| `modules/cluster` | ECS cluster, capacity providers, CloudWatch log group, task execution IAM role, infrastructure IAM role, node IAM role, and security group |
| `modules/service` | ECS service, task definition, IAM roles, autoscaling, and security group |
| `modules/container-definition` | Container definition helpers for task definitions |
| `modules/express-service` | Simplified ECS service creation |

## Inputs

### General

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| `create` | Determines whether resources will be created (affects all resources) | `bool` | `true` | no |
| `region` | Region where the resource(s) will be managed | `string` | `null` | no |
| `tags` | A map of tags to add to all resources | `map(string)` | `{}` | no |

### Cluster

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| `cluster_name` | Name of the cluster (up to 255 letters, numbers, hyphens, and underscores) | `string` | `""` | no |
| `cluster_configuration` | The execute command and managed storage configuration for the cluster | `object(...)` | see variables.tf | no |
| `cluster_service_connect_defaults` | Configures a default Service Connect namespace | `object({ namespace = string })` | `null` | no |
| `cluster_setting` | List of configuration blocks with cluster settings (e.g. Container Insights) | `list(object(...))` | containerInsights enabled | no |
| `cluster_tags` | A map of additional tags to add to the cluster | `map(string)` | `{}` | no |

### CloudWatch Log Group

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| `create_cloudwatch_log_group` | Determines whether a log group is created for the cluster logs | `bool` | `true` | no |
| `cloudwatch_log_group_name` | Custom name of CloudWatch Log Group for ECS cluster | `string` | `null` | no |
| `cloudwatch_log_group_retention_in_days` | Number of days to retain log events | `number` | `90` | no |
| `cloudwatch_log_group_kms_key_id` | KMS Key ARN to encrypt the log group | `string` | `null` | no |
| `cloudwatch_log_group_class` | Log class (`STANDARD` or `INFREQUENT_ACCESS`) | `string` | `null` | no |
| `cloudwatch_log_group_tags` | A map of additional tags to add to the log group | `map(string)` | `{}` | no |

### Capacity Providers

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| `cluster_capacity_providers` | List of capacity provider names to associate with the cluster | `list(string)` | `[]` | no |
| `capacity_providers` | Map of capacity provider definitions to create for the cluster | `map(object(...))` | `null` | no |
| `default_capacity_provider_strategy` | Map of default capacity provider strategy definitions | `map(object(...))` | `null` | no |

### Task Execution IAM Role

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| `create_task_exec_iam_role` | Determines whether the ECS task execution IAM role should be created | `bool` | `false` | no |
| `task_exec_iam_role_name` | Name to use on IAM role created | `string` | `null` | no |
| `task_exec_iam_role_use_name_prefix` | Whether the IAM role name is used as a prefix | `bool` | `true` | no |
| `task_exec_iam_role_path` | IAM role path | `string` | `null` | no |
| `task_exec_iam_role_description` | Description of the role | `string` | `null` | no |
| `task_exec_iam_role_permissions_boundary` | ARN of the permissions boundary policy | `string` | `null` | no |
| `task_exec_iam_role_tags` | A map of additional tags to add to the IAM role | `map(string)` | `{}` | no |
| `task_exec_iam_role_policies` | Map of IAM role policy ARNs to attach | `map(string)` | `{}` | no |
| `create_task_exec_policy` | Determines whether the task execution IAM policy should be created | `bool` | `true` | no |
| `task_exec_ssm_param_arns` | List of SSM parameter ARNs the task execution role can read | `list(string)` | `[]` | no |
| `task_exec_secret_arns` | List of SecretsManager secret ARNs the task execution role can read | `list(string)` | `[]` | no |
| `task_exec_iam_statements` | A map of IAM policy statements for custom permissions | `map(object(...))` | `null` | no |

### Infrastructure IAM Role (ECS Managed Instances)

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| `create_infrastructure_iam_role` | Determines whether the infrastructure IAM role should be created | `bool` | `true` | no |
| `infrastructure_iam_role_name` | Name to use on IAM role created | `string` | `null` | no |
| `infrastructure_iam_role_use_name_prefix` | Whether the IAM role name is used as a prefix | `bool` | `true` | no |
| `infrastructure_iam_role_path` | IAM role path | `string` | `null` | no |
| `infrastructure_iam_role_description` | Description of the role | `string` | `null` | no |
| `infrastructure_iam_role_permissions_boundary` | ARN of the permissions boundary policy | `string` | `null` | no |
| `infrastructure_iam_role_tags` | A map of additional tags to add to the IAM role | `map(string)` | `{}` | no |
| `infrastructure_iam_role_source_policy_documents` | List of IAM policy documents merged into the exported document | `list(string)` | `[]` | no |
| `infrastructure_iam_role_override_policy_documents` | List of IAM policy documents that override by `sid` | `list(string)` | `[]` | no |
| `infrastructure_iam_role_statements` | A map of IAM policy statements for custom permissions | `map(object(...))` | `null` | no |

### Node IAM Role & Instance Profile (ECS Managed Instances)

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| `create_node_iam_instance_profile` | Determines whether an IAM instance profile is created | `bool` | `true` | no |
| `node_iam_role_name` | Name to use on IAM role/instance profile | `string` | `null` | no |
| `node_iam_role_use_name_prefix` | Whether the IAM role name is used as a prefix | `bool` | `true` | no |
| `node_iam_role_path` | IAM role/instance profile path | `string` | `null` | no |
| `node_iam_role_description` | Description of the role | `string` | `"ECS Managed Instances node IAM role"` | no |
| `node_iam_role_permissions_boundary` | ARN of the permissions boundary policy | `string` | `null` | no |
| `node_iam_role_additional_policies` | Additional policies to be added to the IAM role | `map(string)` | `{}` | no |
| `node_iam_role_tags` | A map of additional tags to add to the IAM role/instance profile | `map(string)` | `{}` | no |
| `node_iam_role_source_policy_documents` | List of IAM policy documents merged into the exported document | `list(string)` | `[]` | no |
| `node_iam_role_override_policy_documents` | List of IAM policy documents that override by `sid` | `list(string)` | `[]` | no |
| `node_iam_role_statements` | A map of IAM policy statements for custom permissions | `map(object(...))` | `null` | no |

### Security Group

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| `create_security_group` | Determines if a security group is created | `bool` | `true` | no |
| `vpc_id` | The ID of the VPC where the security group will be created | `string` | `null` | no |
| `security_group_name` | Name to use on security group created | `string` | `null` | no |
| `security_group_use_name_prefix` | Whether the security group name is used as a prefix | `bool` | `true` | no |
| `security_group_description` | Description of the security group | `string` | `null` | no |
| `security_group_ingress_rules` | Security group ingress rules | `map(object(...))` | `{}` | no |
| `security_group_egress_rules` | Security group egress rules | `map(object(...))` | allow all IPv4/IPv6 | no |
| `security_group_tags` | A map of additional tags to add to the security group | `map(string)` | `{}` | no |

### Services

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| `services` | Map of service definitions to create (includes service config, task definition, IAM roles, autoscaling, security group, and more) | `map(object(...))` | `null` | no |

> The `services` variable is a complex object. Each key defines a service with its own task definition, container definitions, IAM roles, autoscaling policies, security group, and load balancer configuration. Refer to `variables.tf` for the full schema.

## Outputs

### Cluster

| Name | Description |
|------|-------------|
| `cluster_arn` | ARN that identifies the cluster |
| `cluster_id` | ID that identifies the cluster |
| `cluster_name` | Name that identifies the cluster |
| `cloudwatch_log_group_name` | Name of CloudWatch log group created |
| `cloudwatch_log_group_arn` | ARN of CloudWatch log group created |
| `cluster_capacity_providers` | Map of cluster capacity providers attributes |
| `capacity_providers` | Map of autoscaling capacity providers created and their attributes |
| `task_exec_iam_role_name` | Task execution IAM role name |
| `task_exec_iam_role_arn` | Task execution IAM role ARN |
| `task_exec_iam_role_unique_id` | Stable and unique string identifying the task execution IAM role |
| `infrastructure_iam_role_arn` | ARN specifying the infrastructure IAM role |
| `infrastructure_iam_role_name` | Infrastructure IAM role name |
| `infrastructure_iam_role_unique_id` | Stable and unique string identifying the infrastructure IAM role |
| `node_iam_role_arn` | ARN specifying the node IAM role |
| `node_iam_role_name` | Node IAM role name |
| `node_iam_role_unique_id` | Stable and unique string identifying the node IAM role |
| `node_iam_instance_profile_arn` | ARN assigned by AWS to the instance profile |
| `node_iam_instance_profile_id` | Instance profile's ID |
| `node_iam_instance_profile_unique` | Stable and unique string identifying the IAM instance profile |

### Services

| Name | Description |
|------|-------------|
| `services` | Map of services created and their attributes |

## Usage Example

```hcl
module "ecs" {
  source = "path/to/tf-module-aws-ecs"

  cluster_name = "my-ecs-cluster"

  cluster_setting = [
    {
      name  = "containerInsights"
      value = "enabled"
    }
  ]

  # Fargate capacity providers
  cluster_capacity_providers = ["FARGATE", "FARGATE_SPOT"]
  default_capacity_provider_strategy = {
    fargate = {
      base   = 1
      weight = 50
    }
    fargate_spot = {
      weight = 50
    }
  }

  services = {
    my-service = {
      cpu    = 512
      memory = 1024

      container_definitions = {
        app = {
          essential = true
          image     = "123456789012.dkr.ecr.ca-central-1.amazonaws.com/my-app:latest"
          portMappings = [
            {
              containerPort = 8080
              protocol      = "tcp"
            }
          ]
        }
      }

      subnet_ids = ["subnet-abc123", "subnet-def456"]

      load_balancer = {
        service = {
          target_group_arn = "arn:aws:elasticloadbalancing:ca-central-1:123456789012:targetgroup/my-tg/abc123"
          container_name   = "app"
          container_port   = 8080
        }
      }

      enable_autoscaling       = true
      autoscaling_min_capacity = 1
      autoscaling_max_capacity = 5
    }
  }

  tags = {
    Environment = "production"
    ManagedBy   = "terraform"
  }
}
```

## Requirements

| Name | Version |
|------|---------|
| Terraform | >= 1.5.7 |
| AWS provider | >= 6.34 |

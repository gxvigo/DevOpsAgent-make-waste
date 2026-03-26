# AWS Cost Waste Lab

A CloudFormation template that creates intentionally wasteful AWS resources for demonstrating cost optimization, cleanup techniques, and cloud governance tooling.

Every resource in this lab produces an **immediately detectable** waste signal — no days of CloudWatch monitoring required. Each can be identified as wasteful with a single API call or configuration check.

> ⚠️ **This stack WILL incur real AWS charges.** Deploy it only in sandbox/test accounts and delete it when you're done.

## Waste Categories

| # | Category | Count | Waste Signal | How to Detect | Est. Monthly Cost |
|---|----------|-------|-------------|---------------|-------------------|
| 1 | Redundant NAT Gateways | 3 | NAT Gateways with no private route tables pointing to them | Check route tables for `0.0.0.0/0 → nat-*` routes | ~$96 ($32 each) |
| 2 | Unattached Elastic IPs | 4 | EIPs not associated with any ENI or instance | `aws ec2 describe-addresses` — look for missing `AssociationId` | ~$14.60 ($3.65 each) |
| 3 | Unattached EBS Volumes | 5 | Volumes in `available` state (gp3, gp2, io2, st1) | `aws ec2 describe-volumes --filters Name=status,Values=available` | ~$75+ (varies by type) |
| 4 | Previous-Gen EC2 Instance | 1 | `m4.large` — older generation, worse price/performance than m7 | Compare instance family generation number | ~$73 |
| 5 | Stopped EC2 Instance | 1 | Instance stopped but 100 GB root EBS volume still incurs charges | `aws ec2 describe-instances --filters Name=instance-state-name,Values=stopped` | ~$8 (EBS only) |
| 6 | Unused Security Groups | 3 | SGs with no associated ENIs (one is wide-open 0.0.0.0/0) | `aws ec2 describe-network-interfaces --filters Name=group-id,Values=sg-xxx` | $0 (but security risk) |
| 7 | Idle ALB | 1 | Load balancer with an empty target group (0 targets) | `aws elbv2 describe-target-health` — empty response | ~$16 |
| 8 | Log Groups — No Retention | 3 | `retentionInDays` not set = logs kept forever | `aws logs describe-log-groups` — check `retentionInDays` field | Grows over time |
| 9 | S3 Bucket — No Lifecycle | 1 | No lifecycle configuration; objects never transition or expire | `aws s3api get-bucket-lifecycle-configuration` — returns error | Grows over time |
| 10 | S3 Bucket — Versioning, No Expiry | 1 | Versioning enabled but no rule to expire old versions | Same as above + check `VersioningConfiguration` | Grows over time |
| 11 | Empty ECR Repository | 1 | Repository with 0 images and no lifecycle policy | `aws ecr describe-images` — empty response | $0 (but clutter) |
| 12 | VPC Gateway Endpoint | 1 | S3 gateway endpoint with no route table associations | `aws ec2 describe-vpc-endpoints` | $0 (but clutter) |
| 13 | Snapshot Source Volume | 1 | Unattached volume meant to have a snapshot created from it (double cost) | Volume is `available` + snapshot exists for same volume | ~$16 (volume + snapshot) |

**Estimated total: ~$300+/month** (varies by region)

## Application Tagging (TAF)

All resources carry an `application_id` tag with one of three values, distributed across resources to simulate a multi-application environment. This is useful for demonstrating cost allocation, tag-based governance, and per-application waste reporting.

| Tag Value | Resources |
|-----------|-----------|
| `app99` | VPC, IGW, Public Subnet A, NAT EIP B, NAT Gateway B, Unused EIP 3, EBS gp3 100GB, EC2 previous-gen, SG wide-open, Log Group app-logs, S3 versioned-no-expiry |
| `app98` | Public Subnet B, Private Subnet A, NAT EIP C, NAT Gateway C, Unused EIP 1, Unused EIP 4, EBS io2 200GB, EC2 stop-me, SG RDP, Log Group access-logs, S3 no-lifecycle, Snapshot source volume |
| `app97` | Public Subnet C, Private Subnet B, NAT EIP A, NAT Gateway A, Unused EIP 2, EBS gp3 500GB, EBS gp2 250GB, EBS st1 500GB, ALB + Target Group, SG SSH, Log Group debug-verbose, ECR repo |

You can query waste by application:

```bash
# Find all wasteful resources for a specific application
aws resourcegroupstaggingapi get-resources \
  --tag-filters Key=application_id,Values=app99 \
  --tag-filters Key=Environment,Values=cost-waste-lab
```

## Prerequisites

- AWS CLI v2 installed and configured
- An AWS account (preferably a sandbox/test account)
- IAM permissions to create VPC, EC2, ELB, S3, CloudWatch, ECR resources

## Deploy

```bash
aws cloudformation deploy \
  --template-file cost-waste-lab.yaml \
  --stack-name cost-waste-lab \
  --region us-east-1
```

You can customize the tag applied to all resources:

```bash
aws cloudformation deploy \
  --template-file cost-waste-lab.yaml \
  --stack-name cost-waste-lab \
  --parameter-overrides EnvironmentTag=my-demo \
  --region us-east-1
```

## Post-Deploy Steps

CloudFormation can't perform these actions directly, so run them manually after the stack is created:

### 1. Stop the tagged instance

```bash
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=cost-waste-lab-STOP-ME-after-deploy" \
             "Name=instance-state-name,Values=running" \
  --query "Reservations[0].Instances[0].InstanceId" \
  --output text)

aws ec2 stop-instances --instance-ids "$INSTANCE_ID"
```

This simulates a stopped instance that's still paying for its 100 GB EBS root volume.

### 2. Create an orphaned snapshot

```bash
VOLUME_ID=$(aws ec2 describe-volumes \
  --filters "Name=tag:Name,Values=cost-waste-lab-snapshot-source-still-exists" \
  --query "Volumes[0].VolumeId" \
  --output text)

aws ec2 create-snapshot \
  --volume-id "$VOLUME_ID" \
  --description "cost-waste-lab orphaned snapshot" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=cost-waste-lab-orphaned-snapshot},{Key=Environment,Value=cost-waste-lab}]'
```

This simulates paying for both a volume AND its snapshot — a common real-world waste pattern.

## Cleanup

Delete the stack to remove all resources:

```bash
aws cloudformation delete-stack --stack-name cost-waste-lab
```

Then clean up the manually-created snapshot:

```bash
SNAPSHOT_ID=$(aws ec2 describe-snapshots \
  --filters "Name=tag:Name,Values=cost-waste-lab-orphaned-snapshot" \
  --query "Snapshots[0].SnapshotId" \
  --output text)

aws ec2 delete-snapshot --snapshot-id "$SNAPSHOT_ID"
```

## Detecting Waste with Amazon Q Developer Agent for DevOps

Once the stack is deployed, you can use the Amazon Q Developer Agent for DevOps to automatically identify the wasteful resources.

### Setup

1. Open the [Amazon Q Developer console](https://console.aws.amazon.com/amazonq/developer)
2. Create a new DevOps Agent Space (or use an existing one)
3. Make sure the agent has access to the AWS account where you deployed the stack

### Prompts to Try

In the agent chat, try prompts like:

- `Is there any wasteful resources in this account?`
- `Find unattached EBS volumes and Elastic IPs in this account`
- `Are there any security groups that are not attached to any resource?`
- `Which EC2 instances are using previous-generation instance types?`
- `Find load balancers with no healthy targets`
- `Are there any CloudWatch log groups without a retention policy?`
- `Find S3 buckets that don't have lifecycle policies configured`
- `Show me NAT Gateways that have no traffic`
- `What resources are tagged with application_id app99 and are they being used?`

The agent should be able to detect most of the waste categories created by this lab and suggest remediation steps.

## Use Cases

- Demonstrating AWS cost optimization tools (Trusted Advisor, Cost Explorer, Compute Optimizer)
- Testing cloud governance scripts and automation
- Training teams on identifying common waste patterns
- Validating FinOps tooling and dashboards
- Practicing infrastructure cleanup procedures
- Demonstrating per-application cost allocation using `application_id` tags

## Template Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `EnvironmentTag` | `cost-waste-lab` | Tag value applied to all resources for filtering and identification |

## Architecture

All resources are deployed into a single VPC (`10.0.0.0/16`) with:
- 3 public subnets (for NAT Gateways)
- 2 private subnets (for EC2 instances, ALB)
- An Internet Gateway (required for NAT Gateways)

The VPC itself is foundational infrastructure — the waste lives in the resources deployed inside it.

# Scalable Disk Monitoring Solution -- AWS

A lightweight, agentless disk-utilization monitoring solution for a
multi-account AWS environment, built on the company's existing Ansible
stack plus native AWS services -- no third-party monitoring platform.

## How it works

1. **Discover**: Ansible's dynamic `aws_ec2` inventory plugin scans every
   monitored account/region for EC2 instances tagged `Monitored=true`.
2. **Connect**: Ansible connects to each instance over **AWS Systems
   Manager (SSM)** -- no SSH keys, no bastion hosts, no inbound ports opened
   on any VM.
3. **Collect**: Ansible runs `df` on the instance to read current disk
   utilization per mount point.
4. **Publish**: The results are published as a custom CloudWatch metric
   (`DiskMonitoring / DiskUsedPercent`) directly into a **central monitoring
   account**, using the Ansible control node's own credentials -- so no
   cross-account CloudWatch permissions are needed on the spoke accounts.
5. **Alert**: Ansible also upserts a CloudWatch Alarm per instance/mount,
   wired to an SNS topic, so low disk space triggers a notification early.
6. **Visualize**: A single CloudWatch Dashboard in the hub account shows
   disk usage across every monitored instance, in every account.

See `diagrams/architecture.png` for the full picture.

## Repository layout

```
ansible/
  ansible.cfg                    # points at the inventory/ directory
  requirements.yml                # amazon.aws / community.aws collections
  group_vars/all.yml              # thresholds, CloudWatch namespace, SNS topic ARN
  inventory/
    aws_ec2.prod-us.yml           # one dynamic inventory file per account
    aws_ec2.prod-eu.yml
  playbooks/
    monitor_disk_usage.yml        # discover -> SSM -> df -> publish -> alarm

cloudformation/
  spoke-account-role.yaml         # deployed to every monitored account
  hub-dashboard-and-topic.yaml    # deployed once, in the monitoring account
  README.md                       # deploy commands + StackSet notes

diagrams/
  architecture.py                 # diagram-as-code (Python `diagrams` lib)
  architecture.png
```

## Key components

### 1. Access management
- Each monitored account gets one IAM role (`spoke-account-role.yaml`),
  trusted only by the hub account and gated by an external ID, granting
  just `ec2:Describe*` and the SSM actions Ansible needs -- no standing
  credentials, no SSH keys distributed anywhere.
- Every monitored EC2 instance runs the standard SSM Agent under an
  instance profile scoped to `AmazonSSMManagedInstanceCore`. All command
  execution is auditable in AWS CloudTrail / SSM run history.
- The Ansible control node itself holds credentials only for the hub
  account, and uses `sts:AssumeRole` to reach into each spoke account for
  the duration of a single playbook run.

### 2. VM discovery & enrollment
- Enrollment is a single tag: `Monitored=true` (plus the SSM instance
  profile). Ansible's dynamic inventory picks up newly tagged instances
  automatically on the next run -- nothing to register manually.
- Discovery is entirely dynamic (`amazon.aws.aws_ec2` plugin); there is no
  static host list to maintain.

### 3. Data collection & aggregation
- `df` runs directly on each instance over SSM, keeping the collection
  path dependency-free (no agent to install or patch).
- All accounts publish into one CloudWatch namespace in the hub account,
  so the dashboard and alarms are centralized by construction rather than
  stitched together after the fact.

### 4. Scalability
- **More accounts**: add one more `aws_ec2.<name>.yml` file under
  `ansible/inventory/` and deploy `spoke-account-role.yaml` to it (in
  practice, via a CloudFormation StackSet targeted at an Organizations OU,
  so new/acquired accounts are onboarded automatically -- see
  `cloudformation/README.md`).
- **More instances**: tag them `Monitored=true`. The next scheduled
  playbook run discovers and starts monitoring them with zero code changes.
- **Alarm coverage never drifts**: alarms are created idempotently by the
  same playbook run that publishes metrics, so alarm coverage always
  matches exactly what's currently in inventory.

## Running it

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
export AWS_PROFILE=hub-account   # credentials for the monitoring account
ansible-playbook playbooks/monitor_disk_usage.yml
```

Run this on a schedule (cron on a management instance, or an EventBridge
rule triggering SSM Automation / a CI job) to keep the dashboard current.

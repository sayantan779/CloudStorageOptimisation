# Scalable Disk Monitoring Solution - AWS

A lightweight, agentless disk-utilization monitoring solution for a
multi-account AWS environment, built on the company's existing Ansible
stack plus native AWS services - no third-party monitoring platform.

## Architecture Diagram
<img width="3238" height="1246" alt="image" src="https://github.com/user-attachments/assets/136ab2a0-6d0e-4898-8a14-01c9000e63eb" />




## How it works

1. **Discover**: Ansible's dynamic `aws_ec2` inventory plugin scans every
   monitored account/region for EC2 instances tagged `Monitored=true`.
2. **Connect**: Ansible connects to each instance over **AWS Systems
   Manager (SSM)**.
3. **Collect**: Ansible runs `df` on the instance to read current disk
   utilization per mount point.
4. **Publish**: The results are published as a custom CloudWatch metric
   (`DiskMonitoring / DiskUsedPercent`) directly into a **central monitoring
   account**, using the Ansible control node's own credentials - so no
   cross-account CloudWatch permissions are needed on the spoke accounts.
5. **Alert**: Ansible also triggers a CloudWatch Alarm per instance/mount,
   wired to an SNS topic, so low disk space triggers a notification early.
6. **Visualize**: A single CloudWatch Dashboard in the hub account shows
   disk usage across every monitored instance, in every account.


## Key components

### 1. Access management
- Each monitored account gets one IAM role (`spoke-account-role.yaml`),
  trusted only by the hub account and gated by an external ID, granting
  just `ec2:Describe*` and the SSM actions Ansible needs.
- Every monitored EC2 instance runs the standard SSM Agent under an
  instance profile scoped to `AmazonSSMManagedInstanceCore`. 
- The Ansible control node itself holds credentials only for the hub
  account, and uses `sts:AssumeRole` to reach into each spoke account for
  the duration of a single playbook run.

### 2. VM discovery & enrollment
- This is done via a single tag: `Monitored=true` (plus the SSM instance
  profile). Ansible's dynamic inventory picks up newly tagged instances
  automatically on the next run.

### 3. Data collection & aggregation
- `df` runs directly on each instance over SSM.
- All accounts publish into one CloudWatch namespace in the hub account,
  so the dashboard and alarms are centralized by construction rather than
  stitched together after the fact.

### 4. Scalability
- **More accounts**: add one more `aws_ec2.<name>.yml` file under
  `ansible/inventory/` and deploy `spoke-account-role.yaml` to it,
  so new/acquired accounts are onboarded automatically).
- **More instances**: tag them `Monitored=true`. The next scheduled
  playbook run discovers and starts monitoring them with zero code changes.

## Running it

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
export AWS_PROFILE=hub-account   # credentials for the monitoring account
ansible-playbook playbooks/monitor_disk_usage.yml
```

Run this on a schedule 

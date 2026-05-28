# terraform-aws-hybrid-infra

Refactored from a single EC2-based 3-tier configuration into a hybrid 
architecture that provisions two parallel environments from a single 
codebase: an EC2 monolith and a Kubernetes EKS cluster.

Built as part of a team project at SoftServe Academy.  
Full project context: [INITOPS-TEAM/terraform-bird-watching-buried-marks](https://github.com/INITOPS-TEAM/terraform-bird-watching-buried-marks)

---

## What changed from v1 and why

**Jenkins isolation**  
Moved Jenkins into a dedicated module and relocated it to a private subnet 
with SSM Session Manager access only — no open ports, no SSH. Added an 
EBS persistent volume so Jenkins state survives instance replacement.  
Added scoped IAM roles so Jenkins can discover and manage instances 
dynamically via Ansible Dynamic Inventory.

**Environment structure**  
v1 used separate `.tfvars` files to switch environments — simple but fragile.  
v2 has three explicit environment directories (`dev/`, `staging/`, `prod/`), 
each with its own backend config pointing to a dedicated S3 state bucket.  
Environments are fully isolated at the state level.

**State locking**  
Uses native Terraform `use_lockfile = true` (v1.10+) instead of a DynamoDB 
table — simpler setup, one less resource to manage, no additional cost.

**Hybrid infrastructure**  
Single codebase provisions two distinct environments in parallel:
- EC2-based app (carried over from v1, hardened)
- Kubernetes EKS cluster for containerized microservices

---

## Structure

```
terraform-2apps/
├── environments/
│   ├── dev/
│   ├── stage/
│   └── prod/
└── modules/
    ├── apps/
    │   ├── birdwatching/   # EC2-based app (compute, dns, iam, sg)
    │   └── buried_marks/   # EKS-based app (rds, outputs)
    └── shared/
        ├── dns/
        ├── eks/            # Implemented by teammates
        ├── IAM/
        ├── Jenkins/        # Dedicated module with scoped IAM roles
        ├── S3/
        └── vpc/
```

---

## Prerequisites

**Terraform**  
https://developer.hashicorp.com/terraform/install

**AWS CLI**  
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

**Configure credentials:**

```bash
aws configure --profile my-project-profile
```

```bash
# Linux / macOS
export AWS_PROFILE=my-project-profile

# PowerShell
$env:AWS_PROFILE = "my-project-profile"
```

**Verify connection:**

```bash
aws sts get-caller-identity
```

**Route53**  
Before running Terraform, create a public hosted zone in Route53 
for each environment:

- `dev.yourdomain.com`
- `staging.yourdomain.com`
- `prod.yourdomain.com`

Update the NS records at your domain registrar after zone creation.

---

## Deployment

```bash
cd environments/dev   # or staging / prod

terraform init
terraform plan
terraform apply
```

# erpnext-devops

A DevOps project built around ERPNext, an open-source ERP system.

The goal is to deploy it and run it properly: automation, backups,
monitoring and security, not just getting it to start.

This repo covers the infrastructure and operations around ERPNext, not
how the ERP itself is configured for a business.

## Progress
Work in progress. I'll add details here as I build each part.

# erpnext-devops

A DevOps project built around ERPNext, an open-source ERP system.

The goal is to deploy it and run it properly: automation, backups,
monitoring and security, not just getting it to start.

This repo covers the infrastructure and operations around ERPNext, not
how the ERP itself is configured for a business.

## Progress
Work in progress. I'll add details here as I build each part.

### 1. Network (VPC and subnets)

I started with the network, since everything else sits on top of it. I'm building it by hand in the AWS console first so I understand each piece, and checking my work with the AWS CLI. Once I'm comfortable, I'll rebuild it in Terraform.

**Region:** ap-southeast-2 (Sydney)
**VPC:** `erpnext-vpc`, `10.0.0.0/16`

I originally had a `10.0.1.0/24` VPC, but it was too small to split into clean subnets, so I replaced it with a /16. A VPC costs nothing, and it leaves room to add other environments later.

**Subnets**

I split the network into three tiers, with one subnet per tier in each of two Availability Zones:

| Tier | AZ 2a | AZ 2b | What goes here |
|---|---|---|---|
| Public | 10.0.1.0/24 | 10.0.2.0/24 | Load balancer, NAT gateway |
| App | 10.0.11.0/24 | 10.0.12.0/24 | ERPNext servers |
| DB | 10.0.21.0/24 | 10.0.22.0/24 | MariaDB / RDS |

**Why this layout**

- **Three tiers**, because each one needs different rules. Public can be reached from the internet. App can only reach out. The database can't reach the internet at all. Routing is set per subnet, so different rules mean different subnets.
- **Two AZs**, so the app stays up if one data center fails. It's also required: an Application Load Balancer needs subnets in at least 2 AZs, and so does an RDS subnet group.
- **Six subnets total, not more.** I'd only add a subnet for a new routing or security rule, or for a third AZ.
- **Numbering:** the third number tells me the tier (1-2 public, 11-12 app, 21-22 db), so I can tell where something lives just from its IP.

**A mistake I made along the way**

I created `erpnext-db-1b` in the wrong AZ (2a instead of 2b), which would have broken RDS later. A subnet's AZ can't be changed, so I deleted and recreated it. I found it by checking the subnets with the CLI.

**Next up**

- [ ] Internet gateway and route tables (public, app, db)
- [ ] NAT gateway for the app subnets
- [ ] Security groups (ALB to app to DB)
- [ ] ERPNext on EC2
- [ ] RDS, encryption, backups
- [ ] Monitoring
- [ ] Rebuild everything in Terraform




**Commmands**
- aws ec2 describe-subnets   --query "Subnets[*].{ID:SubnetId,VPC:VpcId,CIDR:CidrBlock,AZ:AvailabilityZone,AvailableIPs:AvailableIpAddressCount}"   --output table

- aws ssm start-session --target i-'instanceid'
- docker compose -f file up

### Excellent cmd to name your containers nicely
- docker compose -p erpnext -f compose.custom.yaml up -d

- docker compose -f compose.yaml \
  -f overrides/compose.mariadb.yaml \
  -f overrides/compose.redis.yaml \
  -f overrides/compose.noproxy.yaml \
  config > compose.custom.yaml
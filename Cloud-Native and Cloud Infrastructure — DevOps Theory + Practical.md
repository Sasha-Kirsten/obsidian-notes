

Why this matters:
	Cloud-native DevOps is about building systems that are:
		-resilient
		-scalable
		-observable
		-secure by default
		-automated end-to-end
In practice, this means combining architecture patterns, infrastructure automation, CI/CD, and operations discipline.

1)What is cloud-native means:
	Cloud-native applications are designed to run well in dynamic cloud environments (public, private and hybrid) using:
		-contrianers
		-orchestration (Kubernetes/EKS)
		-microservices/API-first design
		-automated delivery
		-elastic infrastructure 

12-factor influence (high value summary):
	1.Codebase in version control
	2.Explicit dependencies
	3.Config in environment
	4.Backing services treated as attached resources
	5.Build/release/run seperation
	6.Stateless process
	7.Port bindin
	8.Concurrency via process model.
	9.Fast startup and graceful shutdown
	10. Dev/prod parity
	11. Logs as event streams
	12. Admin tasks as one-off processes.

2)Cloud service models (IaaS, Paas, SaaS)
	-IaaS: You manage VM OS/network/runtime (e.g. EC2)
	-PaaS: Provider manages platform/runtime abstraction (e.g. Elastic Beanstalk/App Serivce)
	-SaaS: You consume software managed by vendor.

DevOps impact:
	-More control in IaaS, more operational burden
	-More speed in PaaS, less low-level control

3)Core Cloud infrastructure building blocks

Compute:
-EC2/VMs
-Containers (ECS/EKS/Kubernetes)
-Serverless functions

Networking:
-VPC/Net
-subnets (public/private)
-route tables
-Internet gateway / NAT gatway
-Load balancers
-Security groups / network ACLs

Storage:
-Object storage (S3)
-Block storage (EBS)
-File storage (EFS)

Data services:
-Manages relational DBs (RDS)
-NoSQL services (DynamoDB)
-Caches (Redis/ElasticCache)

Identity and security:
-IAM users/roles/policies
-KMS key management
-secret manager / parameter store


4)Reference architecture pattern (typical web app)

```text

Internet

-> CDN (optional)

-> WAF

-> Load Balancer

-> App tier (containers/EC2)

-> Data tier (RDS/Redis)

-> Object storage (assets/backups)

  

Ops plane:

-> CI/CD pipeline

-> IaC state backend

-> Monitoring/logging/alerting

-> Secret and key management

```

  

Key objective: isolate blast radius and enforce least privilege between tiers.


5)Infrastructure as Code (IaC) in DevOps

Why IaC:
	-reproducible environments
	-auditable change history
	-safer review/ approval workflow
	-less manual drift

Common tools:
	-Terraform
	-AWS Cloudformation/CDK
	-Bicep (Azure)

Terraform example (AWS EC2)

```hcl

provider "aws" {

region = "eu-central-1"

}

  

resource "aws_instance" "app" {

ami = "ami-xxxxxxxx"

instance_type = "t3.micro"

tags = {

Name = "devops-app"

Env = "dev"

}

}

```

IaC best practices:
	-remote state + locking
	-no hardcoded secrets
	-small reusable modules
	-plan before appl
	-enforce policy checks in CI


6)Environment strategy

Recommended separation:
	-'dev'
	-'staging'
	-'prod'
Each should have:
	-separate cloud accounts/subscription when possible
	-distinct IAM boundaries
	-explicit promotion path (artifact/image based)

7)Cloud-native CI/CD pipeline blueprint

Typical flow:
	1.Commit / PR
	2. Lint + unit tests
	3. Build artifact/container
	4. Vulnerability and policy scans
	5. Push to artifact/container registry
	6. Deploy to dev automatically
	7. Run smoke/integration tests
	8. Promote to staging/prod via approval policy

Example release tag model

$$

\text{Tag} = \text{SemVer} + -ci. + \text{BuildNumber}

$$

  

Example: `2.3.1-ci.105`
Deploy by digest:
`registry/myapp@sha256:<digest>`

8)Kubernetes/ECS practical patterns

Kubernetes baseline concepts:
-Pod
-Deployment
-Service
-Ingress
-ConfigMap + Secret
-HPA (autoscaling)

Why readiness/liveness matters:
-readiness controls trafic routing
-liveness handles stuck process recovery

9)Observability: logs, metrics, traces

Three pillars:
	1.logs
	2.Metrics
	3.Traces

Practical stack examples:
	-Metrics: Prometheus
	-Dashboards: Grafana
	-Logs: Loki/ ELK/Cloudwatch Logs
	-Traces: OpenTelemetry + Tempo/Jaeger/X-Ray
	
High-value SLO indicators:
	-latency (P95/P99)
	-error rate
	-traffic rate
	-saturation (CPU/memory/queue)

Alert on user-impacting symptoms, not only infrastructure noise.

10)Security in cloud-native DevOps

Identity and success:
	-Prefer roles over long-lived access keys.
	-Enforce least privilege policies
	-Separate human and machine identities.

Secrets management
	-Use Secrets Manager / Parameter Store / Vault.
	-Never commit secrets to Git.

Network security
	-private subnets for internal services
	-ingress allow-list and WAF
	-egress restrictions where possible

Supply-chain security
	-dependency scanning (SCA)
	-image scanning
	-artifact signing
	-SBOM generation






11)Reliability and resilience patterns

Design patterns:
	-health checks
	-retries with backoff
	-circuit breaker
	-timeout budgets
	-idempotent operations
	-graceful shutdown

Multi-AZ and backup strategy:
	-run critical workloads across AZs
	-automated snapshots/backups
	-periodic restore testing

  Define:
	  -$RTO$ (recovery time objective)
	  -$RPO$ (recovery point objective)

---

  

12)Cost optimization (FinOps-aware DevOps)

  
The six steps that are important for FinOps:
1. Right-size compute.
2. Auto-scale intelligently.
3. Turn off non-prod outside working hours.
4. Use storage lifecycle policies.
5. Monitor idle resources and orphan volumes/IPs.
6. Track unit economics (cost per request/build/env).

Example checks:
	-Unattached volumes
	-Idle load balancers
	-Over-provisioned dev clusters


13)Practical AWS CLI examples for infrastructure ops

Identity and region sanity checks

```bash

aws sts get-caller-identity

aws configure list

aws ec2 describe-availability-zones --region eu-central-1

```

EC2 listing with useful filters

```bash

aws ec2 describe-instances \

--filters "Name=instance-state-name,Values=running" \

--query "Reservations[].Instances[].{Id:InstanceId,Type:InstanceType,AZ:Placement.AvailabilityZone,Name:Tags[?Key=='Name']|[0].Value}" \

--output table

```

Security group ingress example (SSH from one IP)

```bash

aws ec2 authorize-security-group-ingress \

--group-id sg-xxxxxxxx \

--protocol tcp \

--port 22 \

--cidr 203.0.113.10/32

```

ECR login/push example

```bash

aws ecr get-login-password --region eu-central-1 \

| docker login --username AWS --password-stdin <account-id>.dkr.ecr.eu-central-1.amazonaws.com

  

docker tag myapp:1.0.0 <account-id>.dkr.ecr.eu-central-1.amazonaws.com/myapp:1.0.0

docker push <account-id>.dkr.ecr.eu-central-1.amazonaws.com/myapp:1.0.0

```

14)Incident response mini-runbook (cloud production)

The seven steps that are vital for the cloud production:
	1.Detect alert and define impact scope.
	2.Check recent deploy/change/events.
	3.Validate service health endpoints.
	4.Inspect logs/metrics/traces.
	5.Mitigate quickly (rollback/scale/failover)
	6.Confirm recovery with SLO metrics.
	7.Write post-incident review and preventation tasks.

Priority order:
	1.restore service
	2.preserve evidence
	3.identity root cause
	4.automate prteventation

15)Common anti-patterns to avoid

The 8 steps for making sure to avoid:
	-Manual infrastrucutre change outside IaC
	-Shared root credentials
	-Publiclty exposed databases
	-Deploying mutable `mutable` image tags to prod
	-Missing health checks
	-No rollback plan
	-Alert without runhooks
	-No backup restore testing


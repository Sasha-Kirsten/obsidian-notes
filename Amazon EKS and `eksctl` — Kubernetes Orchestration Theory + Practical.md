
Why EKS + eksctl matters:
	Amazon EKS give you managed Kubernetes control planes, while `eksctl` give you a fast, declarative way to create and manage EKS clusters and node groups.

	For DevOps, this combination helps with:
		- faster cluster provisioning
		- standardized environments
		- safer operational workflows
		- cleaner CI/CD integration

1)EKS fundamentals (theory)

Shared responsibility model
	In EKS:
		- AWS manages Kubernetes control plane availability/patching.
		- You manages worker compute, workload security, networking design, and operations.

EKS architecture components:
	- Control plane: API server, etcd, scheduler, controllers (managed by AWS)
	- Data plane:
		- managed node groups (EC2)
		- or AWS Fargate (serverless Pods)
	- VPC networking: subnets, route tables, NAT/IGW, security groups
	- IAM integration: roles for cluster, nodes and workloads (IRSA)

Operational takeaway:
	EKS reduces control-plane burden but does not remove DevOps responsibilities for cost, security, reliability and release management.

2)`eksctl` essentials (theory)

`eksctl` is a CLI built for EKS lifecycle tasks.
Common capabilites:
	-create/delete clusters
	-create managed node groups
	-create Fargate profiles
	-enable IAM OIDC provider
	-create IAM service accounts (IRSA)

Why use `eksctl`:
	-less boilerplate then manual AWS CLI
	-reproducible YAML-based cluster config
	-safer than long one-line commands


3)Provisioning approaches in DevOps

Approaches A: `eksctl` only
	-best for quick bootstrap and learning/sandbox
	-fast iteration

Approaches B: Terraform only
	-better for large enterprise and policy-heavy IaC

Approach C: Hydrid
	-bootstrap via `eksctl`, then codify mature state in Terraform
	-common transitional pattern

4)Practical prerequisites checklist

Before creating clusters:
```bash

aws sts get-caller-identity

aws configure list

eksctl version

kubectl version --client

```

Required permission typically include:
	- EKS
	- EC2/VPC
	- IAM
	- Cloudformation
	- Auto Scaling
	- ELB

Also ensure budget awarness: EKS control plane + EC2/Fargate +NAT gatways are billable.


5)Minimal `eksctl` cluster creation example

```bash

eksctl create cluster \

--name demo-eks \

--region eu-central-1 \

--version 1.29 \

--nodegroup-name workers \

--node-type t3.medium \

--nodes 2 \

--nodes-min 1 \

--nodes-max 3 \

--managed

```

  

Verify:

  

```bash

kubectl config current-context

kubectl get nodes

kubectl get pods -A

```


6)Recommended `eksctl` config-file pattern

  

Prefer config files over long commands.

  

```yaml

apiVersion: eksctl.io/v1alpha5

kind: ClusterConfig

  

metadata:

name: demo-eks

region: eu-central-1

version: "1.29"

  

managedNodeGroups:

- name: ng-app

instanceType: t3.medium

minSize: 1

maxSize: 3

desiredCapacity: 2

privateNetworking: true

  

iam:

withOIDC: true

  

cloudWatch:

clusterLogging:

enableTypes: ["api", "audit", "authenticator"]

```

  

Create:

  

```bash

eksctl create cluster -f cluster.yaml

```

  

Why this is better:

- reviewable in PRs

- repeatable across team

- easier drift detection



7)Networking design for EKS (DevOps angle)

Managed Node Group (EC2):
	Pros:
		-full Kubernetes feature compatibility
		-daemonsets supported
		-predictable for mixed workloads
	Cons:
		-node patching/lifecycle operations still needed

Fargate:
	Pros:
		-no node management
		- good for bursty/smaller stateless workloads

	Cons:
		- fewer workload patterns
		- cost can be higher for steady heavy workloads
		-daemonset limitations

Rule of thumb:
- use EC2 node groups for core platform services
- use Fargate selectively for suitable app workloads


9)IAM and IRSA (critical for security)

Principle
Do not put static AWS credentials in Pods.

Use IRSA (IAM Roles for Service Accounts):
1. enable OIDC provider
2. create Kubernetes service account mapped to IAM role
3. grant least-privilege IAM policy

Example:

```bash
eksctl utils associate-iam-oidc-provider \
--region eu-central-1 \
--cluster demo-eks \
--approve

eksctl create iamserviceaccount \
--name app-sa \
--namespace default \
--cluster demo-eks \
--attach-policy-arn arn:aws:iam::<account-id>:policy/MyAppS3ReadOnly \
--approve
```



10)Private image pull patterns (ECR and Docker Hub)

Elastic Container Repository (ECR):
	-node typically pull via node IAM role permissions
	-optional imagePullSecret pattern also works


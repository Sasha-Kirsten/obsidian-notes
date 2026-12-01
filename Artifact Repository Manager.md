What is the Artefact repository is the source of truth for build output (JARs, Docker images, Helm charts, npm packages, Python wheels, Terraform modules, etc)

In DevOps, this is very useful for:
	-reproducible deployments
	-versioned rollback
	-supply-chain security checks
	-traceability from commit -> build -> artifact -> deployment

1) Core concepts:
Artifact:
	- A packaged build output:
		- myapp-1.4.2.jar
		- myapp-1.4.2 (container images)
		- mychart-0.3.1.tgz (Helm chart)

Repository types:
	- Hosted: your own packages/images are published here.
	- Proxy / remote cache: mirrors exernal repositories (Docker Hub, Maven Central, npm)
	- Virtual/groups: one endpoint that aggregate hosted + proxy repos.

Immutability:
	-Prefer immutable version tags/digests:
		- Good examples: '1.4.2', '2026.11.18-rc1', 'sha-<commit>'
		- Bad examples: 'latest'

2) Common tools and services

Sonatype Nexus Repository 

JFrog Artifactory

AWS Elastic Container Repository (ECR)

GitHub Container Registory (GHCR)

Harbor (OCI + security-focused)

3) End-to-end flow in CI/CD

Code Commit:
	1. CI build + tests
	2. Artifact/package creation
	3. Security scan (SCA/SAST image scan)
	4. Push artifact to repository manager
	5. Tag with semantic + commit metadata
	6. Deploy by digest/version (not floating tags)

4) AWS ECR practical workflow



5) Repository strucuture recommendation

Organize by environment and ownership:
	-team-a/dev/myapp
	-team-a/prod/myapp
	-platform/base-images/java17-runtime

For package repos:
	-'maven-releases'
	-'maven-snapshots'
	-'docker-hosted'
	-'docker-proxy'
	-'docker-group'

6) Versioning and promotion patterns

Patterns A: Rebuild per environment (less ideal)
	-Build once for dev, rebuild for production.
	-Risk: production binary may differ from the test environment
Pattern B: Build once, promote same artifact (recommended)
	- Build once in CI.
	- Promote/tag same artifact from 'dev' -> 'staging' -> 'prod'.
	- Guarantees byte-for-byte parity.



7) Security best practices

	1. Least privilege IAM/RBAC.
		-
		-
	2. No long-lived static credentials:
		-
		-
	3. Image scanning
		-
	4. Sign artifacts/image
		-Use Cosign/Sigstore for image signatures.
	5. SBOM generation
		-Attach SBOM (cyclonexDX/SPDX) per build.
	6. Block mutable production tags
		- Prevent overwriting 'prod' tags.
	7. Network controls
		-Restrict regsitry access to required principal/networks.

8) Example IAM policy idea (ECR pull-only)

9) Retention and lifecycle management

Without cleanup, registry grow fast and cost increases.

10) Reliability and disaster recovery
- Enable cross-region replication where needed.
- Backup metadata/configuration (for self-hosted repos)
- Define recovery objectives:
	- RTO (recovery time objective)
	- RPO (recovery point objective)
- Periodically test restore process.


11) Observability for artifact repos

Track:
	- pull/push success rate 
	- latency and error rates (4xx/5xx)
	- storage growth by repo
	- top consumers
	- scan findings by severity

Alert examples;
	-Push error rate > 5% for 10 minutes
	-Storage usage > 85% 
	-High/critical vulnerabilites in production-approved images.

12) Continous Integration / Continous Deploy 

Jenkins (Conceptual stages):
	1. Checkout
	2. Build + unit tests
	3. Build image
	4. Security scan
	5. Push to artifact repo
	6. Deploy by digest

GitHub Action (snippet idea):
	-name: Build Image
	  run: docker build -t $IMAGF:$TAG .

	-name: Login to ECR
	  run: aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin £ECR-REGISTRY

	-name: Push image
	  run: | 
	  docker tag $IMAGE:$TAG $ECR_REGISTRY/$IMAGE:$TAG
	  docker push $ECR_REGISTRY/$IMAGE:$TAG 


13) Deployment best practices use diagrams


14) Common problems and quick fixes

Problem: 'no basics auth credentials'
	-Cause Docker not authenticated to registry
	-Fix: rerun ECR login command and ensure correct AWS profile/region.

Problem: 'manifest unknown'
	-Cause: wrong tag/repo permissions.
	-Fix: list tags and verify repository path.

Problem: pull access denied
	-Cause missing IAM/RBAC permission.
	-Fix: grant pull-only policy to run time  role.

Problem: image exists but deployment fails
	-Cause: wrong archtecture ('amd64' vs 'arm64') or bad entrypoint. 
	-Fix: build multi-arch image with Buildx, verify startup command.


15) Multi-architecture image example

For mixed environments (Apple Silicon build machine, AMD64 servers):

docker buildv build \
	--platform linux/amd64, linux/arm64 \
	-t <registry>/myapp:1,2.0 \
	--push .

To verify the manifests:
docker buildx imagetools inspect <registry>/myapp:1.2.0


16) Governance and. compliance checklist
	- Naming Convention documented ('team/env/app')
	- Versioning policy documented (SemVer + commit SHA)
	- Production tag immutability enabled.
	- Vulnerability scan gates in CI.
	- Artifact signing policy enabled
	- SBOM generation + storage defined
	- Retention/lifecycle policies applied
	- Access reviews performed periodically
	- Incident response runbook for compromised artifact.

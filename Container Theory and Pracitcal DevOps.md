
Containers package application code, runtime, libraries, and dependencies into portable units. In DevOps, this reduces "works on my machine" issues and improves build, test and deployment consistency.

1) Core Container theory
What is a container?
	A container is a process isolated by Linux kernel features:
		-Namespaces: isolate process tree, network, mounts, users.
		-cgroups: enforce CPU/memory/IO limits.
		-Union filesystems: layer-based image storage.

Container VS Virtual Machine
	-VM: Virtualizes hardware, includes full guest OS.
	-Container: shares host kernel; lighter and faster start-up.

Open Container Initiative (OCI) model:
	Container and imaged are standardized by OCI:
		-image format
		-runtime behaviour

This would enables portability across Docker, containerd-based systems, and Kubernetes.

2) Images, layers and registries

Image basics:
	An image is an immutable template made of layers.

Typical layer flow:
	- Base image ('ubuntu', 'node', 'python')
	- Dependencies install
	- App source copy
	- Runtime command

Tagging best practice:
	Avoid only 'latest'; use versioned + traceable tags:
		- '1.3.2'
		-  '1.3.2-<gitsha>'
		-  'main-<buildnum>'

Digest pinning:
	Use digests in production deployments:
		'myrepo/myapp@sha256:<digest>'
	This guarantees exact binary identity.


3) Dockerfile essentials

Minimal Node.js examples

	```dockerfile
		FROM node:20-alpine
		WORKDIR /app
		COPY package*.json ./
		RUN npm ci --omit=dev
		COPY . .
		EXPOSE 3000
		CMD ["node", "app.js"]
```

Java multi-stage example

```dockerfile


```


.dockerignore example

```text

```



4) Build, run, inspect workflow

Build: docker build -t myapp:1.0.0

Run: docker run -d --name myapp -p 8080:8080 myapp:1.0.0


Observe: 
	- docker ps 
	- docker logs -f myapp
	- docker inspect myapp

Exec for debugging: docker exec -it myapp sh



5) Volumes and persistance

Default bridge network
	Containers can communicate by IP on the same Docker network.

User-defined bridge (recommended):
	Better DNS/service-name resolution:
		- docker network create app-net
		- docker run -d --name mongodb --network app-net mongo:7
		- docker run -d --name api --network app-net -e DB_HOST=mongodb mapp:1.0.0

6) Volumes and persistance

Types:
    - Named volumes: recommended for persistance app data
    - Bind mounts: great for local dev
    - tmpfs: ephemeral memory-backed

Example named volume:
	- docker volume create postgres_data
	- "docker run -d --name pg \ 
	-e POSTGRES_PASSWORD=secret \
	-v postgres_data:/var/lib/postgresql/data \
	 postgres:16 "

Backup example:
	docker run --rm \
	-v postgres_data:/source \
	-v $PWD:/backup \
	 alpine tar czf /backup/postgres_data_backup.tgz -C /source .


7) Docker Compose pratical patterns

Multi-container stack example:
``` yaml


```



Useful Compose commands:
```bash


```


8) Security best practices
	1. Use minimal base images ('alpine', distroless when appropriate).
	2. Do not run as root in containers.
	3. Scan images for vulnerabilities.
	4. Store secrets outside image (env/secret manager)
	5. Pin dependency and base image versions.
	6. Sign images and verify provenance where possible. 

Run as non-root example:
```dockerfile

```

9) Resource limits and reliability
	Container without limits can starve  host resources.



10) Logging and obserability

Logs:
	- 'docker logs -f <container>' for live troubleshooting
	- Prefer structured JSON logs form applications.

Metrics and monitoring path:
	Container metrics can be collected by:
		-cAdvisor
		-node-exporter
		-Prometheus
		-visualized in Grafana

DevOps workflow:
	'Container runtime metrics + app metrics + alerting rules'


11) CI/CD container pipeline blueprint

	 1. Build Image
	 2. Run unit/integration tests
	 3. Scan image (high/critical fail gate)
	 4. Tag image with version + commit SHA 
	 5. Push to registry (ECR/GHCR/Artifactory)
	 6. Deploy by digest
	 7. Smoke test + rollback strategy

Example pseudo-commands:
	docker build -t myapp:$VERSION .
	docker tag myapp:$VERSION $REGISTRY/myapp:$VERSION
	docker push $REGISTRY/myapp:$VERSION
	DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' $REGISTRY/myapp:$VERSION)
	echo "Deploy using: $DIGEST"

12) Multi-architecture builds (important on Apple Silicon)

If build host is ARM64 but target environment is AMD64, use Buildx:
	docker buildx build \
	-- platform linux/amd64, linux/arm64 \
	-t $REGISTRY/myapp:1.0.0 \
	--push .

Inspect supported platform: docker buildx imagetools inspect $REGISTRY/myapp:1.0.0



13) Common failure cases and fixes

'port is already allocated'
	- Another process/container uses same port.
	- Fix: free port or map another host port.

'manifest unknown'
	- Wrong tag/repository path
	- Fix: verify registry/tag spelling

'exec format error'
	- Architecture mismatch ('amd64' image on arm64 host)
	- Fix: build multi-arch image

Container exits immediately:
	- Crash on startup or wrong command
	- Fix: inspect logs and image 'CMD'/'ENTRYPOINT'

Data loss after restart:
	- Missing volume mount
	- Fix: attach named volume to data directory







1) Why Container Security Matters
	Containers provide isolation, but they are not magic:
	- Containers share the host kernel
	- A Vulnerability in your image is a vulnerability in production
	- Misconfigured containers can expose the host
	- Running as root in a container is dangerous
	"Just because it is in a container does not mean it is secure. Defense in depth still applies."
	Two areas to focus on:
	1. Image Security: What goes INTO your image
	2. Runtime security: How containers are RUN
2) Running as NOn-Root
	By default, containers run as root. This is a security risk.
	1) The Problem
		Command: docker run nginx:1.28
		##Inside the container, nginx master process runs as root.

		If an attacker escapes the container, they are root on the host (in some configurations).
	2) The Solution: USER Instruction
		The official nginx image includes a nginx user. We can use it:
		```
		FROM nginxinc/nginx-unprivileged:1.28
		
		# Already runs as non-root (UID 101)
```
		```
```
		FROM ubuntu:24.04
		
		RUN apt-get update && apt-get install -y nginx && \
		    rm -rf /var/lib/apt/lists/*
		
		# Create non-root user
		RUN useradd --create-home appuser
		
		# Switch to non-root user
		USER appuser
		
		CMD ["nginx", "-g", "daemon off;"]
```
``
	3) Try It: Non-Root nginx
		The official nginx image runs as root by default. You can not just add --user nginx because the nginx user lacks permissions for cache directories.
		Instead, use the official unprivileged nginx image: 
``` 
##Run default nginx (runs as root)
docker run -d --name root-nginx nginx:1.28
docker exec root-nginx whoami
##Output: root

docker rm -f root-nginx

##Run unprivileged nginx (runs as non-root by default)
docker run -d --name safe-nginx nginxinc/nginx-unprivileged:1.28
docker exec safe-nginx whoami
##Output: nginx

docker rm -f safe-nginx
```
``
	The nginxinc/nginx-unprivileged image is pre-configured to run as UID 101 (nginx user) with proper permissions.
	"Use unprivileged base images when available. Build your own non-root setup when needed."
3) Multi-Stage Builds
	Multi-stage produce smaller, more secure images by separating build-time dependencies from runtime.
	1) Concept
		Use one stage to build/prepare, another stage to run. Only the final stage becomes your image.
		```
		##Stage 1: Build
		FROM ubuntu:24.04 AS builder
		## ... install build tools, generate files ...
		##Stage 2: Runtime
		FROM nginx:1.28
		COPY --from=builder /build/output /usr/share/nginx/html
		```
	2) Practical Example: Bash Generate HTML, nginx Server It
		Let's create a status page generator that runs at build time, then serve the result with nginx.
		Create generate-status:
		```
		#!/bin/bash
		#Generate a statis HTML status page
		cat << EOF
		<!DOCTYPE html>
		<html>
		<head><title>System Status </title></head>
		<body>
		<h1>System Status</h1>
		<p>Generated: $(date)</p>
		<p>Hostname:$(hostname)</p>
		</body>
		</html>
		EOF
		```
	Create Dockerfile:
	```
	#Stage 1: Generate HTML
	FROM ubuntu:24.04 AS builder
	WORKDIR /build
	COPY generate-status .
	RUN chmod +x generate-status && ./generate-status > index.html
	
	#Stage 2: Serve with nginx (unprivileged)
	FROM nginxinc/nginx-unprivileged:1.28
	COPY --from=builder /build/index.html /usr/share/nginx/html/index.html
	EXPOSE 8080
	```
	1) Try It
		```
		#Build the image
		docker build -t status-page:1.0.0 .
		#Run it (unprivileged nginx uses port 8080)
		docker run -d -p 8080:8080 --name status status-page:1.0.0
		#Test it
		curl localhost:8080
		#For viewing in the browser, you may need a port-forward if your machine is not running in the same network
		ssh -L 8080:localhost:8080 cato 
		#Clean up
		docker rm -f status
		```
	The final image only contains nginx and the generated HTML - no bash, no build script.
	2) Why this Matters
		Many DevOps tools (kubectl, docker, terraform) use multi-stage builds with Go to produce tiny images. The same principle applies: separate what you need to build from what you need to run.
4) Choosing Base Images
	Your base image is the foundation. Choose wisely.
	1) nginx Variants
		The official nginx image comes in several variants:
		```
		 #Standard (Debian-based)
		 docker pull nginx:1.28
		 #Alpine-based(smaller)
		 docker pull nginx:1.28-alpine
		```
		Use nginx:1.28-alpine when image size matters. Use nginx:1.28 when you need Debian compatibility.
	2) Alpine Linux
		Very popular for small image:
		```
		FROM alpine:3.20
		RUN apk add --no-cache bash curl
		```
		Pros:
		- Tiny (~5-7MB base)
		- Has package manager (apk)
		- Good for many use cases
		Cons:
		- Uses musl libc (not glibc) - some compatability issues
		- Some packages unavailable or behave differently
		- Debugging can be harder (different tools)
5) Best Practices Checklist
	1) Image Security 
		 - Use specific image tags (not latest)
		 - Run as non-root user
		 - Use multi-stage builds to minimize image size
		 - Choose minimal base images (slim, alpine, distroless)
		 - Do not install unnecessary packages
		 - Scan images for vulnerabilities 
	2) Dockerfile Practices
		- Pin versions for base images and packages
		- Order instructions form least to most frequently changed
		- Combine RUN commands to execlude unnecessary files
		- Use .dockerignore to exclude unnecessary files
		- Do not store secrets in images ( use runtime injections)
		- Add HEALTHCHECK for production images
	3) Never Include in Images
		- API keys or passwords
		- Private SSH keys
		- .env files with secrets
		- AWS credentials
		- Database connection strings with passwords
		"Treat your image as public. If it leaked, would you be compromised?"


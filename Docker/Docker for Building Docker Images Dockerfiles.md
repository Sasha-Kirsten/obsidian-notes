

1) What is a Dockerfile?
	A Dockerfile is a text file containing instructions to build a container image. Think of it as a recipe:
	FROM ubuntu:24.04          # Start with Ubuntu
	RUN apt-get update && apt-get install -y curl  # Install packages
	COPY greet /app/           # Copy files in
	CMD ["/app/greet"]         # Default command

	Each instruction creates a layer in the image.
2) Your First Dockerfile
	Create a simple bash script:
	Command: mkdir myapp && cd myapp
	Create greet:
	##!/bin/bash
	Command: echo "Hello from my container!"
	Make it executable: 
	Command: chmod +x greet
	Create 'Dockerfile':
	FROM ubuntu:24.04
	
	WORKDIR /app
	
	COPY greet .
	
	CMD ["./greet"]

	Build the image:
	Command: docker build -t myapp:1.0.0 .
	- -t myapp:1.0.0 : Tag the image with name and version.
	- . : Use current directory as build context
	Run it: 
	Command: docker run myapp:1.0.0
	Output: Hello from my container!
	"Dockerfile + source code = reproducible, portable application."
3) Core Dockerfile Instructions
	1) FROM - Base Image
		Every Dockerfile starts with FROM. It is your starting point.
		FROM ubuntu:24.04 ##Full-featured Linux
		FROM debian:bookworm-slim ##Smaller Debian
		FROM alpine:3.20 ##Minimal (~5MB)]
		FROM scratch ## Empty, for static binaries
		Always use specific tag, not latest.
	2) RUN - Execute Commands
		Run commands during the build process.
		##Install packages
		Command: RUN apt-get update && apt-get install -y curl
		##Create directories
		Command: RUN mkdir -p /app/data
		##Download files
		Command: RUN curl -o /app/file.txt https://example.com/file.txt
		Each RUN create a new layer. Combine related commands:
		# Bad: 3 layers
		RUN apt-get update
		RUN apt-get install -y curl
		RUN apt-get clean
		
		# Good: 1 layer
		RUN apt-get update && \
		    apt-get install -y curl && \
		    apt-get clean
	3) Bundling Dependencies 
		Containers must include everything the application needs.
		Unlike your laptop, a container image starts minimal - if you need it, you must install it.
		Try it: See what happens when a dependency is missing.
		##Install curl without CA certificate - try HTTPS
		Command: docker run --rm ubuntu:24.04 bash -c "
			apt-get update &&
			apt-get install -y --no-install-recommends curl &&
			curl https://example.com
			"
		This fils with a certificate error:
		curl: (77) error setting certificate file: /etc/ssl/certs/ca-certificate.crt
		Now add the missing dependecny:
		##Install curl with CA certificate - HTTPS works
		Command: docker run --rm ubuntu:24.04 bash -c "
					apt-get update &&
					apt-get install -y --no-install-recommends curl ca-certificates &&
					curl https://example.com
					"
		This succeeds. The lesson:containers bundle all dependencies explicitly. Nothing is assumed to exist.
	4) COPY - Copy Files
		Copy files from build context into the image.
		##Copy single file
		COPY start /app/
		##Copy directory contents
		COPY scripts/ /app/scripts/
		##Copy multiple files
		COPY config json data.json /app/
		##Copy with a different name
		COPY config.prod.json /app/config.json
	5) WORKDIR - Set Working Directory
		Sets the working directory for subsequent instructions.
		Command: 
		```
		WORKDIR /app
		##Now these happen in /app
		COPY . .
		RUN chmod +x start
		CMD ["./start"]
		```
		Better than RUN cd /app because it persists.
	6) ENV - Environment Variables
		Set environment variables available at runtime.
		```
		ENV APP_NEW=production
		ENV PORT=8080
		ENV LOG_LEVEL=info
		```
	7) EXPOSE - Document Ports
		Documents which ports the application uses. Does not actually publish them.
		```
		EXPOSE 8080
		EXPOSE 443
		```
		You still need -p when running:
		Command: docker run -p 8080:8080 myapp
	8) CMD - Default Command
		The command to run when a container starts.
		```
		##Exec form (preferred)
		CMD ["./start"]
		##Shell form
		CMD ./start
		```
		Can be overridden at runtime:
		Command: docker run myapp ./other-script
	9) ENTRYPOINT - Fixed Command
		Like CMD, but harder to override. Good for containers that should always run a specific executable.
		Example: A backup tool container.
		Create backup:
		```
		#!/bin/bash
		case "$1" in
			create) echo "Creating backup...";;
			restore) echo "Restoring from backup...";;
			list) echo "Listing backups...";;
			*) echo "Usage: backup {create|restore|list}";;
		esac
		```
		Create Dockerfile:
		```
		FROM ubuntu:24.04
		WORKDIR /app
		COPY backup
		RUN chmod +x backup
		ENTRYPOINT ["./backup"]
		CMD ["list"]
		```
		Command: docker build -t backup:1.0.0 .
		Command: docker run backup:1.0.0         ##Runs: ./backup list
		Command: docker run backup:1.0.0 create.  ##Runs: ./backup create
		Command: docker run backup: 1.0.0 restore   ##Runs: ./backup restore

		The container IS the backup command. Arguements you pass become arguments to the entrypoint.
		To get a shell, you must override the entrypoint:
		Command: docker run backup:1.0.0 bash
		Command: docker run --entrypoint bash backup:1.0.0  
		Command: docker run -it --entrypoint bash backup:1.0.0

		Rule of thumb: Use CMD for most applications.
		Use ENTRYPOINT when the container IS the command.
4) Understanding Layers and Caching
	Each instructions create a layer. Docker caches layers to speed up builds.
	1) How Caching works
		```
		FROM ubuntu:24.04            ##Layer 1
		RUN apt-get update           ##Layer 2
		RUN apt-get install -y curl  ##Layer 3
		WORKDIR /app                 ##Layer 4
		COPY . .                     ##Layer 5
		CMD ["./start"]              ##Layer 6
		```
	2) Cache Invalidation
		When a layer changes, all subsequent layers rebuild.
		```
			##Bad: Any code change reinstalls packages
			COPY . .
			RUN apt-get update && apt-get install -y curl jq
			
			##Good: Packages install early, only reinstalls when Docker
			RUN apt-get update && apy-get install -y curl jq
			COPY . .
		```
		"Order your Dockerfile from least frequently changed to most frequently changed."
	1) Viewing Layers
		Command: docker history myapp:1.0.0
		Output:
		```
IMAGE          CREATED        CREATED BY                                      SIZE
a1b2c3d4e5f6   2 minutes ago  CMD ["./start"]                                 0B
b2c3d4e5f6g7   2 minutes ago  COPY . .                                        1.5kB
c3d4e5f6g7h8   5 minutes ago  RUN apt-get install -y curl jq                  15MB
...
		```
5) The Build Context
	When you run docker build, Docker sends the build context (the directory you specify) to the Daemon.
	```
	docker build -t myapp .
	##                    ^ build context is current directory 
	```
	1) .dockerignore
		Exclude files from the build context with .dockerignore:
		```
		##.dockerignore
		.git/
		*.log
		.env
		Dockerfile
		.dockerignore
		*.swp
		*~
		```
		Why it matters:
		- Faster builds (less data to send)
		- Smaller images (excluded files cannot be COPYed)
		- Security (do not accidentally include secrets)
6) Practical Example
	Bash Application with Dependencies
	```
	FROM ubuntu:24.04
	##Install dependencies
	RUN apt-get update && \
		apt-get install -y --no-install-recommends curl jq && \
		rm -rf /var/lib/apt/lists/*
	WORKDIR /app
	##Copy scripts
	COPY start process .
	RUN chmod +x start process
	CMD ["./start"]
	```
	This pattern works for most shelled-based applications:
	1. Start with ubuntu (or another base)
	2. Install system packages you need
	3. Copy your scripts
	4. Make them executable
	5. Set the default command
7) Building and Tagging
	1) Basic Build
		Command: docker build -t myapp .
	2) With Specific Tag
		Command: docker build -t myapp:1.0.0 .
		Command: docker build -t myapp:latest .
	3) Multiple Tags
		Command: docker build -t myapp:1.0.0 -t myapp:latest .
	4) Specify Dockerfile Location
		Command: docker build -f Dockerfile.prod -t myapp:prod .
	5) Build Arguments
		Pass variables at build time:
		```
		ARG UBUNTU_VERSION=24.04
		FROM ubuntu:${UBUNTU_VERSION}
		ARG APP_VERSION=1.0.0
		ENV APP_VERSION=£{APP_VERSION}
		```
	6) No Cache
		Force rebuild all layers:
		Command: docker build --no-cache -t myapp .
8) Tagging Best Practices
	1) Use Semantic Versioning
		Command: docker build -t myapp:1.0.0 .  ## Points to latest 1.0.0
		Command: docker build -t myapp:1 .        ## Points to latest 1.x.x
	2) Include Git Commit
		Command: docker build -t myapp:$(git revp-parse --short HEAD) .
	3) Never Rely on Latest
		##Bad: What version is this?
		Command: docker pull myapp:latest
		##Good: Explicit version
		Command: docker pull myapp:1.2.3
	4) Tag for Registries
		##For Docker Hub
		Command: docker build -t username/myapp:1.0.0 .
		##For other registries
		Command: docker build -t ghcr.io/username/myapp:1.0.0 .
		Command: docker build -t regsitry.example.com/myapp:1.0.0 .
9) Pushing to GitHub Container Regsitry
	GitHub Container Registry (ghcr.io) lets you store container images alongside your code.
	1) Create a Personal Access Token
		1. Go to GitHub -> Settings -> Developer settings -> Personal access tokens -> Tokens (classic)
		2. Click "Generate new token (classic)"
		3. Select scopes:
			- write:packages (upload and download images)
			- delete:packages (optional, to remove images)
		4. Copy the token
	2) Login to ghcr.io
		##Store your token (do not commit this!)
		Command: export=ghp_xxxxxxxxxxx
		##Login
		Command: echo $CR_PAT | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin 
		Command: echo $CR_PAT | docker login ghcr.io -u SashaKirsten --password-stdin
		Output: Login Succeeded
	3) Tag and Push
		Image format: ghcr.io/OWNER/IMAGE_NAME:TAG
		##Tag your local image for ghcr.io
		Command: docker tag backup:1.0.0 ghcr.io/yourusername/backup:1.0.0
		##Push to registry 
		Command: docker push ghcr.io/yourusername/backup:1.0.0
	4) Build and Push
		Command: docker build -t ghcr.io/yourusername/backup:1.0.0 .
		Command: docker push ghcr.io/yourusername/backup:1.0.0 
	5) Verify Your Image
		##Pull your image on another machine
		Command: docker pull ghcr.io/yourusername/backup:1.0.0
		##Run it
		Command: docker run ghcr.io/yourusername/backup:1.0.0 create
	"Push to ghcr.io to share images with your team or deploy from CI/CD."
10) Dockerfile Instructions Reference

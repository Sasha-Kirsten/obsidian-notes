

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
	1) Bundling Dependencies 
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
	2) COPY - Copy Files
		Copy files from build context into the image.
		##Copy single file
		COPY start /app/
		##Copy directory contents
		COPY scripts/ /app/scripts/
		##Copy multiple files
		COPY config json data.json /app/
		##Copy with a different name
		COPY config.prod.json /app/config.json
					
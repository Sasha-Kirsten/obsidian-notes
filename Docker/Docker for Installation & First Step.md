

1) Installing Docker
	We will use Docker Engine directly:
	## curl -fsSL https://get.docker.com | sh
	##Add yourself to docker group (avoids sudo)
	sudo usermod -aG docker $USER
	## Log out and back in for group change to take effect

	1) Verify Installation
		Command: docker version
		You should see Client and Server versions. If you only see Client, Docker daemon is not running.
		You should see Client and Server versions. If you only see Client, Docker daemon is not running.
		Command: docker info
		Shows detailed information about your Docker installation.
2) Your First Container
	Command: docker run hello-world
	What just happend?
	Output:
	Unable to find image 'hello-world:latest' locally
	latest: Pulling from library/hello-world
	...
	Hello from Docker!
	This message shows that your installation appears to be working correctly.
	Docker:
	1. Looked for hello-world image locally - did not find it
	2. Pulled it from Docker Hub (the default registry)
	3. Created a container from the image
	4. Started the container
	5. Container ran, printed message, exited
	"One command did five things. That is the Docker experience."
3) Docker Hub and Images
	Docker Hub (hub.docker.com) is a public registry with thousands of images.
	1) Find Images
		##Search from command line
		Command: docker search nginx
		Or browse Docker Hub in your browser. 
		Look for:
		- Official Images: Maintained by Docker, verified, trustworthy
		- Verified Publisher: From known companies
		- Stars and pulls: Popularity indicators
	2) Pulling Images
		##Pull without running 
		docker pull nginx
		##Pull specific version (tag)
		Command: docker pull nginx:1.28
		##Pull specific variant
		Command: docker pull nginx:1.28-alpine
		**Always specify a tag in production. The latest tag changes over time.**
	3) Listing Local Images
		Command: docker images
		Output:
		REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
		nginx         1.28      a6bd71f48f68   2 weeks ago    187MB
		hello-world   latest    d2c94e258dcb   9 months ago   13.3kB
4) Running Containers
	1) Basic Run
			Command: docker run nginx
			This runs nginx in the foreground. You will see logs but can not use your terminal. Press Ctrl+C to stop.
	2) Detached Mode (-d)
			Command: docker run -d nginx
			Runs in the background. Returns a container ID and gives you your terminal back.
			Output: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6
			View the running container:
			Command: docker ps
	3) Naming Containers (-name)
			Command: docker run -d --name webserver nginx
			Without --name, Docker generates random names like quirky_galileo. Named container are easier to manage.
	4) Viewing Running Containers
			Command: docker ps
			Output:
			CONTAINER ID   IMAGE   COMMAND                  STATUS          PORTS     NAMES
			a1b2c3d4e5f6   nginx   "/docker-entrypoint.…"   Up 2 minutes    80/tcp    webserver
	5) Viewing All Containers (including stopped)
			Command: docker ps -a
			Show containers in any state: running, exited, created.
5) Interactive Containers
		Some containers are meant to be interactive - you want a shell inside.
	1) The -it Flags
			Command: docker run -it ubuntu bash
			- -i (interactive): Keep STDIN open
			- -t (tty): Allocate a pseudo-terminal
			Together, -it gives you an interactive shell session.
			Output:
			root@a1b2c3d4e5f6:/# ls
			bin  boot  dev  etc  home  lib  ...
			root@a1b2c3d4e5f6:/# cat /etc/os-release
			PRETTY_NAME="Ubuntu 22.04.3 LTS"
			root@a1b2c3d4e5f6:/# exit
			When you exit, the container stops (the shell was the main process).
	2) Auto-Remove on Exit (-rm)
			Command: docker -it --rm ubuntu bash
			The --rm flag removes the container when it exits. Useful for throwaway containers.
			"Use --rm for quick tests. Otherwise you will accumulate stopped containers."
6) Port Publishing (-p)
		Containers have their own network. To access a containerized service from your host:
		Command: docker run -d -p 8080:80 nginx
		Format: -p HOST_PORT:CONTAINER_PORT
		- Traffic to localhost:8080 on your machine
		- Gets forwarded to port 80 inside the container
		Command: curl localhost:8080
		You will see the nginx welcome page HTML.
	1) Multiple Ports
			Command: docker run -d -p 8080:80 -p 8443:443 nginx
	2) Random Host Port
			Command: docker run -d -p 80 nginx
			Command: docker ps ##Shows assigned port
7) Environment Variables (-e)
		Many containers are configured through environment variables.
		Command:
		```
		docker run -d \
		  --name mydb \
		  -e POSTGRES_PASSWORD=secretpassword \
		  -e POSTGRES_USER=myuser \
		  -e POSTGRES_DB=myapp \
		  postgres
		```
		The postgres images reads these variables to configure the database.
	1) From a File (-env-file)
			# Create .env file
			echo "POSTGRES_PASSWORD=secret" > db.env
			echo "POSTGRES_USER=myuser" >> db.env
			
			# Use it
			docker run -d --env-file db.env postgres
			Never put passwords in command history. Use --env-file or secrets management.
8) Viewing logs
		```
		# View logs
		docker logs webserver
		
		# Follow logs (like tail -f)
		docker logs -f webserver
		
		# Last 100 lines
		docker logs --tail 100 webserver
		
		# With timestamps
		docker logs -t webserver
		```
		Press `Ctrl+C` to stop following logs.
9) Cleaning Up
	1) Stop a Container
		Command: docker stop webserver
		Sends SIGTERM, waits then SIGKILL. Container stops but remains on disk.
	2) Remove a Container
		Command: docker rm webserver
		Must be stopped first (or use -f to force)
	3) Stop and Remove in One
		Command: docker rm -f webserver
	4) Remove all stopped Containers
		Command: docker container prune
	5) Remove an Image
		Command: docker rmi nginx:1.28
		Can't remove if containers (even stopped) are using it.
	6) Remove unused Images
		Command: docker image prune
		Remove "dangling" images (untagged, unused).
	7) Nuclear Option: Clean Everything
		Command: docker system prune -a
		Remove all stopped containers, unused networks, unused images. Use with caution.


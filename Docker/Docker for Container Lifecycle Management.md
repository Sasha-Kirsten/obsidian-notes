
1) Container States
	A container can be in several states:
	1) Viewing Container States
		##Only running containers
		Command: docker ps
		##All containers (any state)
		Command: docker ps -a

		Output:
		```
		CONTAINER ID   IMAGE     STATUS                     NAMES
		a1b2c3d4e5f6   nginx     Up 2 hours                 web
		b2c3d4e5f6g7   ubuntu    Exited (0) 5 minutes ago   test
		c3d4e5f6g7h8   redis     Created                    cache
		```
		The status column shows the current state.
	2) Run VS Exec VS Attach
		This is one of the most important distinctions to understand.
		1) docker run - Create NEW Container
			Command: docker run -it ubuntu bash
			- Creates a new container from an image
			- Starts it with the specified command
			- Every run creates a new container
		2) docker exec - Run in Existing Container
			##First, start a container
			Command: docker run -d --name mycontainer nginx
			##Then exec into it
			Command: docker exec -it mycontainer bash
		3) docker attach - Connect to EXISTING 
			Command: docker attach mycontainer
			- Connects to the main process (PID 1) of a running container
			- Shares the same STDIN/STDOUT
			- Dangerous: Ctrl+C may stop the container.
			"Use exec to get a shell. Use attach only when you need to interact with the main process."
		Comparison
			CommandCreates Container?Creates Process?Typical Use`run`YesYes (main process)Start something new`exec`NoYes (additional)Debug running container`attach`NoNo (connects to existing)Interact with main process
		Practical Example
			##Start nginx in background 
			Command: docker run -d --name web nginx
			##This runs a new shell process inside the running container
			Command: docker exec -it web bash
			root@a1b2c3:/# ps aux
			USER       PID  COMMAND
			root         1  nginx: master process
			root        30  bash          # <-- our exec session
			root@a1b2c3:/# exit           # Just exits bash, nginx keeps running
			##This attaches to nginx's main process
			Command: docker attach web
			##Now we see nginx output
			##Ctrl+C would STOP nginx!
			##Use Ctrl+P, Ctrl+Q to detach without stopping
	3) Common Exec Patterns
		1) Get a Shell
			##Bash (if available)
			Command: docker exec -it mycontainer bash
			##Shell (almost always available)
			Command: docker exec -it mycontainer sh
		2) Run a Single Command
			##Check environment
			Command: docker exec mycontainer env
			##List files
			Command: docker exec mycontainer ls -la /app
			##Check processes 
			Command: docker exec mycontainer ps aux
			##Test network
			Command: docker exec mycontainer ping -c 3 google.com
		3) Run as Different User
			Command: docker exec -u root mycontainer whoami
			Command: docker exec -u 1000 mycontainer id
		4) With Environment Variables
			Command: docker exec -e DEBUG=true mycontainer ./myscript
	4) Starting and Stopping
		1) Stop (Graceful)
			Command: docker stop mycontainer
			1. Sends SIGTERM to main process
			2. Waits 10 seconds (configurable with -t)
			3. Sends SIGKILL if still running
		2) Kill (Immediate)
			Command: docker kill mycontainer
			Sends SIGKILL immediately. Use when container won't stop gracefully.
		3) Start (Stopped Container)
			Command: docker start mycontainer
			Starts a previously stopped container. Data in the container layer persists.
		4) Restart
			Command: docker restart mycontainer
			Equivalent to stop then start.
		5) Difference Between Run and Start
			##Creates New container, runs it 
			Command: docker run nginx
			##Starts Existing stopped container
			Command: docker start mycontainer
	5) Restart Policies
		What happens when a container crashes or the Docker daemon restarts?
		1) Setting Restart Policy
			Command: docker run -d --restart=always nginx
		2) Options
			PolicyBehavior`no`Never restart (default)`on-failure`Restart only if exit code is non-zero`on-failure:3`Restart on failure, max 3 attempts`always`Always restart, including on daemon start`unless-stopped`Like always, but not if manually stopped
		3) Practical Usage
			##Database should always run
			Command: docker run -d --restart=always --name postgres prostgres:16
			##Web server should survive rebots
			Command: docker run -d --restart-unless-stopped --name web nginx
			##One-off job, retry on failure 
			Command: docker run -d --restart=on-failure:5 --name worker myworker
		4) Updating Restart Policy
			Command: docker update --restart=always mycontainer

			""Use unless-stopped for services. It restarts on crash and reboot, but respects manual stops.
	6) Inspecting Containers
		1) Full Details
			Command: docker inspect mycontainer
			Return JSON with everything: network, mounts, config, state.
		2) Specific Fields
			##Get IP address
			Command: docker inspect -f '{{.NetworkSettings.Network.bridge.IPAddress}}' mycontainer
			##Get Status
			Command: docker inspect -f '{{.State.Status}}' mycontainer
			##Get environment variables
			Command: docker inspect -f '{{.Config.Env}}' mycontainer
		3) Resource Usage
			##Live stats
			Command: docker stats
			##One-time snapshot
			Command: docker stats --no-stream
			Output:
			```
			CONTAINER ID   NAME   CPU %   MEM USAGE / LIMIT     MEM %
			a1b2c3d4e5f6   web    0.00%   7.43MiB / 7.77GiB     0.09%
			```
	7) Volumes for Persistent Data
		Container filesystem are ephemeral - when the container is removed, data is lost.
		1) The Problem
			##Run a container, create a file
			Command: docker run -d --name mybox alpine sleep 3600
			Command: docker exec mybox sh -c "echo 'important data' > /tmp/myfile.txt"
			Command: docker exec mybox cat /tmp/myfile.txt ##Shows: important data
			##Remove and recreate
			Command: docker rm -f mybox
			Command: docker run -d --name mybox alpine sleep 3600
			Command: docker exec mybox cat /tmp/myfile.txt ##Error: No such file
			The file is gone. Container filesystems do not survive removal.
		2) The Solution: Volumes
			##Create a named volume
			Command: docker volume create mydata
			##Use it - mount volume to /data inside container
			docker run -d \
			 --name mybox \
			 -v mydata:/data \
			 alpine sleep 3600
			##Create a file in the mounted volume
			Command: docker exec mybox sh -c "echo 'important data' > /data/myfile.txt"
			##Create a file in the mounted volume
			Command: docker exec mybox sh -c "echo 'important data' > /data/myfile.txt"
			##Remove and recreate with same volume
			Command: docker rm -f mybox
			Command: docker run -d \
						--name mybox \
						-v mydata:/data \
						alpine sleep 3600
			##File survives!
			Command: docker exec mybov cat /data/mtfile.txt ##Shows: important data

			Data in volumes persists even when containers are removed.
		2) Volume Commands
			##List volumes
			Command: docker volume ls
			##Inspect volume inspect mydata
			##Remove a volume
			Command: docker volume rm mydata
			##Remove unused volumes
			Command: docker volumes prune
		3) Bind Mounts (Host Directory)
			##Mount current directory into container
			Command: docker run -it \
						-v $(pwd):/app \
						--name dev \
						ubuntu:24.04 bash
			- Changes on how appear in container
			- Changes in container appear on host
			- Useful for development (edit on host, run in container)
		4) Volume vs Bind Mount
			FeatureVolumeBind MountManaged byDockerYouLocationDocker’s data directoryAnywhere on hostBackup`docker volume` commandsNormal file toolsUse casePersistent data (DBs)Development, config
	8) Cleanup Commands
		1) Remove Stopped Containers
			##Single container
			Command: docker rm mycontainer
			##All stopped containers
			Command: docker container prune
		2) Remove Images
			##Single image
			Command: docker rmi nginx:1.28
			##Unused images
			Command: docker image prune
			##All unused images (not just dangling)
			Command: docker image prune -a
		3) Remove Volumes
			##Single volume
			Command: docker volume prune
			##Unused volumes
			Command: docker volume prune
		4) Remove Everything
			##All unused data (careful!)
			Command: docker system prune
			##Including volumes and all images (very careful!)
			Command: docker system prune -a --volumes
		5) Disk Usage
			Command: docker system df
			Output:
			TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
			Images          5         2         2.15GB    1.2GB (55%)
			Containers      3         1         62B       62B (100%)
			Local Volumes   2         1         100MB     50MB (50%)
			
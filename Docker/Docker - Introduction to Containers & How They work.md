
1) The Problem Containers Solve
	Before containers, deploying software was painful:
	1) The Development Problem:
		- "It works on my machine" - the most dreaded phrase in software
		- New team member joins: spend a day installing dependencies
		- Different developers have different versions of everything
		- Mac vs Linux vs Windows environments behave differently
	2) The Deployment Problem:
		- Build your app, then SSH into a server
		- Install the right runtime version
		- Install the right libraries
		- Configure everything correctly
		- Hope nothing conflicts with what's already there
		- Repeat for every server
		"Containers took this whole complex sequence of events and turned it into a single command"
		With containers:
		- Development setup: docker run and you are ready
		- Deployment: same container runs everywhere
		- "Works on my machine" becomes "works in my container" - which works everywhere
2) The Evolution of Virtualization
	Understanding how we got here helps understand why containers matter.
	1) Bare Metal(The old days)
		Applications run directly on physical hardware.
		Problems:
	2) Virtual Machines (The Improvement)
		A hypervisor creates virtual machines, each with its own OS.
		Improvements:
		- No more dependency conflicts - each VM isolated
		- Better utilization - carve up big servers into smaller VMs
		- Smaller blast radius - one VM crashing doesn't affect others
		- Faster provisioning - minutes, not days (think AWS EC2)
		Remaining Problems:
		- Each VM runs a complete OS - gigabytes of overhead
		- Startup time still minutes (booting an OS)
		- Heavy resource usage - each OS consumes CPU/memory
	3) Containers(Where We Are Now)
		Containers share the host OS kernel. No guest OS per container.
		Improvements over VMs:
		- Lightweight: Megabytes, gigabytes
		- Fast startup: Seconds, not minutes
		- Better utilization: Pack many more containers than VMs
		- Development friendly: Light enough to run on your laptop
		Trade-Off:
		- Less isolation than VMs (shared Kernel)
		- Linux containers only run on Linux (or a Linux VM on Mac/Windows)
3) Containers vs Virtual Machines
	"Containers are light enough that we actually use them during development.  That's the game changer."
	In practice, containers often run inside VMs in the cloud. You get VM-level isolation between tenants, with container efficiency within your allocation.
4) What is a Container Image?
	A Container Image is a standardized package containing everything needed to run an application:


	Think of it as a snapshot of a filesystem with everything your app needs. 
	1) Image vs Container
		This distinction is important:
		- Image: The blueprint (like a class in programming)
		- Container: A runing instance (like an object)
		##One image, multiple containers
		docker run nginx ## Container 1
		docker run nginx ##Container 2
		docker run nginx ##Container 3
		Same image, three separate running containers.
5) How Linux Enables Containers
	Containers are not magic - they are built on Linux kernel features.
	Docker makes these features easy to use.
	1) Namespace (Isolation)
		Namespace make a process think it is alone on the system.
		A container is process might be PID 1 inside the container but PID 4827 on the host. It can not see other processes.
		Let is try it:
		sudo unshare --fork --pid --mount-proc bash
		
		root@cato:/home/user# ps aux
		USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
		root           1  0.0  0.0   4720  3712 pts/1    S    07:45   0:00 bash
		root           9  0.0  0.0   8164  3840 pts/1    R+   07:45   0:00 ps aux
		
		root@cato:/home/user# pstree
		bash───pstree
		
		root@cato:/home/user# uname -a
		Linux cato 6.8.0-1042-raspi #46-Ubuntu SMP PREEMPT_DYNAMIC Tue Oct 14 18:59:27 UTC 2025 aarch64 aarch64 aarch64 GNU/Linux
		
		root@cato:/home/user# ps -p 1
		    PID TTY          TIME CMD
		      1 pts/1    00:00:00 bash
	1) Cgroups (Resource Limits)
		Control groups limit what resources a container can use:
		- CPU: "This container get max 50% of one core"
		- Memory: "This container get max 512MB"
		- Disk I/0: "This container get max 100MB/s read"
		Without groups, one container could starve others of resources.
	2) cgroups: resource limits
		Create a cgroup by making a directory:
		Command: sudo mkdir /sys/fs/cgroup/julius
		Set a 10MB memory limits:
		Command: echo 100000 | sudo tee /sys/fs/cgroup/juluis/cgroup.procs
		Add current shell to the cgroup:
		Command: echo $ $ | sudo tee /sys/fs/cgroup/julius/cgroup.procs
		Now try to use 15MB of memory:
		Command: head -c 15M /dev/zero | tail
		Boom! Killed. The cgroup enforced our 10MB limit.
		This head command reads 15MB of zeros from /dev/zero, which is an infinite stream of null bytes.
		Clean up:
		Command: sudo rmdir /sys/fs/cgroup/julius
	3) Union File Systems (Efficiency)
		Images are built in layers. Union file systems (like OverlayFS) stack these layers.
		The best explanation:

		Why layers matter:
		- Shared layers are cached - download once, use many times
		- 10 containers from the same image share base layers
		- Only differences are stored per container
6) What is Docker?
	Docker is a platform that makes containers easy to use. It wraps those Linux kernel features into simple commands.


	- Docker CLI (docker): The command you type
	- Docker Daemon (dockerd): Background service managing containers
	- Docker Desktop: GUI + Linux VM (for Mac/Windows)
	When you type docker run, the CLI sends a request to the daemon, which does the actual work.
7) Docker Desktop vs Docker Engine
	Docker Desktop(Mac, Windows, Linux GUI):
	- Includes everything: CLI, daemon, GUI, Kubernetes
	- Runs Linux containers in a lightweight VM (Mac/Windows)
	- Free for personal use, paid for large enterprises
	Docker Engine (Linux only):
	- Just the daemon and CLI
	- Runs containers natively (no VM needed)
	- Always free and open source
	Alternatives to Docker
	1. Podman
	2. Rancher Desktop
Summary
- Containers solve the "works on my machine" problem
- Evolution: Bare metal -> VMs -> Containers (each solving previous problems)
- Container images are standardized packages with everything an app needs
- Linux Kernel features enables containers: namespaces (isolation), cgroups(limits), union FS(efficiency)
- Docker makes these features easy to use through simple commands
- OCI standards ensure portability - Docker images work everywhere.
Definitions:
- COntainer:
- COntainer Image:
- Docker
- Docker Daemon:
- Hypervisor:
- Namespace:
- Cgroup (Control Group)
- Union File System:
- OCI (Open Container Initiative)
- Docker Desktop:
- Docker Engine:
- 
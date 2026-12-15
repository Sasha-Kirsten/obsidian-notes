
1) Process Management
	1) What is Process?
		A process is a running instance of a program. When you run ls, a process starts, does its work, and exits. Long-running programs like web servers stay running as processes.
		Every process has:
		- A PID (Process ID) - unique number
		- A parent process (PPID) - the process that started it
		- An owner - the user running it
		- A state - running, sleeping, stopped, etc.
	2) List Your Processes
		Command: ps
		Output: 
		 PID TTY          TIME CMD
		   1234 pts/0    00:00:00 bash
		   5678 pts/0    00:00:00 ps
	3) List ALL Processes
		Command: ps aux
		Output:
		USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
		root           1  0.0  0.1 168936 11788 ?        Ss   Dec10   0:05 /sbin/init
		root           2  0.0  0.0      0     0 ?        S    Dec10   0:00 [kthreadd]
		...
		The flags:
		- a - All users
		- u - User-oriented format
		- x - Include processes without a terminal
	4) Search for Processes 
		Command: ps aux | grep cron
		Find processes with "cron" in the name.
		Command: pgrep cron
		Returns just the PIDs.
	5) Interactive Process Viewer: top
		Command: top
		Real-time view of processes. Updates continuously.
	6) Better Process Viewer: htop
		Command: htop
		You installed this in Module 3. It is more visual and user-friendly than top.
		- Arrow keys to navigate
		- F9 to kill a process
		- F6 to sort
		- F10 or q to quit
	7) Stop a Stuck Process
		Press Ctrl+C in the terminal running the process. This sends an interrupt signal.
		1) Kill a Process by PID
		2) Kill by Name
		3) Background Processes
		4) List Background Jobs
		5) Bring to Foreground
		6) Send to Background
2) System Information
	1) Basic System Info
	2) System Uptime
	3) Memory Usage
	4) CPU Information
	5) Disk Information
	6) Disk Space
3) Service Management (systemd)
		What is systemd?
			Systemd is the init system on modern Linux.
			It:
			- Starts services at boot
			- Manages running services
			- Handles dependencies between services
			- Collets logs
		1) Check Service Status
			Command: systemctl status ssh
			Output: 
			ssh.service - OpenBSD Secure Shell server
				Loaded: loaded (/lib/systemd/system/ssh.service; enabled; ...)
			    Active: active (running) since Mon 2024-12-10 10:00:00 UTC; 2 days ago
				Main PID: 1234 (sshd)
			    Tasks: 1 (limit: 4915)
			    Memory: 2.1M
			    CPU: 123ms
			    CGroup: /system.slice/ssh.service
			            └─1234 sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
		2) Start, Stop, Restart Services
			Command: sudo systemctl stop cron ## Stop a service
			Command: sudo systemctl start cron ## Start a service
			Command: sudo systemctl restart cron ## Restart a service

			Try it:
			systemctl status cron           # Running
			sudo systemctl stop cron
			systemctl status cron           # Stopped (inactive)
			sudo systemctl start cron
			systemctl status cron           # Running again
		3) Enable/Disable at Boot:
			Command: sudo systemctl enable cron #Start automatically at boot
			Command: sudo systemctl disable crom # Don't start at boot
			Most services are enabled by default. Use systemctl is-enabled cron to check.
		4) List All Services
			Command: systemctl list-units --type=service
			Add --state=running to see only running services.
		5) View Logs with journalctl
			Command: journalctl
			Show all system logs. Press q to quit
			Command: journalctl -u ssh
			Logs for a specific service.
			Command: journalctl -f
			Follow logs in real-time (like tail -f)
			Command: journalctl --since "1 hour ago"
			Logs from the last hour
			Command: journalctl -b
			Logs since last boot.
			
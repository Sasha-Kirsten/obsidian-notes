1) View IP Addresses
	1) Command: ip addr
		Or shorter: ip a
		Output: 
		1: lo: <LOOPBACK,UP,LOWER_UP> ...
		    inet 127.0.0.1/8 scope host lo
		2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
		    inet 192.168.1.105/24 brd 192.168.1.255 scope global dynamic eth0
		- lo - Loopback interface (127.0.0.1 = localhost)
		- eth0 (or ens33, enp0s3) - Your network interface.
	2) View Routing Table
		Command: ip route
		Output: 
		default via 192.168.1.1 dev eth0
		192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.105

		The default route (default via 192.168.1.1) is your gateway - where traffic goes to reach the internet.
	3) View and Set Hostname
		Command: hostname
				hostnamectl
		Shows detailed hostname and OS information.
	4) The etc/hosts File
		Command: cat /etc/hosts
		Output: 
		127.0.0.1       localhost
		127.0.1.1       cato
		This file maps hostnames to IP addresses locally. 
		Useful for:
		- Adding shortcuts to servers you access often
		- Blocking websites (pointing them to 127.0.0.1)
		- Testing before DNS changes
		Add an entry:
		Command: sudo vi /etc/hosts
		Add: 
		192.168.1.50  myserver
		Now ping myserver works without knowing the IP.
2) Network Tools
	1) Test Connectivity: ping
		Command: ping google.com
		Output: 
		PING google.com (142.250.80.46) 56(84) bytes of data.
		64 bytes from 142.250.80.46: icmp_seq=1 ttl=117 time=12.3 ms
		Press Ctrl+C to stop
		Command: ping -c 4 google.com
		Send only 4 pings and stop.
	2) Download Files: curl
		Command: curl https://example.com 
		Displays the content (HTML)
		Command: curl -0 https://raw.githubusercontent.com/mischavandenburg/lab/refs/heads/main/README.md
		Downloads to a file (-0 uses the remote filename)
		Command: curl -o myfile.md https://raw.githubusercontent.com/mischavandenburg/lab/refs/heads/main/README.md 
		Downloads with a custom filename
		Command: curl -I https://example.com
		Show just the headers (useful for checking if a site is up).
	3) Download Files: wget
		Command: wget https://raw.githubusercontent.com/mischavandenburg/lab/refs/heads/main/README.md
		Downloads to a file. Simple and reliable.
	4) View Network Connections: ss
		Command: ss -tuln
		Output: 
		Netid  State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
		tcp    LISTEN  0       128     0.0.0.0:22          0.0.0.0:*
		Flags:
		- -t - TCP
		- -u - UDP
		- -l - Listening (server) sockets
		- -n - Show port numbers (not service names)
		This shows SSH (port 22) is listening.
		See established connections:
		Command: ss -tun
3) SSH Deep Dive
	1) What is SSH?
		SSH (Secure Shell) creates an encrypted connection between your computer and a remote server.
		Everything you type and all output is encrypted.
		Components:
		- SSH client - On your computer (you type ssh)
		- SSH server - On the remote machine (sshd daemon)
		- Encryption - Your traffic is unreadable to anyone in between.
	2) How SSH Works
		1. You run ssh user@server
		2. Client connects to server port 22
		3. They negotiate encryption (key exchange)
		4. You authenticate (password or key)
		5. Encrypted channel established
		6. Your commands run on the server.
	3) Password vs Key Authentication
		1) Password authentication:
			- Simple but less secure
			- You type password every time
			- Vulnerable to brute force attacks
		2) Key authentication:
			- More secure
			- No password needed once set up
			- Based on cryptographic key pairs 
			- Required by many cloud providers
		3) Generate SSH Keys
			Command: ssh-keygen -t ed25519 -C "your_email@example.com"
			Output: 
			Generating public/private ed25519 key pair.
			Enter file in which to save the key (/home/user/.ssh/id_ed25519):
			Enter passphrase (empty for no passphrase):
			Press Enter to accept the default location. You can add a passphrase for extra security.
			This creates:
			- `~/.ssh/id_ed25519` - Private key (NEVER share this)
			- `~/.ssh/id_ed25519.pub` - Public key (safe to share)
		4) Copy Key to Server
			Command: ssh-add ~/.ssh/id_ed25519
			Command: ssh-copy-id user@192.168.100.71
			You'll enter your password once. After this, you can log in without a password.
			Manual method (if `ssh-copy-id` isn’t available):
			Command: cat ~/.ssh/id_ed25519.pub | ssh user@192.168.100.71 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
			
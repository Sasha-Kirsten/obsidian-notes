1) Foundation
What is Linux
	Linux is the default runtime for most servers, containers and CI/CD runners. Strong Linux fundamentals are important for debugging, automation and run production systems.




Linux Commands:

whoami -> which user is current being used on the Linux system

cd /path -> move directory

vi

nano

ls

mkdir -p path/to/dir -> create nested folders

cp -r src dst -> copy recursively

mv old new -> move/rename

rm -rf path -> force delete


Command chaining and safely:
	- 'cmd1 && cmd2' -> run cmd2 only if cmd1 succeeds
	- 'cmd1 || cmd2' -> run cmd2 if cmd1 fails
	- 'set -euo pipeline' -> in scripts for strict mode



2) Users, groups and permissions

Key concept:
	- Owner / Group / Other permission model
	- 'r' (read), 'w' (write) and 'x' (execute)
	- 'sudo' for privileged actions

Useful commands
	- 'id' -> current user/groups
	- 'sudo adduser deploy' -> create user
	- 'sudo usermod -aG sudo deploy' -> add to sudo group
	- 'chown user:group file' -> change owner
	- 'chmod 640 file' / 'chmod 755 dir' -> set permissions



3) Process and service management (systemd)

Process basics:
	-'px aux | grep app'
	-'top' / 'htop' 
	-'kill -15 <pid>' graceful stop
	-'kill -9 <pid>' forced stop

systemd service lifecycle:
	- 'systemctl status myapp'
	- 'systemctl start myapp'
	- 'systemctl stop myapp'
	- 'systemctl restart myapp'
	- 'systemctl enable myapp' (start on boot)


4) Logs and observability basics

Journal logs:
	-'journalctl -u myapp -f' (follow service logs)
	-'journalctl -u myapp --since "1 hour ago"'

File logs:
	-'tail -f /var/log/nginx/error.log'
	-'less /var/log/syslog'

5) Networking essentials for DevOps:

Commands you use often:
	-'ip a' -> interfaces and IPs
	-'ip r' -> routes
	-'ss -tulpen' -> listening ports/processes
	-'dig example.com' / 'nslookup' -> DNS check
	- 'curl -I https://example.com' -> HTTP headers
	- 'nc -zv host 5432' -> test TCP connectivity


Firewall basics:
	- 'sudo ufw allow OpenSSH'
	- 'sudo ufw allow 80/tcp'
	- 'sudo ufw allow 443/tcp'
	- 'sudo ufw enable'
	- 'sudo ufw status verbose'



6) Package and runtime management

Apt (Debian/Ubuntu):
	- 'sudo apt update'
	- 'sudo apt update -y'
	- 'sudo apt install -y curl jq unzip'

Verify runtimes:
	- 'java -version'
	- 'python3 --version'
	- 'docker --version'


7) Disk, memory and CPU checks

Disk:
	- 'df -h' -> filesystem usage
	- 'du -sh *' -> folder sizes
	- 'du -xh /var | sort -h | tail -20' -> largest directories

Memory/CPU:
	- 'free -h'
	- 'vmstat 1 5'
	- 'uptime' (load averages)


8) SSH and secure remote operations

Good defaults:
	- Use key auth (ed25519 preferred)
	- Disable password auth after validation
	- Avoid root login for routine tasks, users are better for this because we use principle of least privilege 

Common operations:
	- 'ssh deply@server-ip'
	- 'scp app.jar deploy@server:/opt/myapp/'
	- 'ssh -i ~/.ssh/id_ed25519 deploy@server-ip'


9) Text processing for troubleshooting

Search and filter:
	- 'grep -R "ERROR" /var/log/myapp'
	- 'awk '{print $1}' file'
	-  'sed 's/old/new/g' file'
	- 'cut -d':' -f1 /etc/passwd'


10) Scripting for repeatable ops

Scripting template






11) Cron jobs and scheduled operations

Cron basics:
	- 'crontab -e' -> edit schedule
	-  'crontab -l' -> list jobs


12) Linux + Containers + Kubernetes context

Docker quick checks:
	- 'docker ps -a' -> list all the running container on docker
	- 'docker logs <container>' -> logs of the specific container that we need to inspect
	- 'docker exec -it <container> sh' -> 
	- 'docker system df' -> 

Kubernetes quick checks
	- 'kubectl get pods -A' -> list all the running in a specific "-A" namespace otherwise in default namespace if no specific namespace named.
	- 'kubectl describe pod <name> -n <ns>' -> the yaml file used to create the pod would be displayed on the terminal
	- 'kubectl logs <pod> -n <ns>' -> the logs of the specifc pod would be displayed, the namespace would be needed to display the location of the pod.
	- 'kubectl top pods -A' (if metrics server exists)- > 



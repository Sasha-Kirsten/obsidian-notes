

1) Users and Groups
	1) Who am I:
		Command: whoami
		Output: yourusername
	2) More User Information
		Command: id
		uid=1000(yourusername) gid=1000(yourusername) groups=1000(yourusername),4(adm),27(sudo)
	3) What Groups Am I in?
		Command: groups
		yourusername adm sudo
	4) Understanding Users
		Command: cat /etc/passwd
		Output: yourusername:x:1000:1000:Your Name:/home/yourusername:/bin/bash
	5) Understanding Groups
		Command: cat /etc/group
		Output: sudo:x:27:yourusername
	6) Creating a User
		Command: sudo adduser testuser
	7) Deleting a User
		Command: sudo deluser testuser
2) File Permissions
	1) Reading ls -l Output
		Command: ls -l /etc/passwd
		Output: -rw-r--r-- 1 root root 1842 Dec 10 14:30 /etc/passwd
	2) Permission Groups:
	3) Changing Permissions: chmod
		Symbolic mode:
		chmod u+x script.sh    # Add execute for user (owner)
		chmod g+w file.txt     # Add write for group
		chmod o-r file.txt     # Remove read for others
		chmod a+r file.txt     # Add read for all (a = all)
		chmod u+rwx file.txt   # Add read, write, execute for user


		Common combinations: 
		chmod 755 script.sh    # rwxr-xr-x (executable by all)
		chmod 644 file.txt     # rw-r--r-- (readable by all)
		chmod 600 secret.txt   # rw------- (private file)
		chmod 700 private_dir  # rwx------ (private directory)
	4) Changing Ownership: chown
		Command: sudo chown newowner file.txt
	5) Permissions in Action
		Command: sudo adduser testuser. This will create a user called testuser. With no permission.
		Command:
		echo "This is my secret" > /tmp/secret.txt
		chmod 600 /tmp/secret.txt
		ls -l /tmp/secret.txt
		Output: -rw------- 1 yourusername yourusername 18 Dec 12 10:00 /tmp/secret.txt
		600 means that only the owner of /tmp/secret.txt can access the file.
		Command: sudo -u testuser cat /tmp/secret.txt
		Output: cat: /tmp/secret.txt: Permission denied.
		As a result, the test user cannot read the private file.
		Command: chmod 604 /tmp/secret.txt
		sudo -u testuser cat /tmp/secret.txt
		Output: This is my secret.
		Now the test user can read the secret.txt file because they have a permission now.
3) Sudo and root
	1) The Root User
		Root (also called superuser) has UID 0 and can do anything:
		- Read any file
		- Modify any file
		- Kill any process
		- Change any setting
		Root ignores all permission checks. That’s why it’s dangerous.
	2) Why No Just Be Root
		- One typo can destroy your system
		- Malware would have full access
		- No protection against mistakes
		- It’s against best practices
		 Instead, we use `sudo` for temporary elevation.
	3) Using Sudo
		Command: sudo 'command'
		Command: sudo apt update ##Update packages (needs root)
		Command: sudo vi /etc/hosts ##Edit system file (needs root)
		Command: sudo cat /tmp/shadow ##View passwords file (needs root)

	4) Sudo Timeout
		After entering your password, sudo remembers for few minutes. You won't be asked again immediately.
		To force sudo to forget:
		Command: sudo -k
	5) Running a Root Shell
		Command: sudo -i
		This gives you a root shell. Your prompt changes from $ to #.
		Type exit to return to your normal user.
	6) Who Can Use Sudo?
		Users in the sudo group can use sudo. 
		Check: groups
		If you see sudo in the list, you can use it.
		### **Common Permission Errors**:
		**“Permission denied”** - You need to:
		1. Use `sudo` for the command, or
		2. Change the file permissions, or
		3. You’re trying to access something you shouldn’t
		**“Operation not permitted”** - Even sudo can’t do it (immutable file, mounted read-only, etc.)
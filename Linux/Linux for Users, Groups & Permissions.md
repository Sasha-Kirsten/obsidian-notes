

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
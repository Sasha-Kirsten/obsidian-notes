1) Why Vi?
	1) Vi is installed on:
		- Every Linux distribution
		- Every Unix system
		- macOS
		- Minimal Docker containers
		- Embedded systems and routers
			When you SSH into a server at 3 AM to fix a production issue, vi will be there. VS Code won’t be.
2) Vi vs Vim
	1) On Ubuntu, vi is actually vim in disguise:
		Command: ls -la /user/bin/vi
		Output: lrwxrwxrwx 1 root root 20 ... /usr/bin/vi -> /etc/alternatives/vi
		Command: ls -la /etc/alternatives/vi
		Output: lrwxrwxrwx 1 root root 18 ... /etc/alternatives/vi -> /usr/bin/vim.basic
	2) BusyBox
		BusyBox is a single executable that provides stripped-down versions of many Unix utilities.
		It is used in:
		- Docker containers (especially Alpine-based)
		- Embedded systems (routers, IoT devices)
		- Rescue disks
		Install it to experience true minimal vi:
			Command: sudo apt install busybox
		Try BusyBox vi:
			Command: busybox vi test.txt 
		Notice the differences:
		- No -- INSERT-- indicator
		- No syntax highlighting
		- Single undo only
		This is what you will encounter in production containers. The commands in this module all work in BusyBox vi - that is why we focus on them.
3) Your First Edit
	Command: busybox vi test.txt
	1. Press i to enter Insert mode.
	2. Type: Hello, this is my first vi edit.
	3. Press: Esc to return to Normal mode.
	4. Type :wq and press Enter
	You just created and saved a file.
4) The Minimum You Need
	If you remember nothing else:
	1. i - Start typing
	2. Esc - Stop typing
	3. :wq - Save and quit
	4. :q! - Quit without saving
	5. dd - Delete a line
	6. u - undo
	With just these six commands, you can edit any file anywhere.
	
	
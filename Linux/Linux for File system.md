

1) The root directory
The top of the file system, /, it is called "root".

When we execute command: ls /

The output would be:
bin  dev home lib64  mnt  proc run



2) Key Directories

	1) Absolute vs Relative Paths
		Absolute Path: This is when we start from the root, /. 
		Like this: /home/username/documents/file.txt
		Relative Path: This is when we start from the current location in the directory.
		documents/file.txt  (if you are in /home/username)

	Special shortcuts:
	1) "." = current directory
	2) ".." = parent directory (one leve up)
	3) "~" = your home directory

3) Essential Navigation Commands

	1) Command: "pwd" stands for print working directory. 
		This will show where you currently are in the File system.
		Like here: "cd /var/log"
		If we apply "pwd", we then get: "/var/log".

	2) Go Home
		cd ~
		cd
	3) Go up one level
		cd ..
		cd -
	4) List Directory Content
		ls 
		Basic listing: ls -l
		Gives use long format with details:
		-rw-r--r-- 1 user user 1234 Dec 10 14:30 myfile.txt
		drwxr-xr-x 2 user user 4096 Dec 10 14:30 mydir

		The first character tells you the type:
		"-" = regular file
		"d" = directory
		"l" = symbolic link

		Command: "ls -la" will show us all the files, including hidden ones
		Command: "ls -lah" will show us the long format + hidden files and human-readable file sizes.
	5) Visual Directory Structure
		Command: "tree" will show the directory as a tree.
		Command: "tree -L 2" will show tree by 2 level deep limit.
		Command: "tree /etc/apt" will show a tree a specific directory.

4) Working with Files and Directories
	1) Create a Directory
		Command: "mkdir projects" will create a directory call projects
		Command "mkdir -p projects/work/2025" will create a nested directories. The flag "-p" will parent directories as needed.
	2) Create an Empty File
		Command: "touch notes.txt",
	3) Copy Files
		Command: "cp notes.txt notes-backup.txt"
	4) Move and Rename Files
		Command: "mv notes.txt documents/"
	5) Delete Files
		Command: rm notes.txt, deletes notes.txt. No confirmation. No trash can. Gone.
		Command: rm -i notes.txt. Prompts for confirmation before deleting.
		Command: rm -r projects/. Deletes a directory and everything in it recursively.

		Dangerous Command: rm -rf /

5) Finding Things
	1) Find Files by Name
		Command: find /home -name "*.txt". Find all .txt files under /home
		Command: find . -name "config". Find files named "config" starting from current directory (.)
		Command: find /etc -name "*.conf". Find all .conf files in /etc.
	2) Find by type
		Command: find /var -type d -name "log" Find directories (-type d) named "log"
		Command: find ~ -type f -name "*.sh" Find files (-type f) ending in .sh
	3) Find by Size
		Command: find /var/log -size +10M. Find files larger than 10 megabytes.
	4) Locate (Faster but Less Current)
		Command: locate filename
	5) Which: Find Command Location
	6) Command -v: The Portable Way
			Command: command -v mkdir
			Output: /usr/bin/mkdir

			Command: command -v cd 
			Output: cd

	7) Type: What Kind of Command
		Command: type mkdir
		Output: mkdir is /usr/bin/mkdir

		Command: type cd 
		Output: cd is a shell builtin
6) Getting Help
	1) The man command
		Command: man ls
	2) Man page Sections
		Command: man passwd
		Command: man 5 passwd
	3) Searching Man pages
		Command: man -k copy
		Command: man -k "file system"
	4) The help command
		command: help cd
	5) The --help Flag
		Command: ls --help
		Command: mkdir --help
	6) When to Use Which
		SituationUseFull documentation for a command man command. Shell builtin (cd, type, help, etc) help command Quick reminder of options command --help. Do not know the command name man -k keyword.
	7) Practice
		Try these:
		man find          # The find command has many options
		help read         # read is a bash builtin
		grep --help       # Quick overview of grep options
		man -k permission # Find commands related to permissions
		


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
	

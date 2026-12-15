
1) Viewing File Contents
	1) Display Entire File: cat
		Output: cato
		'cat' prints the entire file to the screen. Short for 'concatenate' - it can also combine multiple files.
		Command: cat /etc/os-release. Working great for small files. 
		But what about large files?
		Command: cat /var/log/syslog. Text files by too fast to read. We need better tools.
	2) Page Through Files: less
		Command: less /var/log/syslog
		'less' lets you scroll through the file:
			KeyAction Space or f Forward one page b Back on page `↑` / `↓`Line by line`g`Go to beginning`G`Go to end`/pattern`Search forward`n`Next search result`q`Quit

	3) View First Lines: head
		Command: head /var/log/syslog. This show the first 10 line by default.
		Command: head -20 /var/log/syslog. This shows the first 20 lines.
		Command: head -1 /etc/passwd. Shows just the first line.
	4) View Last Lines: tail
		Command: tail /var/log/syslog. Shows the last 10 lines by default.
		Command: tail -50 /var/log/syslog. Shows the last 50 lines.
	5) Watch Files in Real-Time: tail -f
	Command: tail -f /var/log/syslog. The -f flag means "follow". New lines appear as they are written to file. This is how you watch logs live.


2) Searching File Contents
	1) Introduction to grep.
		grep searches for patterns in files. The name comes from "global regular expression print" - but you do not need to know that to use it.
	2) Basic Search
		Command: grep "error" /var/log/syslog. Finds all lines containing "error" in the file.
		Command: grep "root" /etc/passwd. Output: root:x:0:0:root:/root:/bin/bash
	3) Case-Insensitive Search 
		Command: grep -i "error" /var/log/syslog. The -i flag ignores case. Matches "error", "Error", "ERROR", etc.
	4) Show Line Numbers
		Command: grep -n "error" /var/log/syslog. The -n flag shows line numbers.
		Output: 142:Dec 10 14:30:22 cato kernel: error processing request.
	5) Invert Match
		Command: grep -v "comment" config.txt. The -v flag shows line that Do not match. Useful for filtering out noise.
	6) Search Recursively
		Command: grep -r "password" /etc/. The -r flag searches all files in a directory recursively.
		Command: grep -r "TODO" ~/projects/. Find all TODOs in the projects.
	7) Count Matches
		Command: grep -c "error" /var/log/syslog. The -c flag counts matching lines instead of showing them.
	8) Show Context
		Command: grep -B 2 -A 2 "error" /var/log/syslog
	9) Basic Regular Expressions
		grep supports patterns, not just literal text:
		1) Command: grep "^root" /etc/passwd. This special character "^" means "start with." Find lines starting with "root". 
		2) Command: grep "bash$" /etc/passwd. $ means "end with". Find lines ending with "bash".
		3) Command: grep "user[0-9]" /etc/passwd. "[0-9]" matches any digit. Find "user0", "user1", etc.
	10) Combine with Pipes
		1) Command: cat /var/log/syslog | grep "error". The same result as grep "error" /var/log/syslog. 
3) File Information
	What Type of File is This?
	1) Command: file /bin/ls. The result would the same as grep "error" /var/log/syslog.
		Output: /bin/ls: ELF 64-bit LSB pie executable, x86-64 ...
	2) Command: file /etc/passwd. 
		Output: /etc/passwd: ASCII text
	3) file /var/log/syslog. file examines the content to determine the file type. It doesn't rely on extensions.
	4) Detailed File Information
		Command: stat /etc/passwd
	5) Count Words, Lines, Characters
		Command: wc /etc/passwd
		Output: 32 lines, 54 words, 1842 characters.
		Command: wc -l /etc/passwd
		Command: wc -w /etc/passwd
		Command: wc -c /etc/passwd
	6) How Big is this Directory
		1) Command: du -sh /var/log
		2) Command: du -sh /home/*
		3) du -h --max-depth=1 /var
	7) How much Disk Space is Free?
		1) Command: df -h
			Output: 
			Filesystem      Size  Used Avail Use% Mounted on
			/dev/sda1        20G  4.2G   15G  22% /
			tmpfs           994M     0  994M   0% /dev/shm
		2) Command: df -h	
			Output:
			Filesystem      Size  Used Avail Use% Mounted on
			/dev/sda1        20G  4.2G   15G  22% /
			tmpfs           994M     0  994M   0% /dev/shm


1) Standard Streams
	Every program has three standard streams:
	1) StreamNameFile Descriptor Purpose stdin Standard Input 0 Where input comes from (usually keyboard) 
	2) stdoutStandard Output1Where normal output goes (usually screen)
	3) stderrStandard Error2Where error messages go (usually screen)
	See Them in Action:
		Command: cat
		Type something and press Enter. Cat reads from stdin (your keyboard) and writes to stdout (your screen). Press Ctrl+D to end input.
		Command: ls /nonexistent
		Output: ls: cannot access '/nonexistent': No such file or directory
2) Redirection Output to File (Append)
	1) 
		1) Command: echo "Line 1" > file.txt
			echo "Line 2" >> file.txt
			cat file.txt
			Output: Line 1
			Line 2
			The >> appends to the file instead of overwriting.
	2) Redirect Input from File
		1) Command: wc -l  < /etc/passwd
			The < reads from a file instead of keyboard. This counts line in /etc/passwd.
	3) Redirect Errors
		1) Command: ls /nonexistent 2> errors.txt
			The 2> redirect stderr (file descriptor 2) to a file.
		2) Command: cat errors.txt
			Output: ls: cannot access '/nonexistent': No such file or directory
	 4) Redirect Both stdout and stderr
		 1) Command: ls /etc /nonexistent &> all-output.txt
		 The &> redirect both streams to the same file.
		2) Or separately:
			Command: ls /etc /nonexistent > stdout.txt 2> stderr.txt
	5) Discard Output
		1) Command: ls /etc > /dev/null
			/dev/null is a black hole - output goes nowhere.
		2) Command: command 2>/dev/null
			Hide error messages.
		3) Command: command &>/dev/null
			Hide all output.
3) Pipes
	1) The Pipe Operator
		The pipe | sends stdout from one command to stdin of another.
		Command: ls /etc | head -5
		Output:
			adduser.conf
			alternatives
			apt
			bash.bashrc
			bindresvport.blacklist
		ls output goes directly into head without creating a file.
	2) Chaining Commands
		1) Command: cat /etc/passwd | grep bash | wc -l
			This:
			1. Reads /etc/passwd
			2. Filters lines containing "bash"
			3. Counts those lines
			Results: number of users with bash as their shell.
		2) Practical Examples:
			1) Find a command in your history:
				Command: history | grep ssh
			2) See who's logged in, sorted:
				Command: who | sort
			3) Count files in a directory:
				Command: ls | wc -l
			4) Find large log files:
				Command: du -h /var/log/* | sort -h | tail -10
			5) Search running processes:
				Command: ps aux | grep nginx
	3) Useful Filter Commands
		These commands are designed to work in pipelines.
		1) Create Sample Files:
			First, let's create some files to work with:
			echo "Charlie" > names.txt
			echo "Alice" >> names.txt
			echo "Bob" >> names.txt
			echo "Alice" >> names.txt
			echo "Bob" >> names.txt
			echo "Alice" >> names.txt
		2) sort - Sort Lines
			Command: sort names.txt
			Alphabetically sort lines:
			Alice
			Alice
			Alice
			Bob
			Bob
			Charlie
			
			Command: sort -r names.txt
			Output: Reverse sort (Z to A)
			Command: du -h /var/log/* 2> /dev/null | sort -h
			Sort by human-readable sizes (K, M, G). The -n flag sorts numerically if you have plain numbers.
		3) uniq - Removes Duplicates
			Command: sort names.txt | uniq
			Removes adjacent duplicates. Usually used with sort first.
			Command: sort names.txt | uniq -c
			Count occurrences:
			3 Alice
			2 Bob
			1 Charlie
		4) cut - Extract Columns
			Command: cut -d: -f1 /etc/passwd
			Extract field 1, using : as delimiter. Show all usernames.
			Command: cut -d: -f1, 3 /etc/passwd
			Extract fields 1 and 3 (username and UID)
			Command: echo "Hello world" | cut -c1-5
			Extract characters 1-5: hello
		5) tr - Translate Characters
			Command: echo "HELLO" | tr 'A-Z' 'a-z'
			Output: hello (uppercase to lowercase)
			Command: echo "hello world" | tr ' ' '\n'
			Replaces spaces with newlines:
			hello
			world
			Command: echo "abc123" | tr -d '0-9'
			Delete digits: abc
		6) tee - Write to File AND Screen
			Command: ls /etc | tee listing.txt
			Output goes to both the screen and the file.
			Command: ls /etc | tee listing.txt | head -5
			Useful for debugging pipelines - saves intermediate output while continuing the pipe.
		7) xargs - Build Commands form Input
			Some commands don't read from stdin - they need arguments. xargs converts stdin into arguments/
			Command: cat names.txt | xargs echo "Hello:"
			Output: Hello: Charlie Alice Bob Alice Bob Alice
			All names become arguments to echo. 
			To process one at a time:
			Command: cat names.txt | xargs -n 1 echo "Hello:"
			Output: 
			Hello: Charlie
			Hello: Alice
			Hello: Bob
			Hello: Alice
			Hello: Bob
			Hello: Alice
			The -n 1 means "one argument per command".
			Practical example - create a file for each name:
			Command: sort names.txt | uniq | xargs touch
			ls
			This creates files named Alice, Bob, and Charlie.
			
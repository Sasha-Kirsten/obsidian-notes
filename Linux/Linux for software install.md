

1) Understanding Packages
	Before we install anything, let's understand what we are working with.
	1) What is a Package?
		A package is a bundle containing:
		- The software itself (compiled programs)
		- Configuration files
		- Documentation
		- Information about dependencies (other packages it needs)
		Instead of downloading installers from websites, Linux uses packages from trusted repositories.
	2) What is a Package Manager?
		A package manager is the tool that:
		- Downloads packages from repositories
		- Installs them correctly
		- Tracks what is installed 
		- Handles updates
		- Manages dependencies automatically
		Different Linux distributions use different packages managers:
		Distribution Packages Manager Command Ubuntu,
		DebianAPT apt Fedora,
		RHELDNF dnf, ArchPacman pacman, AlpineAPK apk.
	3) What are Repositories?
		Repositories are servers that store packages.
		When you run apt install, it downloads from these servers.
		Ubuntu's repositories contain thousands of packages, all tested to work together.
		This is safer than downloading random installers from the internet.  

2) Meet Sudo
	Before we install anything, we need to understand sudo.
	1) Try It
		Command: apt update
		Output: E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)
		It failed. Why? Because updating the system requires administrator privileges.
	2) Now Try
		Command: sudo apt update
		You'll be prompted for your password. Type it and press Enter.
		Output: 
		Hit:1 http://archive.ubuntu.com/ubuntu jammy InRelease
		Get:2 http://archive.ubuntu.com/ubuntu jammy-updates InRelease [119 kB]
		...
		Reading package lists... Done
	3) What is Sudo? 
		**sudo = "superuser do"**
		It runs a command with administrator (root) privileges.
		Regular users can't modify system files or install software - you need elevated permissions.
		Think of it like Windows asking "Do you want to allow this app to make changes?" - except you explicitly request it by typing sudo.
		Why not just by root?
		Running as root all the time is dangerous. One typo  could delete your entire system.
		Using sudo forces you consciously elevate privileges only when needed.
3) APT Commands
	Now let's learn the essential APT commands.
	1) Update Packages Lists
		Command: sudo apt update
		This downloads all installed packages to their latest versions. You will see a list of what will be upgraded and be asked to confirm.
			```
		The following packages will be upgraded:
		  base-files bash coreutils ...
		12 upgraded, 0 newly installed, 0 to remove.
		Do you want to continue? [Y/n]
		
		Press Enter or type y to confirm.
		TIP: Combine them: sudo apt update && sudo apt upgrade.
		2) Search for Packages
		   Command: apt search htop
		   Output: ```
			htop/jammy 3.0.5-7build2 amd64
			  interactive processes viewer
			No sudo needed - you are just searching, not changing anything.
		3) Show Package Information
			Command: apt show htop
			Output: 
			Package: htop
			Version: 3.0.5-7build2
			Description: interactive processes viewer
			Htop is an ncursed-based process viewer similar to top, but it allows one to scroll the list vertically and horizontally...
		4) Install a Package
			Command: sudo apt install htop
			APT will:
			1. Download the package
			2. Download any dependcies
			3. Install enverything
			4. Configure It
		5) Remove a Package
			Command: sudo apt remove htop
			This removes the package but keeps configuration files.
			To remove everything including config files:
			Command: sudo apt purge htop
		6) See what is Installed
			Command: apt listed --installed
			This shows all installed packages. There will be a lot.
			Filter it:
			Command: apt list --installed | grep htop
			
		
2) Setting Up Your System
	Let's update your system and install some useful tools.
	1) Update Everything First
		Command: sudo apt update && sudo apt upgrade
		This might take a few minutes if there are many updates.
	2) Install Tools We'll Use 
		Install these packages - we'll use them throughout the course:
		Command: sudo apt install htop tree curl vim
		What you're installing:
			PackageWhat It Does htop Better process viewer (like Task Manager) tree Shows directory structure visually curl Downloads files and makes HTTP requests vim Text editor.
	3) Verify Installation
		htop --version
		tree --version
		curl --version
		vim --version
	4) Try htop
		Command: htop
		You'll see a colorful, interactive process viewer. Press q to quit.
	5) Try tree
		Command: tree /etc/apt
		You'll see the directory structure displayed as a tree.


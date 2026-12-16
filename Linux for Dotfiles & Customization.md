1) Understanding Dotfiles
	1) What is a Dotfile?
		Files starting with . are hidden by default. Many are configuration files:
		Command: ls -la ~
		Output includes:
		.bashrc
		.profile
		.vimrc
		.ssh/
		.config/
		These "dotfiles" configure your shell, editor, and tools.
	
	2) .profile vs .bashrc
		FileWhen It RunsPurpose .profile Login shellEnvironment variables, PATH .bashrc Interactive non-login shellsAliases, prompt, shell behaviour.
		Login shell: When you SSH in or log in at console. Non-login shell: When you open a new terminal window.
		In practice, most people put everything in .bashrc and source it from .profile.
	3) View Your Current .bashrc
		Command: cat ~/.bashrc
		You will see default Ubuntu configuration - aliases, prompt settings, etc.
2) Starship Prompt
	1) Why Starship?
		The default prompt shows username, hostname, and directory:
		Command: user@cato:~$
		Starship shows much more:
		- Current directory (shortened intelligently)
		- Git branch and status
		- Programming language versions
		- Command execution time
		- Error status of last command
		And it is fast, written in Rust.
	2) Install Starship
		Command: curl -sS https://starship.rs/install.sh | sh
		Press y when prompted.
	3) Enable Starship
		Add to the end of your .bashrc:
		Command: vi ~/.bashrc
		Go to end of file (G), open new line (o), and add:
		Command: eval "$(starship init bash)"
		Save and quit (:wq)
	4) Apply Changes
		Command: source ~/.bashrc
		Your prompt changes immediately.
	5) Configure Starship
		Starship reads ~/.config/starship.toml:
		Command: mkdir -p ~/.config
		Command: vi ~/.config/starship.toml
		A minimal configuration:
		##Timeout for commands (milliseconds)
		command_timeout = 1000
		##Get editor completions based on the config schema
		"$schema" = 'https://starship.rs/config-schema.json'
		##Inserts a blank line between shell prompts
		add_newline = true
		##Replace the '❯' symbol in the prompt with '➜'
		[character] # The name of the module we are configuring is 'character'
		success_symbol = '[➜](bold green)' # The 'success_symbol' segment is being set to '➜' with the color 'bold green'
		##Disable the package module, hiding it from the prompt completely
		[package]
		disabled = true
		[memory_usage]
		disabled = false
		threshold = -1
		symbol = ' '
		style = 'bold dimmed green'
		After saving, the prompt updates automatically.
3) Vim Configuration
	1) The .vimrc File
		Vim reads ~/.vimrc on startup. This file customizes vim's behavior.
	2) Copy the default
		Command: cp /etc/vim/vimrc ~/.vimrc
		Uncomment what you like.
		Save and quit (:wq)
	3) Test Your Configuration
		Command: vi ~/.bashrc
4) Tmux Configuration (Optional)
	1) The .tmux.conf File
		Tmux reads ~/.tmux.conf on startup
		Command: vi ~/.tmux.conf
	2) Useful Configuration
		##Start window numbering at 1 (not 0)
		set -g base-index 1
		setw -g pane-base-index 1
		##Enable mouse support
		set -g mouse on
		##Increase history limit
		set -g history-limit 10000
		##256 color support
		set -g default-terminal "tmux-256color"
		set-option -sa terminal-overrides ',xterm-256color:RGB'
		Save and quit
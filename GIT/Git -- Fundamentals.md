1) What is Git?
	Let's start by checking if Git is installed:
		Command: git --version
		Output: git version 2.43.0
		Command: which git
		Output: /usr/bin/git
	Git is installed. It is just another command-line tool, like ls or vim.
	1) What Problem Does Git Solve?
		Have you ever had files like this?
		- report_final.docx
		- report_final_v2.docx
		- report_final_REALLY_FINAL.docx
		- report_final_REALLY_FINAL_fixes.docx
		Or emailed files back and forth with colleagues, losing track of who changed what?
		Git solves this. It tracks every changes you make, who made it, and when. You can go back to previous version. Multiple people can work on the same project without stopping on each other.
	2) Who Created Git?
2) Git vs GitHub
	Git is the tool. GitHub is where you store and share you repositories online. 
	Other options exist (Gitlab, Bitbucket), but Github is the most common.
3) Your First Repository
	A repository (or "repo") is a project folder that Git is tracking.
	Let's create one:
	Command: mkdir my-project
	Command: cd my-project
	Command: git init
	Output: Initialized empty Git repository in /home/cato/my-project/.git/

	Command: ls -la 
	Output: 
	drwxrwxr-x 3 cato cato 4096 Dec 16 10:00 .
	drwxr-xr-x 5 cato cato 4096 Dec 16 10:00 ..
	drwxrwxr-x 7 cato cato 4096 Dec 16 10:00 .git
	See that .git directory? That is you repository. It stores all the history and tracking information. Do not touch it directly - let Git manage it.
4) The Basic Workflow
	Git has three states for your files:
	1. Working directory - Files as you edit them
	2. Staging area - Changes you are preparing to commit
	3. Committed - Saved in Git history
	The workflow:
		Edit files -> git add -> git commit -> git push
	Let's go it:
	Command: echo "# My Project" > README.md
	We created a file. Let's check Git's status:
	Command: git status
	Output:
	On branch master
	Changes not staged for commit:
	  (use "git add <file>..." to update what will be committed)
	  (use "git restore <file>..." to discard changes in working directory)
	 modified:   README.md
	no changes added to commit (use "git add" and/or "git commit -a")

	Git sees the file but is not tracking it yet. Let's stage it:
	Command: git add README.md
	Command git status
	Output: 
	On branch master
	
	No commits yet
	
	Changes to be committed:
	  (use "git rm --cached <file>..." to unstage)
	 new file:   README.md
	 The file is staged. Now let's commit (save a snapshot):
	 Command: git commit -m "Add README"
	 Output: 
	[master (root-commit) a1b2c3d] Add README
	 1 file changed, 1 insertion(+)
	 create mode 100644 README.md
	 Done. Let's verify:
	 Command: git status
	 Output: 
	On branch master
	nothing to commit, working tree clean

	Command: git log
	Output: 
	commit a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0 (HEAD -> master)
	Author: cato <cato@example.com>
	Date:   Mon Dec 16 10:05:00 2024 +0000
	
	    Add README
   5) Connecting to GitHub
   6) Making Changes
	   Let's edit out file:
	   Command: vim README.md
	   Add some content:
	   #My Project
	   This is my first Git repository
	   ##What I learned
	   - Git tracks changes
	   - Commits are snapshot
	   - Github stores repositories online
	
	Save and exit (:wq)
	Check what changed:
	Command: git status
	Output: 
	On branch master
	Changes not staged for commit:
	  (use "git add <file>..." to update what will be committed)
	  (use "git restore <file>..." to discard changes in working directory)
	 modified:   README.md
	
	no changes added to commit (use "git add" and/or "git commit -a")
	See the actual changes:
	Command: git diff
	diff --git a/README.md b/README.md
	index 4b5a123..8c9d456 100644
	--- a/README.md
	+++ b/README.md
	@@ -1 +1,9 @@
	 # My Project
	+
	+This is my first Git repository.
	+
	+## What I Learned
	+
	+- Git tracks changes
	+- Commits are snapshots
	+- GitHub stores repositories online
	Lines starting with + are additions. Lines with - are deletions.
	Stage, commit, and push:
	Command: git add README.md
	Command: git commit -m "Add learning notes to README"
	Command: git push
	That is the daily workflow. Edit, add, commit and push.
	1) Commit Message Tips
		- Keep them short (under 50 character for the first line)
		- Say what you did, not how
		- Good: "Add user authenitication"
		- Bad: "Changed myscript line 47-89"
		This is beyond the scope of this course, but my advice is to adopt these standards in every project you do. Even your small private ones.
7)Branches
	So far we have committed directly to master. In real work, you should not.
	1)Why use Branches?
	-  master represents your working, stable code
	- New feature go in separate branches
	- If the feature breaks, master is still fine
	- Merge when the feature is ready and tested.
	Think of it like making a copy of your project, working on it separately, then merging the changes back when you are done.
	1) Create a Branch
		Command: git switch -c add-feature
		Output: Switched to a new branch 'add-feature'
		This created a branch AND switched to it. 
		Check: 
		Command: git branch
		* add-feature
		   master
		The * shows your current branch.
	2) Work on the Branch
		Command: echo "## New Feature" >> README.md
		Command: echo "This is a cool new feature." >> README.md
		Command: git add README.md
		Command: git commit -m "Add new feature section"
	3) Push the Branch
		Command: git push
		Or:
		Command: git push -u origin add-feature
		Output: 
        Total 3 (delta 1), reused 0 (delta 0)
        remote:
        remote: Create a pull request for 'add-feature' on GitHub by visiting:
        remote:      https://github.com/YOUR_USERNAME/my-project/pull/new/add-feature
        remote:
	    To github.com:YOUR_USERNAME/my-project.git
           * [new branch]      add-feature -> add-feature
        branch 'add-feature' set up to track 'origin/add-feature'.

		Your branch is now on GitHub. Notice it tells you to create a pull request.
8) Pull Requests
	A pull request (PR) is a request to merge your branch into master. It is done on GitHub, not via Git commands.
	This is not completely true: you can review and merge Pull Requests using the GitHub CLI, but that is outside of the scope...
	1) Why Pull Requests?
		- Code review - others can see and comment on your changes.
		- Discussion - have conversations about the implementation
		- Quality Control - do not merge broken code
		- History - see why changes were made
	2) Create a Pull Request
		1) Go to your repository on GitHub
		2) You will see a banner: 'add-feature had recent pushes' with a Compare & pull request button
		3) Click it
		4) Add a title: "Add new feature section"
		5) Add a description explaining what you did
		6) Click Create pull request
	3) Merge the Pull Request
		In a team, someone would review your code first. 
		For now:
		1. Click Merge pull request
		2. Click Confirm merge
		3. Click Delete branch (keeps things clean)
	4) Update Your Local Repository
		Your branch was merged on GitHub, but your local repository does not know yet:
		Command: git switch master
		Switched to branch 'master'
		Your branch is behind 'origin/master' by 2 commits, and can be fast-forwarded.
		Command: git pull 
		Output: 
		Updating a1b2c3d..d4e5f6g
		Fast-forward
		 README.md | 3 +++
		 1 file changed, 3 insertions(+)

		Delete your local branch (it is merged, you do not need it):
		Command: git branch -d add-feature
		Output: Deleted branch add-feature (was c7d8e9f).

9) Cloning Repositories
	What if you want to work on an existing project? Clone it:
	Command: cd ~
	Command: git clone git@github.com:YOUR_USERNAME/my-project.git my-project-copy
	This downloads the entire repository with all its history.
	For public repositories (like open source projects):
	git clone git@github.com:torvalds/linux.git
	That would download the entire Linux kernel repository (do not actually do this unless you have time - it is huge).
	NOTE: You can clone a public repo without adding your SSH key. But to push changes, you need authentication.
10) When Things Go Wrong
	Git can be confusing. Here is the DevOps approaches: when things get complicated, reset and try again.
	1) Discard Uncommitted Changes
		You made changes but want to throw them away:
		# Discard changes to one file
		git restore README.md
		# Discard ALL uncommitted changes
		git restore .
	1) Undo a Commit (Before Pushing)
		You committed but have not pushed yet:
		# Undo commit, keep changes staged
		git reset --soft HEAD~1
		# Undo commit, keep changes unstaged
		git reset HEAD~1
		# Undo commit AND discard changes
		git reset --hard HEAD~1
		HEAD~1 means "one commit before the current one."
	2) The Nuclear Option
		Everything is broken and you just want to match what is on GitHub:
		Command: git fetch origin
		Command: git reset  --hard origin/master
		This throws away ALL local changes and makes your repository match GitHub exactly.
	3) The DevOps Reality
		In five years of DevOps work, here is the truth:
		- Most of your changes are small
		- Complex Git operations rarely come up
		- When they do, it is faster to reset and redo your work
		- Do not spend an hour fixing Git history for 10 minutes of work
		When Git gets confusing: git reset --hard, make your changes again, move on.
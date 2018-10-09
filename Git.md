# The basics
Git is a collection of command line utilities that track and record changes in files (most often source code, but you can track anything you wish). With it you can restore old versions of your project, compare, analyze, merge changes and more. This process is referred to as version control. There are a number of version control systems that do this job. You may have heard some of them - SVN, Mercurial, Perforce, CVS, Bitkeeper and more.

Git is decentralized, which means that it doesn't depend on a central server to keep old versions of your files. Instead it works fully locally by storing this data as a folder on your hard drive, which we call a repository. However you can store a copy of your repository online, which makes it easy for multiple people to collaborate and work on the same code. This is what websites like GitHub and BitBucket are used for.

## 1. Installing Git
Installing Git on your machine is straightforward:

* Linux - Simply open up a new terminal and install git via your distribution's package manager. For Ubuntu the command is: `sudo apt-get install git`
* Windows - we recommend git for windows as it offers both a GUI client and a BASH comand line emulator.
* OS X - The easiest way is to install homebrew, and then just run `brew install git` from your terminal.

## 2. Configuring Git
Now that we've installed git on our computer, we will need to add some quick configurations. There are a lot of options that can be fiddled with, but we are going to set up the most important ones: our username and email. Open a terminal and run these commands:

`$ git config --global user.name "My Name"`\
`$ git config --global user.email myEmail@example.com`

Every action we do in Git will now have a stamp with our name and address on it. This way users always know who did what and everything is way more organized.

## 3. Creating a new repository - `git init`
As we mentioned earlier, git stores its files and history directly as a folder in your project. To set up a new repository, we need to open a terminal, navigate to our project directory and run git init. This will enable Git for this particular folder and create a hidden .git directory where the repository history and configuration will be stored.

Create a folder on your Desktop called git_exercise, open a new terminal and enter the following:

* `$ cd Desktop/git_exercise/`
* `$ git init`

The command line should respond with something along the lines of:

Initialized empty Git repository in /home/user/Desktop/git_exercise/.git/
This means that our repo has been successfully created but is still empty. Now create a simple text file called hello.txt and save it in the git_exercise folder.

## 4. Checking the status - `git status`
Git status is another must-know command that returns information about the current state of the repository: is everything up to date, what's new, what's changed, and so on. Running git status in our newly created repo should return the following:

`$ git status`

`On branch master`

`Initial commit`

`Untracked files:`
  `(use "git add ..." to include in what will be committed)`

    `hello.txt`

The returned message states that hello.txt is untracked. This means that the file is new and Git doesn't know yet if it should keep track of the changes happening to that file or just ignore it. To acknowledge the new file, we need to stage it.

## 5. Staging - `git add`
Git has the concept of a "staging area". You can think of this like a blank canvas, which holds the changes which you would like to commit. It starts out empty, but you can add files to it (or even single lines and parts of files) with the git add command, and finally commit everything (create a snapshot) with git commit.

In our case we have only one file so let's add that:

`$ git add hello.txt`

If we want to add everything in the directory, we can use:

`$ git add -A`

Checking the status again should return a different response from before.

`$ git status`

`On branch master`

`Initial commit`

`Changes to be committed:`
  `(use "git rm --cached ..." to unstage)`

    `new file:   hello.txt`

Our file is ready to be commited. The status message also tells us what has changed about the files in the staging area - in this case its new file, but it can be modified or deleted, depending on what has happened to a file since the last git add.

## 6. Commiting - `git commit`
A commit represents the state of our repository at a given point in time. It's like a snapshot, which we can go back to and see how thing were when we took it.

To create a new commit we need to have at least one change added to the staging area (we just did that with git add) and run the following:

`$ git commit -m "Initial commit."`

This will create a new commit with all the changes from the staging area (adding hello.txt). The -m "Initial commmit" part is a custom user-written description that summarizes the changes done in that commit. It is considered a good practice to commit often and always write meaningful commit messages.

# Remote repositories

## 1. Connecting to a remote repository - `git remote add`
To link our local repository with the one on GitHub, we execute the following line in the terminal:

`$ git remote add origin https://github.com/example`

A project may have many remote repositories at the same time. To be able to tell them apart we give them different names. Traditionally the main remote repository in git is called origin.

## 2. Uploading to a server - `git push`
Now it's time to transfer our local commits to the server. This process is called a push, and is done every time we want to update the remote repository.

The Git command to do this is git push and takes two parameters - the name of the remote repo (we called ours origin) and the branch to push to (master is the default branch for every repo).

`$ git push origin master`

`Counting objects: 3, done.`\
`Writing objects: 100% (3/3), 212 bytes | 0 bytes/s, done.`\
`Total 3 (delta 0), reused 0 (delta 0)`\
`To https://github.com/example`\
 `* [new branch]      master -> master`

Depending on the service you're using, you will need to authenticate yourself for the push to go through. If everything was done correctly, when you go in your web browser to the remote repository created earlier, hello.txt should be available there.

## 3. Cloning a repository - git clone
At this point, people can see and browse through your remote repository on Github. They can download it locally and have a fully working copy of your project with the git clone command:

`$ git clone https://github.com/tutorialzine/awesome-project.git`

A new local respository is automatically created, with the github version configured as a remote.

## 4. Getting changes from a server - git pull
If you make updates to your repository, people can download your changes with a single command - pull:

`$ git pull origin master`
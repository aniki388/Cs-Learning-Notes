

# GitHub learning Unit2.1 Using Git

## 1.Learning goals

- Learn about the version control system(VCS),Git
- how it work with GitHub

## 2.Core content

Git is the most popular distributed version control system. Git is commonly used for both open source and commercial software development, with significant benefits for individuals, teams and businesses.

- Git lets developers see the entire timeline of their changes, decisions, and progression of any project in one place. From the moment they access the history of a project, the developer has all the context they need to understand it and start contributing.
- Developers work in every time zone. With a DVCS like Git, collaboration can happen any time while maintaining source code integrity. Using branches, developers can safely propose changes to production code.
- Businesses using Git can break down communication barriers between teams and keep them focused on doing their best work. Plus, Git makes it possible to align experts across a business to collaborate on major projects.

A repository, or Git project, encompasses the entire collection of files and folders associated with a project, along with each file's revision history. The file history appears as snapshots in time called **commits**. The commits can be organized into multiple lines of development called **branches**. 

Because Git is a **DVCS**, repositories are self-contained units and anyone who has a copy of the repository can access the entire codebase and its history. 

GitHub hosts **Git repositories** and provides developers with tools to ship better code through command line features, issues (threaded discussions), pull requests, code review, or the use of a collection of free and for-purchase apps in the GitHub Marketplace. With collaboration layers like the GitHub flow, a community of 100 million developers, and an ecosystem with hundreds of integrations, GitHub changes the way software is built.

GitHub builds **collaboration** directly into the development process. Work is organized into repositories where developers can outline requirements or direction and set expectations for team members. Then, using the GitHub flow, developers simply create a branch to work on updates, commit changes to save them, open a pull request to propose and discuss changes, and merge pull requests once everyone is on the same page. 

### GitHub and the command line

### Basic Git commands

|  ``git init``  | initializes a brand new Git repository and  begins tracking an existing directory. It adds a hidden subfolder within the existing directory that houses the internal data structure required for version control. |
| :------------: | ------------------------------------------------------------ |
| ``git clone``  | creates a **local** copy of a project that already exists remotely. The clone includes all the project's files, history, and branches. |
|  ``git add``   | stages a change.                                             |
| ``git commit`` | saves the snapshot to the project history and completes the change-tracking process. |
| ``git status`` | shows the status of changes as untracked, modified, or staged. |
| ``git branch`` | shows the branches being worked on locally.                  |
| ``git merge``  | merges lines of development together.                        |
|  ``git pull``  | updates the local line of development with updates from its remote counterpart. |
|  ``git push``  | updates the remote repository with any commits made locally to a branch. |

eg1:Contribute to an existing repository

```bash
# download a repository on GitHub to our machine
# Replace `owner/repo` with the owner and name of the repository to clone
git clone https://github.com/owner/repo.git

# change into the `repo` directory
cd repo

# create a new branch to store any new changes
git branch my-branch

# switch to that branch (line of development)
git checkout my-branch

# make changes, for example, edit `file1.md` and `file2.md` using the text editor

# stage the changed files
git add file1.md file2.md

# take a snapshot of the staging area (anything that's been added)
git commit -m "my snapshot"

# push changes to github
git push --set-upstream origin my-branch
```

eg2:Start a new repository and publish it to GitHub

First, you will need to create a new repository on GitHub. **Do not** initialize the repository with a README, .ignore or License file. This empty repository will await your code.

```bash
# create a new directory, and initialize it with git-specific functions
git init my-repo

# change into the `my-repo` directory
cd my-repo

# create the first file in the project
touch README.md

# git isn't aware of the file, stage it
git add README.md

# take a snapshot of the staging area
git commit -m "add README to initial commit"

# provide the path for the repository you created on github
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git

# push changes to github
git push --set-upstream origin main
```
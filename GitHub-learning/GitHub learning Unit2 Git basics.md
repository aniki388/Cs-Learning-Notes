# GitHub learning Unit2 Git basics

At the heart of GitHub is an open-source version control system (VCS) called Git. Git is responsible for everything GitHub-related that happens locally on your computer.

## Step1:Setting up Git

1. [Download and install the latest version of Git](https://git-scm.com/downloads).

2. Set your username in Git.

   1. Open Git Bash.

   2. Set a Git username：

      ```shell
      git config --global user.name "HuangJc"
      ```

   3. Confirm that you have set the Git username correctly:

      ```shell
      $ git config --global user.name
      > HuangJc
      ```

3. Set your commit email address in Git

   1. Setting your commit email address on GitHub.

   2. Open Git Bash.

   3. Set an email address in Git. 

      ```shell
      git config --global user.email "YOUR_EMAIL"
      ```

   4. Confirm that you have set the email address correctly in Git:

      ```shell
      $ git config --global user.email
      email@example.com
      ```

## Step2:Authenticating with GitHub from Git

When you connect to a GitHub repository from Git, you need to authenticate with GitHub using either HTTPS or SSH.

If you clone with HTTPS,you can cache your GitHub credentials in Git using a credentials helper(GitHub CLI or Git Credential Manager).

If you clone with SSH,you must generate SSH keys on **each computer** you use or pull from GitHub.

### Connecting over HTTPS(recommended)

1. [Install](https://github.com/cli/cli#installation) GitHub CLI on macOS, Windows, or Linux.

2. In the command line, enter `gh auth login`, then follow the prompts.

   - When prompted for your preferred protocol for Git operations, select `HTTPS`.
   - When asked if you would like to authenticate to Git with your GitHub credentials, enter `Y`.

   ![image-20260718134252033](D:\Notes\GitHub learning\media\GitHub learning Unit2 Git\image-20260718134252033.png)

### Conclusion

![image-20260718135044567](D:\Notes\GitHub learning\media\GitHub learning Unit2 Git\image-20260718135044567.png)

![image-20260718134953473](D:\Notes\GitHub learning\media\GitHub learning Unit2 Git\image-20260718134953473.png)

## Next steps

You now have Git and GitHub all set up. You can now choose to create a repository where you can store your projects. Saving your code in a repository allows you to back up your work and share it around the world.


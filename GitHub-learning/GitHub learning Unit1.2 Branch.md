# GitHub learning Unit1.2 Branch

## 1.Learning goals

- knowing the importance of branches
- Create a branch

## 2.Core content

### Significance

Branching lets you have different versions of a repository at one time.

By default, your repository has one branch named `main` that is considered to be the definitive branch. You can create additional branches off of `main` in your repository.

Branching is helpful when you want to add new features to a project without changing the main source of code. The work done on different branches will not show up on the main branch until you **merge** it, which we will cover later in this guide. You can use branches to experiment and make edits before committing them to `main`.

When you create a branch off the `main` branch, you're making a copy, or snapshot, of `main` as it was at that point in time. If someone else made changes to the `main` branch while you were working on your branch, you could pull in those updates.

This diagram shows:

- The `main` branch
- A new branch called `feature`
- The journey that `feature` takes through stages for "Commit changes," "Submit pull request," and "Discuss proposed changes" before it's merged into `main`

![Diagram of the two branches. The "feature" branch diverges from the "main" branch and is then merged back into main.](D:\Notes\GitHub learning\media\GitHub learning Unit1.2 Branch\branching.png)

### Create a branch

1. Click the **Code** tab of your `hello-world` repository.

2. Above the file list, click the dropdown menu that says **main**.

   ![Screenshot of the repository page. A dropdown menu, labeled with a branch icon and "main", is highlighted with an orange outline.](https://docs.github.com/assets/cb-16584/images/help/branches/branch-selection-dropdown-global-nav-update.png)

3. Type a branch name, `readme-edits`, into the text box.

4. Click **Create branch: readme-edits from main**.

   ![Screenshot of the branch dropdown for a repository. "Create branch: readme-edits from 'main'" is outlined in dark orange.](D:\Notes\GitHub learning\media\GitHub learning Unit1.2 Branch\new-branch.png)

Now you have two branches, `main` and `readme-edits`. Right now, they look exactly the same. Next you'll add changes to the new `readme-edits` branch.

### What is Git Branch ?



“A branch in Git is simply a lightweight movable pointer to one of the commits.”

* The default branch name in Git is master .

* The “master” branch in Git is not a special branch. It is exactly like any other branch. The only reason nearly every repository has one is that the git init command creates it by default.

* It is used to serve as the primary line of development where the stable and production-ready version of the project resides. It represents the culmination of all accepted changes(commits) and serves as the foundation for other branches.

* As you start making commits, you're given a master branch that points to the last commit you made.Every time you commit, the master branch pointer(HEAD) moves forward automatically.

* In all organisations and for all projects there will be a master(main) branch.

* Main branch has production ready code i.e The code that can be shipped for production.

* Initially, The developer creates a separate branch and develops a bug free code and then merges this code to the master branch of the project.

* Branching means you diverge from the main line of development and continue to do work without messing with that main line.

* Also, When multiple developers are working on the same project, Using branches they can work on their individual codes.

* Developers develop, Test and confirm code in their own branches and if everything works fine they merge the code in the master branch.

* They provide developers with separate workspaces(independent environments) for their code.


_**Diagram :**_

![Screenshot (2690)](https://github.com/PrajaktaLandge9/git-commit-conventions/assets/147074417/5d848c25-5872-4394-bf82-bb0d8d50a56f)








***



**Git branch naming conventions based on the branch types:** 


General convention:

`category/ticket-id/short description`

* Ticket-id can be the id of bug that is being solved by the branch or jira id or you can also write no reference if branch has something like deployment-docs,etc.

* Category is the type of branch _E.g - feature, bugfix, hotfix,refactor, release_ .
_Example_ : feature/org-123/login-functionality



***



**Different types of branches and their conventions with examples are as follows :** 

**Feature Branches:**
* Prefix: feature/
* Description: Describes a new feature or enhancement.
* _Example_: feature/user-authentication


**Bugfix Branches:**
* Prefix: bugfix/
* Description: Fixes a bug or issue.
* _Example_: bugfix/fix-login-error


**Hotfix Branches:**
* Prefix: hotfix/
* Description: Addresses critical issues in production Or the issue which has been arised after shipping the product to the client.
* _Example_: hotfix/security-patch


**Refactor Branches:**
* Prefix: refactor/
* Description: Focuses on code restructuring without changing behaviour.It does not affect the end user.
* _Example_: refactor/improve-error-handling


**Release Branches:**
* Prefix: release/
* Description: Prepares for a new release.
* _Example_: release/v2.0


**Include the ticket or issue number from your project management system.**
* _Example_: feature/ISSUE-123


**Short and Descriptive:**
* Keep branch names concise but descriptive.
* _Example:_ feature/user-profile-update


**Use Hyphens or Underscores:**
* Separate words with hyphens or underscores.
* _Example:_ feature/new-feature or feature/new_feature

By following these conventions, you can maintain a clear and organised structure for your Git branches, making it easier for your team to collaborate and manage code changes effectively



***



**Commands used for branch  in Git are as follows:**

`git branch branch-name`: It is used to create a new branch. 
_Eg. git branch develop will create a new branch named develop._

git branch: It will show all the branches present in the working repository.

`git checkout branch-name`: It is way to go to the specific branch
Eg. git checkout develop, After this command the HEAD will point to develop branch.

`git branch - v`: with this command we will get last commits hash(e.g 9b714) and message and the current working branch.

`git branch --merged`: shows all merged branches(So we can delete them as they are already merged)

`git branch --no-merged`: shows not already merged branches.

`Git branch -d branch-name`: deletes the branch
_Note_- If lowercase - d is used then the error is generated so as to check if the branch is merged or not.
If uppercase -D is used then no error is generated, The branch directly gets deleted.




***




> **Commands in sequence to create a branch from Git Bash  and upload it on GitHub:**

1. > git checkout main
1. > git branch
1. > git branch branch-name
1. > git add . (add the your code files in the branch)
1. > git commit -m “ ” ( This command saves your branch, Code files, Changes to the local repository)
1. > git push -u origin branch-name  ( This command uploads the branch to the remote server ( GitHub) ) 




***



**What is a pull request ?**


* A pull request (PR) is a way to suggest changes through a branch in your repository to another branch, usually the main branch. It allows you to notify others about the changes you've made, discuss the changes, and collaborate before merging them into the main branch.

* Usually , The PR is examined and merged by the maintainer of the repository.

* Once the branch is uploaded on GitHub, The pull request can be generated from that branch.

* When the pull request is accepted the branch gets merged into the main branch.


**Here's a overview:**


1.You make changes to a branch in your repository, typically a feature branch.

2.You create a pull request, indicating which branch you want to merge your changes into (usually the main branch).

3.Other collaborators review your changes, provide feedback, and suggest improvements.

4.Once the changes are approved, the pull request is merged, incorporating your changes into the target branch (e.g., the main branch).



***



**What is merge in Git?**

"Merging in Git is the process of combining changes from different branches into a single branch. It allows developers to integrate new features, bug fixes, or changes made in separate branches back into the main codebase, ensuring that all changes are incorporated and synchronised."

**git merge command:**

"git merge is a command used to integrate changes from one branch into another. It combines changes made on different branches into a single branch, typically merging a feature branch into the main branch."


**Merging from Git Bash:**


To merge branches from **Git Bash**:
* First, ensure you're on the branch where you want to merge changes (e.g., main).

* Then, use the command git merge <branch_name> to merge the changes from <branch_name> into the current branch.


* Merging from **GitHub**:

To merge branches from GitHub:
* Navigate to the repository on GitHub.

* Click on the "Pull Requests" tab.

* Open the pull request you want to merge.

* If everything looks good, click the "Merge Pull Request" button, Confirm the merge.


**Merge Conflicts:**

* Merge conflicts occur when Git is unable to automatically merge changes from different branches. This happens when changes made in one branch conflict with changes made in another branch, such as modifying the same line of code or function differently.

* A conflict is shown as follows: 

 `<<<<<<< HEAD (current change )`
 `white`
 `green`

 `- - - - - - - - -`
 `- - - - - - - - -`

 ` name1`
 `name2`

 `>>>>>>> issue: (Incoming change)`


**Solving Merge Conflicts:**


To solve merge conflicts:
* Identify the conflicting files indicated by Git.

* Open each conflicting file in a text editor.

* Edit the file to resolve the conflicts manually, keeping the desired changes and removing unwanted lines or markers.

* Save the file.

* Add the resolved files to the staging area using git add <file> for each file.

* Commit the changes using git commit.

* Push the merged changes to the remote repository if necessary using git push.



***



**Below are some questions and answers related to these concepts in this page:**



**Question**: What are the 7 rules for writing a Git commit message?

**Solution**:Separate subject from body with a blank line.
Limit the subject line to 50 characters.
Capitalise the subject line.
Do not end the subject line with a period.
Use the imperative mood in the subject line.
Wrap the body at 72 characters.
Use the body to explain what and why vs. how.




**Question**: What are Git conventions?

**Solution**: Git conventions are standard practices followed by developers when using Git. They include commit message formatting, branch naming conventions, and repository structure.




**Question**: What is a Git branch?

**Solution**: A Git branch is a separate line of development that allows changes to be made to code without affecting the main codebase. It helps organize work and enables parallel development.




**Question**: What is Git merge?

Solution: Git merge is the process of combining changes from one branch into another. It integrates the changes made in a feature branch, for example, into the main branch of a repository.




**Question**: What is the purpose of using branches in Git?

**Solution**: Branches in Git allow developers to work on separate features or fixes without disrupting the main codebase. They enable parallel development and facilitate collaboration.




**Question**: How do you create a new branch in Git?

**Solution**: To create a new branch in Git, you can use the command git checkout -b <branch_name>. This command creates a new branch and switches to it in one step.




**Question**: What is the main branch in Git, and why is it important?

**Solution**: The main branch in Git, often named main or master, is the default branch where the stable and production-ready version of the code resides. It serves as the foundation for the project and is typically the branch from which other branches are created.




**Question**: How do you resolve merge conflicts in Git?

**Solution**: Merge conflicts occur when Git is unable to automatically merge changes from different branches. To resolve them, you need to manually edit the conflicting files to incorporate the desired changes, then commit the resolved files to complete the merge.




**Question**: What are some best practices for naming Git branches?

**Solution**: Some best practices for naming Git branches include using descriptive names that indicate the purpose of the branch, prefixing branch names with identifiers like feature/, bugfix/, or hotfix/, and avoiding special characters or spaces in branch names.




**Question**: Why is it important to follow commit message conventions in Git?

**Solution**: Following commit message conventions in Git ensures clarity, consistency, and traceability in the version control history. It makes it easier for developers to understand the context of changes, track down issues, and collaborate effectively.




**Question**: What is the difference between Git pull and Git fetch?

**Solution**: Git pull fetches changes from a remote repository and merges them into the current branch, while Git fetch only downloads the changes from the remote repository without merging them.




**Question**: What is the purpose of Gitignore files?

**Solution**: Gitignore files specify intentionally untracked files that Git should ignore. They are used to exclude files like build artifacts, temporary files, and configuration files from being tracked by Git.




**Question**: How do you check the status of changes in your Git repository?

**Solution**: You can check the status of changes in your Git repository by using the command git status. This command shows which files have been modified, staged, or untracked.




**Question**: What is the difference between merging and rebasing in Git?

**Solution**: Merging combines the changes from one branch into another, creating a merge commit to integrate them. 
Merging preserves commit history and solving merge conflicts is comparatively easy and it is easy to undo any mistake in merging.
Rebase, on the other hand, rewrites the commit history, moving the changes from one branch into another as if they were originally made there.
rebasing results in clear and linear commit history but it is complex to solve conflicts in rebasing





# Git:
Creating your own branch when working, the title of branch follow the format:
xxxx-xxx/thing-you-are-going-to-do-in-this-branch

# Commit format:
One commit for one task

Summary:

[xxxx-xxx] a conclusion for this commit

Description:
* 	Issue: (What is the problem you were trying to solve?)
* 	Solution: (What did you do to solve it?)
* 	Risk: (Is your work going to have an impact on other people’s work?)
* 	Reviewed by: (Who is going to review your code?)

## Useful git function:
To make a commit: git commit 
To create a new local branch when you already have a corresponding remote branch: git checkout branch-name
To create a new local branch when you didn’t have a corresponding remote branch: 
git branch branch-name
To rename your local branch, checkout to the branch you want to change the name first:
git branch -m new-name

If you want to use GUI, try https://git-fork.com/, a really useful git GUI that can help you explore more git functionalities. 

For more information on git, refer to [link](https://docs.microsoft.com/en-us/azure/devops/repos/git/git-branching-guidance?view=azure-devops&fbclid=IwAR245EdPFai9ag7JWC3PcGhfAIHF8zkhD9pAB0hBI7wqlyc6NZNvNBrr4w4#:~:text=Use%20feature%20branches%20for%20your%20work&text=These%20branches%20are%20also%20known,have%20their%20own%20feature%20branch)

***

# Git pull request
Once you think you finish your tasks, follow the step below to merge your branch into master branch. 

### Rebase you branch based on master branch 
On command line:
Make sure you are currently on your own branch, for example, we are currently on branch EXAM-001/This-is-an-example-branch
![](https://i.ibb.co/d2RnxkC/1.png)

Checkout to master branch
![](https://i.ibb.co/S7YhGhk/2.png)

You will see your branch changed to master as shown below 
![](https://i.ibb.co/0nn6msg/3.png)

Make sure you local master branch is updated with remote branch by using git pull
![](https://i.ibb.co/PC5qr8y/4.png)

Change back to your own branch by using git checkout your_branch_name
![](https://i.ibb.co/DKn6LW9/5.png)

Rebase your branch on top of master branch 
![](https://i.ibb.co/Vmj8Zjx/6.png)
For more information on rebase, check https://www.freecodecamp.org/news/an-introduction-to-git-merge-and-rebase-what-they-are-and-how-to-use-them-131b863785f/

We prefer to rebase than merge here. This is because when you open a pull request, we don’t want all the commits on master branch that are not present in your branch to be a merge commit to appear, and have all these changes in the pull request. 
[learn more about merging vs rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)

Push your changes to remote branch using git push
![](https://i.ibb.co/4MpJrXB/7.png)

Sometimes the git will tell you your remote branch is diverged from your local branch due to rebase, to replace your remote branch using your local branch, use git push --force. (Make sure your local branch has all the commits you want, if you are working with someone else on the same branch, don’t use force push. )

If you haven’t created a remote branch, you will see the error message as below, you can either create a remote branch using command line, or create one on github 
![](https://i.ibb.co/bXMw2Ty/8.png)
![](https://i.ibb.co/Npq8HCW/9.png)

### Start a pull request
Go to your github repo, click on Pull requests, then New pull request.
![](https://i.ibb.co/2tGkJ5q/10.png)

Choose your own branch to compare with the master branch, it should show all your changes. Once you see Able to merg, click Create pull request.
![](https://i.ibb.co/SVMjndG/11.png)

Write your pull request commits following the formats for commits. Write the name of people who you want them to review your pull request in the commits, as well as adding them as a reviewer.
Then click Create pull request.
![](https://i.ibb.co/NmDfYm6/12.png)

After at least two people approve your request, you can complete your pull request.
Make sure **everything is running properly before complete**.

Choose **Squash and merge** if you don’t want your individual commits shown on master branch.git ch
Choose **Merge pull request **if your individual commits are important and you want them to show on master branch,

![](https://i.ibb.co/KGx81R0/13.png)
That’s it! You have completed your pull request!


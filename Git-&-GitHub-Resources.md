Rename a branch locally and then remotely
 * Rename your local branch. If you are on the branch you want to rename: 
   * git branch -m new-name. ...
 * Delete the old-name remote branch and push the new-name local branch. 
 * git push origin :old-name new-name [the :old-name is the same as –delete old-name]
 *  ? Reset the upstream branch for the new-name local branch. git push origin -u new-name. ...

<hr>

Delete a remote GIT branch
* To delete a remote branch you can use the following command:
  * git push <remote_name> --delete <branch_name>
  * git push origin --delete <branch_name>

<hr>

Steps to clear out the history of a git/github repository
https://gist.github.com/stephenhardy/5470814

* Remove the whole history 
  * rm -rf .git
* Recreate the repos from the current content only
  * git init
  * git add .
  * git commit -m "Initial commit"
* Push to the github remote repos ensuring you overwrite history
  * git remote add origin <remote_name>
  * git push -u --force origin master 
    * OR USE git push --mirror --force


<hr>


Adding images to GitHub Wiki (or any other GitHub page)

https://ardalis.com/add-images-easily-to-github

***

Deleting and Cleaning Up Local and Remote Branches

https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-locally-and-remotely

![image](https://user-images.githubusercontent.com/19944056/56009194-c8c7dc80-5c93-11e9-8eca-becef21c44df.png)

***
Git
* git branch -D branchName
* git branch -d branchName
* git merge branchName


***

*  https://datree.io/blog/top-10-github-best-practices/

***

*  https://help.github.com/en/articles/about-git-rebase
*  https://help.github.com/en/articles/about-pull-request-merges


***

Have you read the Happy Git and Github for the useR e-book?: https://happygitwithr.com/ (written by Jenny Bryan, a Canadian stats professor who now works for RStudio). I used it a little bit when I was learning the basics of Github for R, and I’ve been re-reading it and it’s pretty useful. Some of the chapters/sections I would recommend:

·         Git Fundamentals Section (Chapters 20-23). In particular, Chapter 22 discusses the basics of branches.

·         Daily Workflows Section (Chapters 24-31). Chapters 28 and 29 discuss forking, and there are a few key things to note here: after forking a repository, they recommend that the new user makes a new branch (not the master branch) on their forked repository, and make all their commits to the new branch. Apparently it’s also not possible to use GitHub to pull “upstream” changes from the original repository, which could makes things challenging. Based on this information, it seems like having contributors work on separate branches (and then merging to the master branch) might be a better workflow for this project than having contributors fork, work on separate branches on the forked repo, and then try to merge.

Chapter 8 discusses Git clients, i.e. separate interfaces for doing Git commands (sort of like what we currently are doing via RStudio, but more organized and in a separate tool/program). Git Desktop is an example of a Git client, but this book strongly warns against using Git Desktop because apparently there are a lot of shortcomings, so that’s something to keep in mind. I used the Git client Sourcetree when I was learning the basics of how to use Git/Github and R, and there were some challenges getting it set up and linked with Git and R, but once I got past that hurdle, it was useful and easy to learn.


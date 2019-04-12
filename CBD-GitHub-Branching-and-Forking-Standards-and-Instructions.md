Deleting and Cleaning Up Local and Remote Branches

https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-locally-and-remotely

![image](https://user-images.githubusercontent.com/19944056/56009194-c8c7dc80-5c93-11e9-8eca-becef21c44df.png)



After merging a branch I'm able to delete the branch on remote. But they are still listed in the pop-up in RStudio. How can I delete them? https://community.rstudio.com/t/delete-branch-in-rstudio-pop-up/15465
*  Have you already fetch the change from remote repository to local repository?
*  git fetch should update but git fetch -p could be used to prune remote-tracking branches no longer on remote
*  Then you may need to deleted local merged branch by hand with git branch -d <branch>.
*  git branch --merged will show you the merged branch you can delete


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


***

In keeping with standard GITHUB practice, CCB has adopted two procedures to contribute to the projects modular code.

For contributors making changes to one file of the CCB, or contributors who plan to have limited edits applied in a limited amount of time, or contributors working in a collaborative sub-team to edit 1-2 files, forking of the CACommunityBurden repository is suggested. This is primarily to capture the final product in version control. To proceed:
* The contributor will make a github account.
* From the CCB repository page (https://github.com/mcSamuelDataSci/CACommunityBurden), the contributor will Fork the Repository by selecting the Fork option in the top right corner. After the repository is generated, the contributor will rename the forked repository with their initials (eg. CACommunityBurden-MI) by selecting the Settings tab under the repository names.
* The contributor can now edit the desired file in their forked copy of the repository. For general steps to set-up the repository in R see here. Contributors will map to the forked repository url instead of the CCB repository (https://github.com/mcSamuelDataSci/CACommunityBurden). When making edits, contributors will stay on the master branch.
* Pull requests can be made and merged in the master branch of the forked repository as necessary.
* When all edits are done to the desired 1-2 files, the contributing repository owner will use the "New pull request" button found on the Code tab. The defualt compare changes menu should display the the main repository and the forked repository. Create a pull request to merge repositories on github
* The main repository owner (Michael Samuel) will review the suggested changes in R by mapping directly to the contributors URL.
* If the changes are accepted, the repository owner will accept the changes on the Github website and the forked repository will need to be deleted by the contributor.

For contributors making changes to more than one file of the CCB, or contributors who plan to have on-going edits applied in an extended amount of time, or contributors working in a collaborative sub-team to edit 3+ files, branching of the CACommunity repository is suggested. This is primarily to capture the on-going editing process in version control. To proceed:
* Request to be added as a collaborator. A branch will be created by the main repository owner (Michael Samuel).
* The contributor can now edit the desired file in their branched copy of the repository. For general steps to set-up the repository in R see here.
* When edits are done to the desired file, the branch owner will use the "New pull request" botton found on the Code tab. Alternatively a pull request can be created in R.
* The main repository owner (Michael Samuel) will review the suggested changes in R by reviewing the contributors branch.
* If the changes are accepted, the repository owner will accept the changes and assess if the branch needs to be deleted.

If a branch/fork stays open for an extended amount of time, it is up to the contributor to update their branch/fork with the most recent CCB repository files by creating a pull request from the main CCB repository to the branch/fork.
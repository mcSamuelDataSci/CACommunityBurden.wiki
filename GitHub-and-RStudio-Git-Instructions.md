* Create a GitHub account at https://github.com/

* Get setup to use Git with RStudio (selected/edited instructions from https://support.rstudio.com/hc/en-us/articles/200532077?version=1.1.453&mode=desktop):
  *  install Git using the appropriate method for your platform (probably Windows) here: http://git-scm.com/downloads
  *  activate Git in RStudio on your system:
     * Open R Studio
     * Go to Global Options (from the Tools menu)
     * Click Git/SVN
     * Click Enable version control interface for RStudio projects
     * If necessary, enter the path for your Git executable where provided
       * probably in a folder like:  c:\Users\YOURUSERNASME\AppData\Local\Programs\Git\bin
     * Installation does not seem to be need  “RSA key for SSH”
  * RStudio's version control features are tied to the use of Projects
  * Create a new project based our remote CCB GitHub repository
    * Execute/open the New Project command (from the Project menu)
    * Choose to create a new project from Version Control
    * Choose Git
    * Provide the repository URL, https://github.com/mcSamuelDataSci/CACommunityBurden, (and other appropriate options)
    * click Create Project
  * Add user name and email to R-Git in the "command window"
    * Ben or Michael, need to add instructions for this
 
***
 
  * To avoid having to enter login and password when, committing and pushing from RStudio to GitHub: Install credential manager: https://github.com/Microsoft/Git-Credential-Manager-for-Windows/releases/download/v1.16.2/GCMW-1.16.2.exe

***

  * Nice git cheat sheet: https://ndpsoftware.com/git-cheatsheet.html
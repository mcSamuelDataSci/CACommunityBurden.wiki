1. Create a GitHub account at https://github.com/
2. Michael needs to add you as a collaborator before everything below will work

3.  Get setup to use Git with RStudio (selected/edited instructions from https://support.rstudio.com/hc/en-us/articles/200532077?version=1.1.453&mode=desktop):
    *  install Git using the appropriate method for your platform (probably Windows) here: http://git-scm.com/downloads
    *  activate Git in RStudio on your system [note: if you have installed Git a long time ago, it would be good to update or install a new version]:
       * Open R Studio
       * Go to Global Options (from the Tools menu)
       * Click Git/SVN
       * Click Enable version control interface for RStudio projects
       * If necessary, enter the path for your Git executable file in the box provided
       * it is probably in a folder like:  c:\Users\YOURUSERNAME\AppData\Local\Programs\Git\bin
       * As far as I can tell, ignore the "SVN Executable" and “SSH RSA Key" boxes
4. EXIT R and get back in
   * RStudio's version control features are tied to the use of Projects
   * Create a new project based our remote CCB GitHub repository
     * Create a new project
     * --> File --> New Project --> then choose _**"Version Control"**_
    * Choose "Git"
    * Provide the repository URL, https://github.com/mcSamuelDataSci/CACommunityBurden, (and other appropriate options)
    * Name the "Project Directory Name" "_0.CBD_"
    * CDPH staff should create this project right off your "h:" drive (rather than in a subfolder). For all others, good to create this in any in "top level" (i.e. a "root" directory) location, like "c:" or "h:". It **can** be another logical sub-directory (i.e. folder) like  "myProjects" or something, but putting it in a "root" location will help simplify sharing. 
    * click "Create Project"
 
5. to "Activate" git with a new project if needed
   * Open that project
   * _Tools_ --> _Version Control_ --> _Project Setup_
   * Select _Git/SVN_ ->  from "Version Control System" select _Git_  -->

 * Add/edit your user name and email to RStudio-Git in a "_command window_". Access a command window via the "Terminal" tab next to the "Console" tab
    * git config --global user.email "email@example.com"
    * git config --global user.name "Mona Lisa"
 
  

***
 
  * To avoid having to enter login and password when, committing and pushing from RStudio to GitHub: Install credential manager: https://github.com/Microsoft/Git-Credential-Manager-for-Windows/releases/download/v1.16.2/GCMW-1.16.2.exe

***

  * Nice git cheat sheet: https://ndpsoftware.com/git-cheatsheet.html
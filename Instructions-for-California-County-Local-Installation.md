* Install R onto your local machine
* Install RStudio onto the same machine

* Not essential, but very beneficial for collaborating with CDPH CCB Team
  * sign up for [GitHub account] (https://github.com/)
  * install Git on same local machine
  * **Fork** the [CCB GitHub site](https://github.com/mcSamuelDataSci/CACommunityBurden) to your GitHub account
  * set up RStudio to interface with Git/GitHub, following step 3 of the instructions [here](https://github.com/mcSamuelDataSci/CACommunityBurden/wiki/CBD-GitHub-and-RStudio-Git-Instructions)
  * "clone" the CBD proeject, following step 4 of those same instructions, **except**  use **your** repository version (not mcSamuelDataSci)

* If you can not or do not want to use the steps above
  * create a new folder on your machine named "0.CBD"
  * go to the [CCB GitHub site](https://github.com/mcSamuelDataSci/CACommunityBurden), and use the "clone or download" button to download the project files to your local machine; extract all the folders and files directly into the "0.CBD" folder

* IF, planning to share local version via internet, sign up for shiny.io account (various pricing including free) or set up local Shiny server ($10K) 



THIS SECTION NEEDS MORE INTRODUCTORY DETAIL SOON

* From RStudio (or R or some other GUI)
  * Run /0.CBD/myUpstream/A1.install_packages.R
  * Open /0.CBD/myUpstream/B2.process_California_raw_death_data.R
  * Use File -> Save As... to save your own version, replacing "California" with your CountyName 
  * EDIT /0.CBD/myUpstream/B2.process_CountyName_raw_death_data.R
    * change XXX to location of local VRBS data file
    * change XXX
    * delete or comment out all lines in "California State Death Files (>2004) Section" (about lines...)
    * un-comment out line in "California Local Health Jurisdiction Death File Section"
    * delete or comment out all lines in "California State Death Files (2000-2001) Section"
    * delete lines XXX, unless you want to have a data set with "fake" data to experiment with
      * if so, edit line XXX to a smaller number
  * Run this new file
  * Pray that it works
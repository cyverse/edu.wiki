hi

**Travis current idea:**
I think for the capstone students will want to go through the majority of the processes with a new set of data. Each group will share a git repo on github, as well if possible share a datastore (I believe this is easily doable with sharing a url?) with a data set of their choosing. They will do all of this in the atmosphere unless mentioned otherwise (likely at the end to demonstrate being able to transfer data from a repo between atmo and local).

Idealy the workflow will be such to cover the major topics:
# Capstone Introduction:
1. Explain that what the capstone is: bringing everything they've learned together on a new project
  1. Brief overview of the capstone
    1. Commandline
    1. Data wrangling
    1. Data visulaization
1. What is atmosphere
2. What is the datastore
2. Explain+show how to get the data for the capstone
  1. Go into more detail with the below steps


# Capstone Steps
### Getting an instance on atmosphere (if not already done)
1. Go to http://www.cyverse.org/atmosphere
2. Under "**READY TO GET STARTED?**" click on "**LAUNCH ATMOSPHERE**"
3. Log in to your CyVerse account
4. Go to "**Projects**" found on the top bar
  1. In the upper right, click on "**Create New Project**"
  2. Give the project a name and description
5. Click on the project
  1. Click on new
  2. Select "Instance"
  3. Go to "Show All"
  4. Search for "Software Carpentry" and click on the first instance
  5. Make sure the provider is "iPlant Cloud - Tucson", feel free to rename the project

### Git Collaborating (If doing group repo, and not class repo)
1. Groups member A, go to: https://github.com/tjstruck/SCW_June_Capstone/tree/master
2. Fork the repo
3. Go to "Settings" -> "Collaborators" -> search for group member B's git username and click their name, then click "Add Collaborator"
4. Group member B, accept the invite in the email that went to the email you signed up to Github with.

### Commandline - Atmosphere Set-Up:
1. Open Shell and input "YOUR_USERNAME@INSTANCE_IP_ADDRESS"
  1. Example: tjstruck@111.111.111
2. Clone the group/class repo
  1. git clone "URL_TO_GROUP_MEMBER_A_REPO"
3. Navigate to your group folder
  1. Group Member A make a script (touch command) use Git commands to add, commit, and push (may need to do Git push origin master) the file you just made
  2. Groups member B do Git pull and make sure you now have a new file made by group member A.

4. Get Jupyter working on the Atomosphere
  1. Enter the command: jupyter notebook --no-browser
  2. Open a new Shell/Terminal window
    1. Enter: ssh -NL 8157:localhost:8888 YOUR_USERNAME_HERE@YOUR_IP_ADDRESS_HERE
      1. This is your CyVerse username and the IP of your atmosphere instance
    2. Enter your CyVerse password and you should be good, LEAVE THIS WINDOW OPEN
  3. In an internet browser go to: http://localhost:8157
    1. Jupyter notebook should now be open for you

6. Refreash - we need data

4. iinit
  1. host: data.iplantcollaborative.org
  2. port: 1247
  3. zone: iplant
  4. username: cyverse username
  5. password: cyverse password

5. Group member B, enter: ils
6. Group member B, go to Datastore
  1. Group member B, enter: iget /iplant/home/shared/workshop_material/SoftwareCarpentry/data/gapminder-FiveYearData.csv
  2. Group member B, make a directory for the data (mkdir)
  3. Group member B, move (mv) gapminder data to data folder
  3. Group member B, git add, commit, and push the gapminder data

7. Explore the data!

8. Group member A, pull

9. Group member A, open Jupyter notebook
  1. Group member A, Open the scrip
  2. Group member A, Annotate the script
  3. Group member A, Initial script

10. Make a figure with subplots A and B

### Commandline - Local Set-Up:
1. Clone the group repo
  1. git clone "URL_TO_GROUP_MEMBER_A_REPO"



1. Each student will get an initial folder linked to a git repo and their partner
2. Each student will pull in the data they are interested in using or are given for the capstone (depending on when we decide) and put in a folder they make called raw_data
3. Students will check their data on the commandline to make sure it looks good. 
  1. We will need to decide if the data the use will have issues visible (within the first or last few lines) from the commandline or not
4. Each student will push their (chosen?) data file to the datastore

### Python Data Wrangling:
1. Students will pull data into Pandas and check it for consistency
2. Students will repair anything inconsistent in the data if there is an inconsistency/error
3. Each or one student will start a script called 'scw_june_teamnumber.py' with proper annotation at the beginning
4. Student(s) will push this script to their repo. 
  1. If only one student starts the script, they will push it to the repo for their partner to pull it down.

### Python Data Viz:
1. Each student works on their script making a plot of the data they are interested in (if need be we can assign the plot)
2. Whichever student finishes first will push their script to the repo
3. The other student, when they finish, will need to prepare to push and pull. They will then deal with any merge conflicts and push the script (which should now produce 2 plots when ran).
4. The student that pushed first now pulls and deals with any merge conflicts so now both students have a script that produces 2 plots.
  1. May ask them to modify the script in some way to cause a merge conflict

# Possible Data Sets:
* Titanic: https://github.com/amercer1/titanic_data_exploration.git
* GDP/Gapminder: http://www.gapminder.org/data/
* R lesson Gapminder: http://tinyurl.com/qb83k3z
* 

# Temp Repo:
* https://github.com/tjstruck/SCW_June_12_2016_dry_run_test.git
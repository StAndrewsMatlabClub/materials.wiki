Introduction to Version Control using Git


Before Session:
Create a GitHub user account: https://github.com
Install GitKraken: https://www.gitkraken.com/download


Checklist for each person: 
GitKraken Installed (Or other git GUI) 
GitHub User account
Added to StAndrewsMatlabClub group: https://github.com/StAndrewsMatlabClub


What is Version control:

“UNDO” for projects.

How many of you have seen files like the following?
Draft_report.doc
Draft_report_jma.doc
Draft_report_jma_final.doc
Draft_report_jma_final_3.doc


Version Control:
It’s a safety net: For videogamers think of it as a save system 
It organizes your work
It helps you find problems when they do happen. 
It makes collaboration easier
 

Overview of Git

Today we’re going to be using Git. In my experience Git works the best for scientific software development.  

Git is a specific version control system. 
Fundamentally, git is distributed. That means that your local computer contains everything and doesn’t need the internet to work. 
 

Check if anyone has prior experience with version control and warn them that git metaphors are different, and the same commands do different things. 


Explain the differences between Git, GitHub, and GitKraken
Git -> Jpg/Mpeg/Gif
GitHub -> Facebook/Reddit/Snapchat
GitKraken -> MS Paint/ Photoshop/iMovie


These tools enable many ways of working.  I’m going to first describe the building blocks.  Then we will work on hands on examples of how to utilize these tools as part of a “workflow”. 

The basic pattern of git is:
Edit -> Stage -> Commit 

Edit: Make your changes, do work.
Stage: Collect the information you want to include in the snapshot
Commit: Make a “snapshot” 

As you do this you build up a ‘history’.  Allowing you to easily go back to any point.  
 
All of these steps we can do on your own computer (aka “local”) using GitKraken as a GUI interface for git.  The next important piece is the remote repository.  In our examples today we will be using GitHub as the remote repository. You can think of the remote as the “cloud”.  You need to do an explicit action to put your local changes into the remote.  The usual word for this is “push”.  But be aware that different programs can use different names for this like: sync or publish.

You “push” your local changes to the remote.  
You “pull” changes from the remote into your local copy.


First Hands On: Tracking revisions of a paper:

I’ve found that sometimes coding can get in the way of learning how to use version control. So to start with, instead of using matlab code we’re going to use writing a paper as an example. For the intro everyone will work in their own repository. I’m using some online tools to organize a “github” classroom.  

Use the following link to create a GitHub repository for the first exercise. It handles a bit of the administrative work for setting things up and allows us to focus on interacting. 

 https://classroom.github.com/assignment-invitations/5a09ff189f5e371d82b4a0be9d4545cd

Create the repository using the website

Now go into GitKraken

Choose File -> Clone, Pick the GitHub.com tab  

First pick a place to put the code. In the “Where to Clone” box browse for a directory.  For today I would suggest creating a matlabclub directory and putting it there. 

Next, the middle box is for the repository to you’re going to clone. You should see a heading “StAndrewsMatlabClub” and under it “introduction-USERNAME” 

The final box tells you exactly where it’s going to place the project.  When you’re happy hit the Clone button.

Now you’ve got your first repository and we can start using git.

Now open the paper.txt file with any text editor.  This file contains headings for the paper. You should notice that there are some mistakes (Bugs!) in the headings.  Go ahead and fix the headings.

Now we’re ready to keep track of these changes. Go back to GitKraken.  Now we’re going to add the changes we made to the version tracking repository.   You should see a new line in the middle pane with // WIP  [*1]

Before we can add to the repository we need to “stage” the changes. You should see a list of all unstaged files in the left pane.  Go ahead and click on paper.txt it should show you what you changed.  Then click “stage file”.   You can’t commit until you’ve entered in a message.  The summary should be a short overview of the changes.  With a longer description if needed. 

Now let’s do that a few times.  Go ahead and add some text to each of the sections and make a few commits.

Nothing we’ve done here has changed the “remote” repository.  In order put our changes into the remote repository we have to execute a “push”. Notice that there are two master labels in the middle pane.  The one with the laptop icon represents your local repository. This should have several commits beyond the remote repository. The easiest way to put your changes in the remote is to click the up arrow on the top toolbar. 


Second Hands On: Building a group project. 

Ok Now we’re going to hit the accelerator and jump into doing an advanced group project.  

# Learning the GitHub Language
GitHub is intended to allow multiple users to build and edit software tools.  Once you learn the language, it's a very intuitive ecosystem.  The most important words are **Repository, Branch, Commit, Pull Request, Issues, and Fork.**

## Repository
The repository is where all files associated with a tool are stored.  It's basically the entire development environment for a particular project.  If you wanted to start building a new tool, you'd create a new repository. If you wanted to download or edit a current tool, you'd visit that specific repository. 

![Repository Image](https://github.com/HargroveCA/Hargrove-GitHub-Standards/blob/master/Images/Repositories.png?raw=true)

## Branch
A branch is used to experiment and add new changes or features to a repository.  A branch is basically a copy of the current, deployed version of a repository (also known as the **MASTER BRANCH**).  Creating a branch allows you to edit a tool/repository without affecting the released version (or other teammates' branches).  

_**Note: Add link to Hargrove Naming Branch Standards Here (cbrumfield-hca)**_

![Branches Image](https://github.com/HargroveCA/Hargrove-GitHub-Standards/blob/master/Images/Branches.png?raw=true)

## Commit
A commit is a historical record of changes made to a branch (adding, editing, or deleting). Commit messages should always be included in commits to help other contributors follow branch changes.

_**Note: Hargrove Commit Standards Here (cbrumfield-hca)**_

![Commits](https://github.com/HargroveCA/Hargrove-GitHub-Standards/blob/master/Images/Commits.png?raw=true)

## Pull Request
A pull request is a request from a contributor (to the rest of contributing community) to provide feedback on their commits/changes.  Pull requests start the review process associated with adding new features, updates, or fixes to the MASTER BRANCH of the tool.  

![Pull Request](https://github.com/HargroveCA/Hargrove-GitHub-Standards/blob/master/Images/Pull%20Request.png?raw=true)

## Deploy

_**Note: Add "Deploy description and image here (cbrumfield-hca)**_

## Issues
An Issue is a message to the contributing community about a bug or feature request.  An issue can be used to start a conversation about something you'd like to see a tool include, or a problem you've experienced with the tool.  Issues can be open or closed based on the resolution or feasibility of the request.

_**Note: Add issues image here (cbrumfield-hca)**_

## Fork
A fork is similar to a branch, however a fork clones (copies) the entire repository (including all approved branches).  A fork might be created if there is value in the continued development of a tool in different directions.  For example, if we created a tool that makes a database, we might then fork this tool to create a final tool that manipulates this database in different ways.  Unlike a branch, a fork is not always intended to be merged back into the MASTER BRANCH when commits are accepted. 

_**Note: Add fork image here (cbrumfield-hca)**_

## Bringing it All Together

Let's say we've released version 1.0 **MASTER BRANCH** of Corey's "Monogram Your Nickname on an FRC" tool.  A new **REPOSITORY** has been created, including all the necessary files, a README document, and a tutorial on how to use the tool (Corey's very proud).  Virgis comes along and says, "Hey, that's a cool tool, I want to personalize my FRC too!"  The problem, however, is that Virgis will be working in Jordan, but Corey's tool can only monogram English language characters.

Virgis decides to create a **BRANCH** of Corey's tool, beginning work on adding Arabic language functionality.  He changes some of the current code, adds some new files, and creates an Arabic database... completing a ton of **COMMITS**.  It's hard work, but Virgis is a capable fellow, so he finishes his additions and submits a **PULL REQUEST**.  (Way to go Virgis!)  Corey reviews the **PULL REQUEST** and thinks "Daaaaaannnnngggggg Virgis... get you some."  He approves the **PULL REQUEST** and merges Virgis's changes into the **MASTER BRANCH**.  Now Corey's tool has both English and Arabic functionality!

Meanwhile, Thomas Roth has been lurking in the shadows.  He see's Virgis's additions and gets excited.  He wonders if he can use what Virgis has built to add another language to Corey's tool... Alabama-neese.  However, Thomas isn't interested in monogramming FRC's, he wants to monogram Nick Saban autographs on new-born baby blankets.  In other words, Thomas has a new purpose for the tool that deviates significantly from the tool's original intent.  He therefore creates a **FORK** of the current **REPOSITORY**.  This **FORK** copies the the entire **REPOSITORY**, including Virgis's **BRANCH**.  

Thomas works day and night to finish his tool and finally completes his masterpiece.  His **FORK** is not merged back into the **MASTER BRANCH**, but instead is **DEPLOYED** as a separate tool.  New Alabama mothers everywhere are eternally thankful to Thomas.  Their babies can sleep more deeply than ever while wrapped in all winning arms of King Saban's mark.  
  

# Excellent Additional Resources

https://guides.github.com/introduction/flow/

https://guides.github.com/features/issues/
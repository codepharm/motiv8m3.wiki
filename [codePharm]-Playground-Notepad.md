[Git Cheatsheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet) | [Git Tutorials](https://www.atlassian.com/git/tutorials) | [MDN Web Docs](https://developer.mozilla.org/)

## General Good Practice :P 
* Before you work on tickets, make sure your main/master branch is up to date with the remote repo’s main/master.
* Clean up your local repo (delete any old branches/issues that were already merged/closed). 
* Check that project board is up to date. 
* Remember to assign your ticket to yourself.
* IMPORTANT: Create a branch in your local repo first before you make any changes (git checkout -b _branch-name_).
## Terminal Good Practice ^_^
* pwd (always check you’re in the correct directory)
* git status (always check for unstaged changes and commits)
* git branch (always check the branch you’re on and update/clean up your tree)
* git pull (always check if you’re up to date with remote repo)
* Use git switch _branch-name-of-PR_ instead of git pull when reviewing pull requests

## Format
### Format for creating a branch: 
State an action, the ticket# you’re working on, and a short description.<br>
Example: git checkout -b _add/11-background-color_

### Commit Message Style: Present-Tense Imperative Style 
Type out the message as if you’re telling your code to do something.<br>
Example: git commit -m “_add background color_”<br>
Good Practice: Match branch name to commit message name.

### Format for pull-request comment: 
Say what you did, where you did it, and include the file name.<br>
Example: “I added the font color for h1 tag in the index.html file.”<br>
Good Practice: Link your pull requests to your tickets before requesting code review <br>
Good Practice: <br> 
* Start the PR name with the ticket/issue number in brackets
* Use plain text to describe what the PR changes
* Be more detailed than the branch name, but still concise

### Format for review/approval comments:
Just short summary of how you reviewed and verified the changes (depending on complexity)<br>
Example1: “Pulled down this branch. Use live server to verify changes (optional to specify changes here).”<br>
Example2: “Pulled down this branch. Use live server to verify changes (added font color to h1 tag hello world) and viewed post on repo discussion board.”

## Stuff we want to know :P
**Adding a FORGOTTEN file to your most recent commit:**<br>
git add _forgotten-file-name_<br>
git commit –amend<br><br>

**UNDO most recent commit:**<br>
git reset HEAD~


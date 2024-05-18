# Pull Request Review

### Guidelines
* Create an issue/task on Jira if needed
* Sync any new changes to local ```git pull```
* Create a new branch (if you haven't already) ```git branch <branch name>``` and checkout to your branch ```git checkout <branch_name>```
  - If you need to delete a branch ```git branch -d <branch name>```
* Double check where you're currently modifying files ```git status```
* Modify files and check again ```git status```
* Stage changes for commit using ```git add <file1_path> <file2_path> ...``` or ```git add .``` for all
* Update branch as needed and check modified files ```git status```
* Commit to current branch ```git commit -m "add your message here"```
  - Note: The message should usually be the task it is correlated to in Jira. If is there no associated task, make sure the message clearly states what changes were made.
* Push to remote server ```git push``` or ```git push origin <branch_name>``` (branch_name should NOT be main!)
* You can now review your pull request on GitHub and assign it to someone
* Add in description closes/fixes/resolves #task_number to link Jira task
* Communicate through Discord and create threads for conversations.
* NEVER EVER edit main, create a branch!!!
* If assigning or have been assigned a PR, please make the sure that all work is done properly


### Checklist
* Message on discord to see who's available to review the PR.
* Create a PR with comments on what has been changed.
* If changes need to made to the PR, submit a "changes requested" comment to that a conversation can start within the same PR instead of creating a new PR.
* Once reviewed, message on discord to let the submitter know that the PR is ready to merge.
* Make sure to delete branches to keep the Repo clean.

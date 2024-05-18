# GitHub Tutorial Page

## General
Git

## Relevant GitHub Features

### Branches

Branches are essentially the repository copied to another workflow so that you can make changes without altering the main code (or main branch). They allow developers to work on separate features of bug fixes without affecting the main codebase. We are going to be requiring that you must have a branch PR to affect main. This is simply good practice and will protect us from making mistakes that force us to roll back main. Like everything on GitHub, there are two ways that you can interact with branches. The first is on the GitHub website, and the other is through an IDE such as VS Code. If you use an IDE, here are some commands to get you started with branches:
* Create a Branch: Use the ```git checkout -b``` to create a new branch locally. Addionally you can use ```git switch -c Branch_Name``` to create a new branch and switch to it
* Switch Between Branches: Use ```git switch``` or ```git checkout``` to switch between branches locally
* Merge Branches: Once you are happy with how your branch looks, merge it to the main branch via a pull request on GitHub [Pull Request Review](Pull-Request-Review)
* Delete Branches: After merging, you can delete the branch from within the Completed PR. Additionally, you can delete it locally with ```git branch -d Branch_Name```

# GitHub Tutorial Page

## Relevant GitHub Features

### Branches

Branches are essentially the repository copied to another workflow so that you can make changes without altering the main code (or main branch). They allow developers to work on separate features of bug fixes without affecting the main codebase. We are going to be requiring that you must have a branch PR to affect main. This is simply good practice and will protect us from making mistakes that force us to roll back main. Like everything on GitHub, there are two ways that you can interact with branches. The first is on the GitHub website, and the other is through an IDE such as VS Code. If you use an IDE, here are some commands to get you started with branches:
* Create a Branch: Use the ```git checkout -b``` to create a new branch locally. Addionaly you can use ```git switch -c Branch_Name``` to create a new branch and switch to it
* Switch Between Branches: Use ```git switch``` or ```git checkout``` to switch between branches locally
* Merge Branches: Once you are happy with how your branch looks, merge it to the main branch via a pull request on GitHub [Pull Request Review](Pull-Request-Review)
* Delete Branches: After merging, you can delete the branch from within the Completed PR. Additionally, you can delete it locally with ```git branch -d Branch_Name```

### Pages

We have an infinite number of pages and they all use markdown. Get used to the syntax and don't be afraid to make more of them rather than using vertical space. To link another page you can use this form ```[Name of the Page](Link to the Page)``` Where the link to the page is usually just the name of the page but with hyphens instead of spaces.
* Ex) ```[My Page of Awesomeness](My-Page-of-Awesomeness)```

We have quite a few pages in our repo. Here is a rough guide with what they are and how to use them.

**Sprints**

Sprints are a part of the Agile framework. For us, they are a 1 month period in which we will plan what we are going to do, and asses how we did. Each sprint will have its own page. Look at the Sprint Sample page if you want to get a peak into what we'll be doing on them.

**Checklists**

This page is simple enough. When you are performing one of the activities that has an associated checklist, make sure to go through the checklist to make sure you are completing everything that the team expects of you. The important one here is for PRs so that you know how to do them. There will be others for our team meetings as well to make sure that we stay on track. Don't edit these on your own. If you want to make changes to them talk to the team about it and we will redefine our processes.

**Technologies**

This is a place where we put all of the technologies that we are using on the project. Simple enough right? This is the same thing as when you put on your resume what software you are familiar with. At the end of this project you should be able to take everything on there as a list and put it on your resume. The initial page (such as "Planning Software's), is where we have a quick description of the tech and how we are using it. Linked under that paragraph will be a page of information and resources that the team can use to get smarter on the tech. MAKE SURE TO ADD TO THIS. It'll help all of us.

**Team**

This is where our team information is for reference of anyone outside of the team to look at.

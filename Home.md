# Getting Started

Welcome to the official Aphrodite Wiki pages. These pages will contain some useful tips for you guys to follow throughout your project. This page is simply an introduction to Git and a generalization of use cases.


# What is Git?

Git is simply a protocol for managing code projects across teams. Git has a lot of useful features such as Branching, Pull/Merge Requests, Merge Conflict Resolutions, as well as some other things we'll get into as we go along. In this document I'll simply touch on some basics

## First Steps - Cloning

The first thing you're going to want to do is `clone` the repository. Basically, `cloning` is the process of taking the code from GitHub and making a local copy of it on your file system so you can work on the project on your own computer. This creates a local Git repository on your computer, complete with commit history.

## Saving Your Work - Commit / Push

Once you've done some work, the next thing you need to do is `commit` and push your `work`. What is a `commit`? A commit is basically, just a record of some changes made to the source code. Once you commit your work, your local Git repository has the updated history, but the remote system (GitHub) does not. The next step is to `push` your work. A push is basically sending that commit history from your local repository to the remote repository on GitHub.

## Working On Different Tasks - Branching

One of the biggest reasons to use Git to manage your code is its `branching` mechanism. Think of `branching` like a tree. In your Git repository you have a default `branch`, usually called `master` that is like a tree trunk. Then you can create a `branch` off of `master`, which is essentially the code from the `master branch` with some additional work you aren't ready to put into the `master branch`. 

Why do this? Remember, Git is about working in a team. What you want to do is have the `main branch` be your source of truth, e.i. it only contains code that has been tested and works, so that there is always a version of the app that works. Additionally, teamwork is all about effective branching, its one of the most important things you'll do with git. This allows you and your team mates to work asynchronously on different parts of the project. 

Lets go over an example. Lets say we have our project and one person wants to work on the login feature, and another wants to work on the register feature. Let's assume that you have a project that only contains the `master branch`. What you would do is create a `branch` off of `master` called feature/login, and your team mate creates a `branch` called feature/register. Now your repository looks like this

* master
  * feature
    * login
    * register

## Putting Your Work Together - Merging

Once you finish working on your feature you will do something called create a `merge request` or a `pull request`. Basically this tells your team mates that you are done with your code and you're ready to put it into the main project. This also allows your team mates an opportunity to review your work to catch any bugs you may have missed.

So lets say you finish your login feature before your team mate finished their register feature. You create the `pull request`, your team mates ok it and you complete the `merge request`. Now your repository looks like this

* master(contains login feature)
  * feature
    * register(does not contain login feature)

Now your team mate is in a situation where the master branch has work their feature branch does not. It is on your team mate to `merge` master back into their `branch` BEFORE submitting their `merge request`.

## Handling Conflicts - Merge Conflicts

It is inevitable that you'll run into `merge conflicts` which basically means that one (or many) of your files contain conflicting work with work that is in another `branch` you're trying to `merge` into. 

**It is CRITICAL that NO merge conflicts are merged into your master branch**

Let's look at the example from above. Your team mate has his feature finished, but their `feature branch` is behind the `master branch`, basically meaning there is work in `master` that is not in their branch. Your team mate now has to manually `merge` the `master branch` into their `branch` **BEFORE** submitting a merge request. This is really important.

## Cleaning Up - Closing Branches

When you're using a `branching strategy` like this, its easy to just have a whole lot of old `branches` hanging around. When you're `merging branches`, its important that you ensure that the `branch` that is being merged into master gets closed after the merge. This helps keep your repository clean and concise, and allows you to track work that has been done.

## Final Remarks

Make sure that you read over this document, and that you understand this document before starting to do this. Once you get this system down it will really start to work for you and make your team more effective. Also remember to keep an open line of communication with your team (Make sure you're always monitoring the Slack channel.) 

I will almost always get Slack notifications, so if you have questions feel free to post there.


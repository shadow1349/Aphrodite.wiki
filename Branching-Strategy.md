# Guide To Effective Branching

In the intro I talked about the basics of branching, now it's time to introduce an actual strategy to be followed when creating branches.

What that means is that there is one standard that everyone follows when working on different parts of the project. 

## The Strategy

The most effective branching strategy has already been sort of explained to you in the example in the Home page.

Here are the basics:

* The `master branch` is always the main trunk, and the source of truth.
  * This means that whenever your work is finished you MUST create a `pull request` so that your team mates can review your work and safely merge in your changes
* Any time you want to work on something you MUST create a separate `branch` to do so
  * All feature `branches` will have feature prepended to the path. For example if you create a login feature the `branch` will be called feature/login
  * All `branches` concerning fixing bugs will have bugfix prepended to the path with a descriptive name. For example if you are fixing a bug concerning a button click not working you would call the `branch` something like bugfix/submit-button-not-working
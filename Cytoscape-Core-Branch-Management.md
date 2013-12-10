## Introduction
Cytoscape core team should follow branching model discussed in [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) by Vincent Driessen.  There is a tool to help following this model called [Git Flow](https://github.com/nvie/gitflow).

## How to Commit Your Changes

### Development Phase
Commit your changes to **develop** branch.  Creating feature branches is encouraged.  Make sure you call:

```
git pull --rebase
```

before pushing your changed to upstream.  This keeps commit tree clean.


### Release Phase
Once we are ready for release, **release** branch will be created.  The naming convention is **release/VERSION_NUMBER**.  In this phase, this is the most important rule:
 
#### PUSH ALL YOUR FIXES TO RELEASE BRANCH
Once you fix a bug, commit your changes to  are review and issues are found, it is the developer's responsibility to revert the change or commit another fix.


#### DO NOT USE CHERRY PICK. DO NOT MIX FIXES AND NEW FEATURES IN SINGLE COMMIT
In general, if you need to use cherry-pick, something is wrong.  In this phase, you can still develop new features for the next version, but do not mix up new features and bug fixes.  If you need to work new features, work on develop and commit your changes only to develop.

When you are working on the new features for next version (for example, if the next release is 3.1.0, next version means 3.2.0)Simply you need to create commit

### Maintenance Phase
Our development workflow follows the classic git flow workflow:
http://nvie.com/posts/a-successful-git-branching-model/
https://softwareengineering.stackexchange.com/questions/255404/how-to-use-github-branches-and-automatic-releases-for-version-management

# Permanent Branches #
There are two permanent branches in the repo:
- `master` This is the branch that is pushed to the public repo for release
- `develop` This is the branch that holds the current working copy of the next version to be released (the 'alpha' version)

You should never make commits directly to either `master` or `develop`. Instead, you will always make a new branch, commit your changes, then merge the branch into the appropriate permanent (or other) branches.

# Building new features #
When you want to add a new feature, change how something works, or otherwise make substantial changes to the code, then you will make a "feature branch".

1. Create a new branch off of `develop`. Name it `feature/feature-name`
1. Make your commits to develop the new feature in the branch
1. Always test your branch and make sure it works, that R can build the package, etc.
1. When ready, create a pull request against `develop`
1. ****Developer**** Review the pull request and request/make changes
1. ****Developer**** When ready, merge the pull request into the `develop` branch. There are three options for merging the PR:
    - "Merge pull request": Default, merges the pull request as a block, but retains the individual feature branch commit history (keeps a good record, but might include a lot of work-in-progress commits that aren't necessary to keep the history of) 
    - "Squash and merge": Squash all of the commits of the feature branch into one, then merge (keeps the `develop` branch commit history cleaner).
    - "Rebase and merge": First moves the feature branch to the end of `develop`, then re-applies the changes and merges. (If not careful, this can potentially cause problems. But it should generally be fine.).
    - See more here: https://help.github.com/articles/about-merge-methods-on-github/
1. _Developer alternative_ Instead of creating a pull request, you can directly merge a feature branch into `develop` using one of these sets of commands:  

    ```
    git checkout develop
    git merge --no-ff feature/my-feature
    git merge --squash feature/my-feature && git commit
    git branch -d feature/my-feature
    ```

    ```
    git checkout develop
    git merge --no-ff feature/my-feature
    git branch -d feature/my-feature
    ```

    ```
    git checkout feature/my-feature
    git pull --rebase
    git checkout develop
    git merge --no-ff feature/my-feature
    git branch -d feature/my-feature
    ```

# Preparing a new release version #
1. When we are ready to make a new release version, we make a branch for it off `develop`. We name it `release/release-version-number`
1. Add a tag through the command using the following commands. Name the tag `v0.0.0`, where `0.0.0` corresponds to the semantic version number: `major.minor.hotfix`  

    ```
    git tag -a <v0.0.0> -m <tag-description>
    git push --tags
    ```
1. Now, no new features are added to this release branch. Only bug fixes.
1. Once we are satisfied that it is bug free and working, merge it into both the `develop` and `master` branches:
    ```
    git checkout master
    git merge --no-ff --squash release/release-version-number
    git checkout develop
    git merge --no-ff --squash release/release-version-number
    git branch -d release/release-version-number
    ```
1. Run the `build` script and push `master` to the public GitHub repo.
    ```
    Code forthcoming
    ```
1. When appropriate, build a CRAN release from the public GitHub repo and submit to CRAN.
    ```
    Code forthcoming
    ```

# Hot fixes #
When we need to make small bug fixes to a released version, we follow a similar protocol as for "release" branches. 

1. Make a new branch off `master`. Name it `hotfix/hotfix-version-number`.
1. Add a tag through the command using the following commands. Name the tag `v0.0.0`, where `0.0.0` corresponds to the semantic version number: `major.minor.hotfix`  

    ```
    git tag -a <v0.0.0> -m <tag-description>
    git push --tags
    ```
1. Make the bug fixes.
1. Once we are satisfied that the bug is fixed and working, merge it into `develop`, `master`, and the active `release` (if any) branches:
    ```
    git checkout master
    git merge --no-ff --squash hotfix/hotfix-version-number
    git checkout develop
    git merge --no-ff --squash hotfix/hotfix-version-number
    git checkout release/release-version-number
    git merge --no-ff --squash hotfix/hotfix-version-number
    git branch -d hotfix/hotfix-version-number
    ```
1. Run the `build` script and push `master` to the public GitHub repo.
    ```
    Code forthcoming
    ```
1. When appropriate, build a CRAN release from the public GitHub repo and submit to CRAN.
    ```
    Code forthcoming
    ```
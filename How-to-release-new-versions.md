## Creating a release branch
Release branches are created from the `develop` branch. For example, say version 1.1.5 is the current production release and we have a big release coming up. The state of `develop` is ready for the "next release" and we have decided that this will become version 1.2 (rather than 1.1.6 or 2.0). So we branch off and give the release branch a name reflecting the new version number:

    $ git checkout -b release-1.2 develop
    Switched to a new branch "release-1.2"
    $ ./bumpversion.sh minor
    Bump version: 1.1.5 -> 1.2.0

    Remember to:

        1. Update CHANGELOG.md
 
           <last commits messages>

        2. Commit changes:

        $ git commit -s -m "Bump version 1.1.5 -> 1.2.0" config/app.php CHANGELOG.md

        3. Push this branch to GitHub, in order to others know you are working on it.

        $ git push origin release-1.2

        4. Work with this branch, add bug fixes and final changes. Once you want to release version, create a PR to master.

        5. Tag the tree, from master:

        $ git checkout master
        $ git pull origin master
        $ git tag -m "Version 1.2.0" v1.2.0

        5. Merge to develop branch:

        $ git checkout develop
        $ git merge --no-ff release-1.2

After creating a new branch and switching to it, we bump the version number. Here, [bumpversion.sh](https://github.com/pacoorozco/probind/blob/master/bumpversion.sh) will change some files in the working copy to reflect the new version. The script will remember you to follow next steps to release a new version.

This new branch may exist there for a while, until the release may be rolled out definitely. During that time, bug fixes may be applied in this branch (rather than on the `develop` branch). **Adding large new features here is strictly prohibited**. They must be merged into develop, and therefore, wait for the next big release.

## Finishing a release branch
When the state of the release branch is ready to become a real release, some actions need to be carried out. 

First, the release branch is merged into `master` (since every commit on master is a new release by definition). Create a PR from release branch to `master`. Some test will automatically be called. Accept PR to merge changes on `master`.

Create a tag for this `master` and a release, too.

Finally, the changes made on the release branch need to be merged back into `develop`, so that future releases also contain these bug fixes.

    $ git checkout develop
    Switched to branch 'develop'
    $ git merge --no-ff release-1.2
    Merge made by recursive.
    (Summary of changes)

This step may well lead to a merge conflict (probably even, since we have changed the version number). If so, fix it and commit.

Now we are really done and the release branch may be removed, since we don’t need it anymore:

    $ git branch -d release-1.2
    Deleted branch release-1.2 (was ff452fe).

## Initial .gitconfig Settings


    [user]
        name = Firstname Lastname
        email = <email address>
    [core]
        autocrlf = true
        editor = notepad.exe
    [push]
        default = simple

Unless you are the know what your doing, it's probably a good idea not to push changes made to file permissions:

    git config --global core.filemode false


## Keeping Repositories Up to Date
To keep the primary Moodle branches up to date, we have to fetch the recent changes from the official moodle.git and push them to our own repository. To avoid problems with this **YOU SHOULD NEVER MODIFY THE STANDARD MOODLE BRANCHES**. *Never commit directly into master or the `MOODLE_XX_STABLE` branches*. These branches should always be fast-forwardable.

To keep our own repositories up to date, we register moodles remote repository as an upstream alias.  Then we use a script that can be run to fetch changes from that upstream repository and merge them into our own.

    cd moodle_repo_directory
    git remote add upstream git://git.moodle.org/moodle.git



The following script can be used to keep the standard Moodle branches on our repository synced with the upstream repository

    #!/bin/sh
    for BRANCH in MOODLE_{26..28}_STABLE master; do
        git push origin refs/remotes/upstream/$BRANCH:$BRANCH
    done

## Merging New Upstream Branches
Occasionally moodle with create a new branch (version) that does not exist in our repository yet.  If we try to push this new branch we would see an error such as the following:

>error: unable to push the unqualified destination: `MOODLE_XX_STABLE`
>
>the destination refspec neither matches an existing reg on the remote no begin with regs/, and we are unable to guess a prefix based on the source ref.

>error: failed to push some refs

To fix this error, we need to create the new branch in our public repository, using the following commands, replacing "`MOODLE_XX_STABLE`" with the name of the new branch we need to create.

    git checkout `MOODLE_XX_STABLE`
    git push origin `MOODLE_XX_STABLE`

----

## Rebasing changes to a current branch
Rebasing is a process when you cut off the branch from its current start point and transplant it to another points. Let's assume the following commit history exists:

         A---B---27/stable
        /
    D--E--F--G MOODLE_27_STABLE

From this here, if we issued the following command:

    git rebase MOODLE_27_STABLE 27/stable

we would see our new feature branch history looking like this:

               A--B--C  27/stable
              /
    D--E--F--G MOODLE_27_STABLE

You __WILL__ need to rebase your branch before submitting if the upstream branch you are working on was based on a now outdated commit.

A typical case would if be you create a new branch as a fork off the stable branch on Tuesday. Then on Wednesday the stable branch grows as changes from the last integration cycle are merged to it. To make diff's easy for review later on, you want to rebase your branch against the updated stable branch.

    git checkout `MOODLE_27_STABLE`
    git checkout 27/stable
    git rebase `MOODLE_27_STABLE` 27/stable
    git pull
    git push

__NOTE:__ Rebasing effectively rewrites the histroy of the branch. __Do not rebase the branch if there is a chance that somebody has already forked it and based their own branch on it.__

### Conflicts during rebase
During the rebase procedure, conflicts may appear. git-status commands reports the conflicted files. Explore them carefully and fix them in your editor. Then add the files with 'git add' command and continue.

    vim conflicted.php
    git add conflicted.php
    git rebase --continue

## Cherry-picking a single commit


## Creating Patches

When upgrading between major versions,  the easiest way to re-apply your local moodle changes is by generating a patch set and re-applying the core modifications over your new stable branch.  In the following example, let's assume we are currently on ``MOODLE_27_STABLE`` and we have our own local branch based on that called ``27/stable``.  Moodle has released a new stable branch, ``MOODLE_28_STABLE`` that we want to upgrade to.


    git checkout MOODLE_27_STABLE
    git pull
    git checkout -b 28/dev MOODLE_28_STABLE
    mkdir .patches
    # Create the patches - check you've got what you were expecting
    git format-patch -o .patches MOODLE_27_STABLE..27/dev

### Taking a look at what changes are in a patch
We can use ``git apply`` to easily find out what changes would be made by applying a specific patch.

    git apply --stat .patches/{patchname}.patch

This command does not actually apply the patch, but will show you the stats about what it will do.  If you open the patch file with any editor, you can see what the actual changes to be made are.

### Testing Patches before Applying
If you are interested in how troublesome a patch is going to be to apply, you can run git apply again with the ``--check`` argument to perform a test application of the patch.  Otherwise, the output generated should tell you more information about the trouble it's having that is causing the merge conflict.

    # check all patches in patch directory
    git apply --check .patches/*

    # check individual patch
    git apply --check .patches/{patchname}.patch

### Applying the patches

If you don't get any errors, the patch can be applied cleanly. To apply the patch, we will use ``git am`` instead of ``git apply``. We will alo issue the ``-3`` argument to tell git we want to try applying this as a 3-way merge.

    # Apply all the patches
    git am -3 .patches/*
    rm -rf .patches

    # Apply a single patch
    git am -3 < .patches/{patchname}.patch

---
## Resolving Conflicts

Type stuff on keyboard, bend over, cross fingers.  


## Integrating WinMerge in to Git

You can use WinMerge as your merge tool. Use the following commands from the Git Bash prompt to add these settings to your .gitconfig file (this only needs to be done one time):

Add the lines below. Pay attention to the single quotes wrapping the path to winmerge:
```
[mergetool]
    prompt = false
    keepBackup = false
    keepTemporaries = false

[merge]
    tool = winmerge

[mergetool "winmerge"]
    name = WinMerge
    trustExitCode = true
    cmd = "/c/Program\\ Files\\ \\(x86\\)/WinMerge/WinMergeU.exe" -u -e -dl \"Local\" -dr \"Remote\" $LOCAL $REMOTE $MERGED

[diff]
    tool = winmerge

[difftool "winmerge"]
    name = WinMerge
    trustExitCode = true
    cmd = "/c/Program\\ Files\\ \\(x86\\)/WinMerge/WinMergeU.exe" -u -e $LOCAL $REMOTE
```
# Contributing 

### If you're going to contribute, the first thing you need to do is to set up, or sync your environment:

1) Fork the repo.  This means you create a new repository in your own environment.  The fork button is on the github repository page, use your browser.

[More on forking](https://help.github.com/articles/fork-a-repo/#fork-an-example-repository)

2) Clone your fork.  This means you will copy the files from your personal repository to your local computer.  There is a clone button on your repository, so use your browser, or commandline:
```
cd ../WorkingDirectory/
git clone https://github.com/YOUR-USERNAME/Spoon-Knife
```
[More on cloning a fork](https://help.github.com/articles/fork-a-repo/#step-2-create-a-local-clone-of-your-fork)

3) Configure your fork so it can sync with the upstream repository.  By default, there is no upstream repository configured.  You should add the parent repository, otherwise you won't see new upstream code changes.  Use commandline:
```
cd ../GithubWorkingDirectory/Spoon-Knife
git remote -v
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```
[More on configuring your fork](https://help.github.com/articles/fork-a-repo/#step-3-configure-git-to-sync-your-fork-with-the-original-spoon-knife-repository)

4) Sync your fork.  This means download the newest code from the upstream repository you just configured, to your local hard drive.  You don't need to do this (steps #4-#6) if you created your fork right now, but you should sync your fork before you start developing features.  This step doesn't modify your online repository, only your local hard drive.  Use the commandline:
```
cd ../GithubRepository/Spoon-Knife
git fetch upstream
git checkout master
git merge upstream/master
```
[More on syncing your fork](https://help.github.com/articles/syncing-a-fork/)

5) Push the synced fork back to your personal online repository.  This will update your online repository with the files on your hard drive.
```
git push origin master
```
[More on pushing your fork](https://help.github.com/articles/pushing-to-a-remote/)

Once your environment is set up, you can begin adding code.

1) Create your new fork, and/or sync your existing fork with it's upstream.  You probably already did this in the steps above.

2) Create a branch.  Branches are often created to represent a new feature on a software project.  Maybe your branch is called "Fixing the random crash" or "Updating MinION fast5 keys"
```
git checkout -b [name_of_your_new_branch]
git push origin [name_of_your_new_branch]
git fetch [name_of_your_remote]
```



3) Make code changes.  Any editor you choose, just work on the local repository files on your computer.

4) Check in or push your code changes.

5) Merge your branch with your master branch.

6) Pull request the files back to the upstream repository.

7) Remove your feature branch, since that code is now in the main repository.

Many of these steps can be accomplished using a [Github Desktop GUI](https://desktop.github.com/).  It should follow the same general steps for modifying code, but the GUI may use different terminology.

When any of these steps fail, or if your files cannot be merged automatically, then use [Google](https://www.google.com/search?q=fixing+Github+merge+conflicts) to determine a solution.  Many people have already had the same problem you have.
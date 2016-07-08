# Contributing 

### If you're going to contribute, the first thing you need to do is to set up, or sync your environment:

1) Fork the repo.  This means you create a new repository in your own environment.  The fork button is on the github repository page, use your browser.

[More info on forking](https://help.github.com/articles/fork-a-repo/#fork-an-example-repository)

2) Clone your fork.  This means you will copy the files from your personal repository to your local computer.  There is a clone button on your repository, so use your browser, or commandline:
```
cd ../GithubRepository/
git clone https://github.com/YOUR-USERNAME/Spoon-Knife
```
[More info on cloning a fork](https://help.github.com/articles/fork-a-repo/#step-2-create-a-local-clone-of-your-fork)

3) Configure your fork so it can sync with the upstream repository.  By default, there is no upstream repository configured.  You should add the parent repository, otherwise you won't see new upstream code changes.  Use commandline:
```
cd ../GithubRepository/Spoon-Knife
git remote -v
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```
[More info on configuring your fork](https://help.github.com/articles/fork-a-repo/#step-3-configure-git-to-sync-your-fork-with-the-original-spoon-knife-repository)

4) Sync your fork.  This means download the newest code from the upstream repository you just configured, to your local hard drive.  You don't need to do this (steps #4-#6) if you created your fork just now, but you should sync your fork before you start developing features.  This step doesn't change your online repository, just local hard drive.  Use the commandline:
```
cd ../GithubRepository/Spoon-Knife
git fetch upstream
git checkout master
git merge upstream/master
```
[More info on syncing your fork](https://help.github.com/articles/syncing-a-fork/)

6) Push the synced fork back to your personal online repository.  This will update your online repository with the files on your hard drive.
```
git push origin master
```
[More info on pushing your fork](https://help.github.com/articles/pushing-to-a-remote/)

Once your environment is set up 

5) Make code changes.  Compile and run.  Add files 

6) Push the synced fork back to your personal online repository.  Do this when a) You just synced your fork, b) You changed code significantly, c) You're done working for the day.

6) 


https://help.github.com/articles/syncing-a-fork/



Configure your fork so that it's pulling
Forking a Repo, and configuring fork to sync with upstream:

Sync fork with Upstream:
https://help.github.com/articles/syncing-a-fork/
Syncing a fork means I only updated the LOCAL files, my repository fork wasn’t updated.  Still need to push the synced changes to my branch:
https://help.github.com/articles/pushing-to-a-remote/

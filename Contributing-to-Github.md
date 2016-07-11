# Contributing 

Here's some general/basic Github information on how to contribute to these projects.  The first thing you need to do is to set up your environment.  Using MinION-extractor-GUI as an example:

### Prepare your fork.

1) Fork the repo.  This means you create a new repository in your own environment.  The fork button is on the [github repository page](https://github.com/transplantation-immunology/MinION-extractor-GUI), use your browser.

[More on forking](https://help.github.com/articles/fork-a-repo/#fork-an-example-repository)

2) Clone your fork.  This means you will copy the files from your personal repository to your local computer.  There is a clone button on your repository, so use your browser, or commandline:
```
cd ../WorkingDirectory/
git clone https://github.com/YOUR-USERNAME/MinION-extractor-GUI
```
[More on cloning a fork](https://help.github.com/articles/fork-a-repo/#step-2-create-a-local-clone-of-your-fork)

3) Configure your fork so it can sync with the upstream repository.  By default, there is no upstream repository configured.  You should add the original project as the parent repository, otherwise you won't see new upstream code changes.  Use commandline:
```
cd ../GithubWorkingDirectory/MinION-extractor-GUI
git remote -v
git remote add upstream https://github.com/transplantation-immunology/MinION-extractor-GUI.git
git remote -v
```
[More on configuring your fork](https://help.github.com/articles/fork-a-repo/#step-3-configure-git-to-sync-your-fork-with-the-original-spoon-knife-repository)

4) Sync your fork.  This means download the newest code from the upstream repository you just configured, to your local hard drive.  You don't need to do this (steps #4-#5) if you created your fork just now, since you're already up to date, but you should sync your fork before you start developing features.  This step doesn't modify your online repository, only your local hard drive.  Use the commandline:
```
cd ../GithubRepository/MinION-extractor-GUI
git fetch upstream
git checkout master
git merge upstream/master
```
[More on syncing your fork](https://help.github.com/articles/syncing-a-fork/)

5) Push the synced fork back to your personal online repository.  Syncing only updated files on your hard drive, push will update your online repository with the latest code (including your changes).
```
git push origin master
```
[More on pushing your fork](https://help.github.com/articles/pushing-to-a-remote/)

### Modify Code and upload changes.

Once your environment is set up, you can begin changing/adding code.

1) Fork the project, or sync your existing fork with it's upstream.  See steps #1-#5 above.

2) Create a branch and check it out.  Branches are often named to represent a new feature or bug fix.  Maybe it is called "Fixing_mac_crash" or "Updating_fast5_keys"
```
cd ../GithubRepository/MinION-extractor-GUI
git branch
git checkout -b 'new_fast5_keys'
git branch
```

3) Make code changes in your Github work directory.  Use your preferred text editor.  There are likely some scripts included (*.sh or *.bat) to launch the project to get started.  

```
git commit -a -m 'added a new footer [issue 53]'
```

4) Check in or push your code changes.

```
git push origin 'new_fast5_keys'
git fetch 'new_fast5_keys'
```

5) Merge your branch with your master branch.

6) Pull request the files back to the upstream repository.

7) Remove your feature branch, since that code is now in the main repository.

Many of these steps can be accomplished using a [Github Desktop GUI](https://desktop.github.com/).  It should follow the same general steps for modifying code, but the GUI may use different terminology.

When any of these steps fail, or if your files cannot be merged automatically, then use [Google](https://www.google.com/search?q=fixing+Github+merge+conflicts) to determine a solution.  Many people have already had the same problem you have.
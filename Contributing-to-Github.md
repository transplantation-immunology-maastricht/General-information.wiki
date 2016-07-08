To contribute on one of these projects, you must first set up your environment (Steps #1 - #2):

1) Fork the repo.  This means you create a new repository in your own environment.  The fork button is on the github repository page, use your browser.
https://help.github.com/articles/fork-a-repo/#fork-an-example-repository

2) Clone your fork.  This means you will copy the files from your personal repository to your local computer.  Use your browser, or commandline:
git clone https://github.com/YOUR-USERNAME/Spoon-Knife
https://help.github.com/articles/fork-a-repo/#step-2-create-a-local-clone-of-your-fork

3) Configure your fork so it can pull code changes from the upstream repository.  This isn't configured by default, so otherwise you wouldn't see new code changes.  Use commandline:
git remote -v
git remote add upstream https://github.com/octocat/Spoon-Knife.git
https://help.github.com/articles/fork-a-repo/#step-3-configure-git-to-sync-your-fork-with-the-original-spoon-knife-repository



Configure your fork so that it's pulling
Forking a Repo, and configuring fork to sync with upstream:

Sync fork with Upstream:
https://help.github.com/articles/syncing-a-fork/
Syncing a fork means I only updated the LOCAL files, my repository fork wasn’t updated.  Still need to push the synced changes to my branch:
https://help.github.com/articles/pushing-to-a-remote/

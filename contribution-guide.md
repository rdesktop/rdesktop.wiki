# rdesktop contribution guide

Here follows a few steps how to work with GitHub and contribute to rdesktop for a developer. This guides assumes that you never do a commit on the master branch of your fork. It will just be kept up-to-date with upstream master branch. And used for creating working branches for pull-requests.

- Create a GitHub account

- Fork rdesktop project

- Clone your rdesktop fork

        git clone https://github.com/<github-username>/rdesktop.git

- Add and fetch an upstream remote for your cloned repository

        git remote add upstream https://github.com/rdesktop/rdesktop.git
        git fetch upstream


Now when you have a clone set up you can start contributing to rdesktop. Find an issue you want to fix and create a working branch for it. Commit your changes to this branch and push it to your fork of rdesktop on GitHub. When changes have been pushed you can create a pull-request from this branch to upstream rdesktop project.

 - First update your fork's master branch to upstream

        git fetch upstream
        git merge upstream/master
        git push origin/master

- Create a working branch which is used for creating a pull-request. This branch should only contain commit that fixes an issue.

        git checkout -b issue1234

- Commit code that fixes the issue1234

- Push the working branch with committed changes to your fork

        git push --set-upstream origin issue1234

- Now when visiting the rdesktop fork on GitHub, click on branches and create a pull-request for the working branch with your fixes.

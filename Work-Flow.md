```
vagrant up
vagrant ssh
cd workspace
git clone https://github.com/UofM-Capstone-HOA/HOA
cd HOA
bundle install
rake db:migrate
```

When you begin working on an issue/task, create a new branch. The branch name should start with the issue number, followed by a hyphen delimited short description, e.g. 1-sample-branch.
```
git checkout -b 1-sample-branch
```

Then, you will make the code changes for the task, stage the files, commit with a message, and push to that branch on the remote repository. Please do not push to master.
```
git add -A
git commit -m 'changed some things and such'
git push origin 1-sample-branch
```

Now, create a pull-request asking to merge into master, link to the issue in the pull request, and submit it.
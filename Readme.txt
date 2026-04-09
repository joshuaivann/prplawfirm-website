GIT Usage Guidance

git init: To initiate GIT Repository
git remote add [remote-name] [github-repo-link]: Link local repository to Github Repository (Preferably use 'origin' as remote name)
git add . : Stage all changes before commit
git commit -m "[commit-message]": To commit changes, add commit message to mark changes with short description
git branch -M [branch-name]: To create branch in local and github repository
git push (-u) [remote-name] [branch-name]: To push changes to github repository, options(-u) is to create new branch in remote while pushing
git checkout (-b) [branch-name]: To get the latest update of the local branch, options(-b) is to create new branch in local
git pull [remote-name] [branch-name]: To get the latest update of the remote branch

To create new repo from local and connect to remote:
git init .
git remote add [remote-name] [github-repo-link]
git add .
git commit -m "[commit-message]"
git branch -M [branch-name]
git push (-u) [remote-name] [branch-name]

To update changes from local to remote:
1. git add .
2. git commit -m "[commit-message]"
3. git push [remote-name] [branch-name]

To update changes from remote to local:
git pull [remote-name] [branch-name]
or
git fetch [remote-name] [branch-name]

Notes:
1. (.) means current directory, can be replaced to folder name that you want to execute;
2. PLEASE READ THIS DOCUMENTATION!!!

sewaktu2 ada update (selagi ngerjain)
1. git stash 
2. git pull origin dev
3. git stash pop 



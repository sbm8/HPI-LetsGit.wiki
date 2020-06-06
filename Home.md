# HPI - Let's Git Kurs
## State Model
1. working directory: untracked
2. working directory: untracked --> add --> staged (ready for commit)
3. working directory: staged --> commit --> committed (saved in repo)
4. working directory: edited / changed --> modified (different to committed version)
## Create a Local Git-Repo
1. cd <project directory>
2. git init --> creates the .git-directory (master)
3. git add <files> --> marks the files as staged
4. git commit -m 'version comments' --> adds the staged files to the repo
5. git rm <--cached> <files> --> removes files from repo and deletes them, --cached does **NOT** delete them 
6. git status --> lists untracked, modified and staged files
## Create a Remote Git Repo on https://github.com/
sbm8, b:gh, LetsGit
1. git remote add <alias=LetsGit> <url=https://github.com/sbm8/HPI-LetsGit> makes the remote repo known
2. git remote rename <alias=LetsGit> <new alias> changes the alias of the remote repo
3. git remote rm <alias> removes the remote repo
4. git clone <url> <alias> copies the entire remote repo to the local repo
### Tipp on how to start a new remote repo on GitHub
1. create an empty project on GitHub (must have README.md and possibly .gitignore)
2. clone project to the PC: git clone <url> <alias>
3. add and commit files to the local repo
4. git push <url> (ensure wallet has the credentials)





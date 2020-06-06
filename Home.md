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

[Working with GitHub](https://github.com/sbm8/HPI-LetsGit/wiki/Manage-Remote-Repo-on-GitHub)
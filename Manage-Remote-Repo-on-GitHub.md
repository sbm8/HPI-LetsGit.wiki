# Create a Remote Git Repo on GitHub

sbm8, b:gh, LetsGit

1. git remote add <alias=LetsGit> <url=https://github.com/sbm8/HPI-LetsGit> makes the remote repo known
1. git remote rename <alias=LetsGit> changes the alias of the remote repo
1. git remote rm removes the remote repo
1. git clone copies the entire remote repo to the local repo

## Tipp on how to start a new remote repo on GitHub

1. create an empty project on GitHub (must have README.md and possibly .gitignore)
1. clone project to the PC: git clone
1. add and commit files to the local repo
1. git push (ensure wallet has the credentials)

## Other commands

* git fetch (fetches files, but does not merge them into the local repo)
* git merge (merges / commits the fetched files into the local repo)
* pull = fetch and merge in 1 operation 

[back to home](https://github.com/sbm8/HPI-LetsGit/wiki)
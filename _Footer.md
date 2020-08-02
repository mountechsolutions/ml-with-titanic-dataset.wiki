Git Cheat Sheet

$ git config --global user.name"First Name Last Name"
$ git config --global user.email"your-email@gmail.com"
$ git config -- global color.ui true
$ git config -- list

Git Starting a repository
$ git init
$ git status

Git staging files
$ git add <file-name>
$ git add <file-name> <anotther-file-name> <yet-another-file name>
$ git add
$ git add --all
$ git add -A
$ git rm --coached<file-name>
$ git reset<file-name>

Git committing to a repository
$ git commit -m "add three file"
$ git reset --soft HEAD^
$ git commit --amend-m<enter your message>

Git pulling and pushing from and to repositories
$ git remote andd orgin<link>
$ git pus -u orgin master
$ git clone<clone>
$ git pull

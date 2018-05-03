
***
* git checkout origin master
* git pull upstream master
* git checkout -b feature-name
* work on a feature
* git add 
* git commit
* git push origin feature-name
* submit pull request
- if there are NO conflicts
*  - squash and merge
- if there are conflicts
*    - git pull --rebase upstream master
*    - fix conflicts
*    - git add
*    - git rebase --continue ( or --skip )
*    - repeat last three steps n times if needed

* git push origin feature-name -f
* squash and merge

* git checkout origin master
* git pull upstream master

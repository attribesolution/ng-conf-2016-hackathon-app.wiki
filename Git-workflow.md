## SETUP ##

### 1) FORK THE REPO ###

### 2) ADD remotes to pull from the chimchamp repo and push to heroku: ###

<pre>
git remote add upstream git@github.com:chimpchamp/system.git
git remote add stage git@heroku.com:chimpchamp-stage.git
git remote add beta git@heroku.com:chimpchamp-beta.git
</pre>

**YOUR REMOTES SHOULD LOOK LIKE THIS**
<pre>
system[master]/# git remote -v
origin  git@github.com:YOURNAME/system.git (fetch)
origin  git@github.com:YOURNAME/system.git (push)
stage   git@heroku.com:chimpchamp-stage.git (fetch)
stage   git@heroku.com:chimpchamp-stage.git (push)
beta   git@heroku.com:chimpchamp-beta.git (fetch)
beta   git@heroku.com:chimpchamp-beta.git (push)
upstream        git@github.com:chimpchamp/system.git (fetch)
upstream        git@github.com:chimpchamp/system.git (push)
</pre>
***

### Ensure your _master_ is  up to date : ###

1. `git checkout master`
2. `git pull upstream master`
3. `git push origin master # push changes chimpchamp changes to your fork`


===Hack hack hack ... 
We'll let you when and how to merge with upstream. 
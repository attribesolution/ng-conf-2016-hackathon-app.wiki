## SETUP ##

### 1) FORK THE REPO ###

### 2) ADD remotes to pull from and push to attribesolution's repo: ###

<pre>
git remote add upstream git@github.com:attribesolution/ng-conf-2016-hackathon-app.git
</pre>

**YOUR REMOTES SHOULD LOOK LIKE THIS**
<pre>
system[master]/# git remote -v
origin  git@github.com:YOURNAME/ng-conf-2016-hackathon-app.git (fetch)
origin  git@github.com:YOURNAME/ng-conf-2016-hackathon-app.git(push)
upstream        git@github.com:attribesolution/ng-conf-2016-hackathon-app.git(fetch)
upstream        git@github.com:attribesolution/ng-conf-2016-hackathon-app.git(push)
</pre>
***

### Ensure your _master_ is  up to date : ###

1. `git checkout master`
2. `git pull upstream master`
3. `git push origin master # push changes attribe changes to your fork`


===Hack hack hack ... 
We'll let you when and how to merge with upstream. 

### How to publish your work 
 1. git add -A
 2. git commit -m "landing page commit" 
 3. git push origin master 
 4. goto git hub and generate pull request. 
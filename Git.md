Google: "git merge or cherry pick"

* merging vs cherry picking on git flow

* http://stackoverflow.com/questions/1241720/git-cherry-pick-vs-merge-workflow
* http://www.draconianoverlord.com/2013/09/07/no-cherry-picking.html
* https://dan.bravender.net/2011/10/20/Why_cherry-picking_should_not_be_part_of_a_normal_git_workflow.html

***
### (2017) Git Reflog 
* Git reflog if Detached Head Commits Were Lost; 
* Take A Commit Id; 
* Create A Branch For that commit;


### Git Rebase (Commit Swap)
http://gitready.com/advanced/2009/03/20/reorder-commits-with-rebase.html

## Cherry pick (several)

git rebase --onto [destination] [source-start]
[auto-commits then]

https://www.devroom.io/2010/06/10/cherry-picking-specific-commits-from-another-branch/

* Cherry-pick range:
https://www.tollmanz.com/git-cherry-pick-range/

## Git Commands
### How do I push amended commit to the remote git repo?
git push -f origin master

http://stackoverflow.com/questions/253055/how-do-i-push-amended-commit-to-the-remote-git-repo

### Move last commit to another branch

* git reset --soft head~1
* [stash]
* [switch to the right branch]

### Changing git commit message after push
local: git commit --amend -m "New commit message"

remote: git push --force origin <BRANCH-NAME>

### Rebase key combination to submit

> Use :x or :wq

### First commit modification

> git rebase -i --root

### Should I add the Visual Studio 2015 .vs folder to source control?
No: http://stackoverflow.com/questions/31878901/should-i-add-the-visual-studio-2015-vs-folder-to-source-control

### Log 3 latest commits

> git log -3

### Rebase 3 latest commits

> git rebase -i head~3

### Remove Remote Commit (Be Careful!):
* Switch to the [specific_local_branch];
* git reset HEAD^ --hard
* git push --force

### Remove Remote Branch:
* git push origin --delete [specific_local_branch]
* Switch to another branch;
* Delete [specific_local_branch] local branch;

### Cherry Pick
git cherry-pick ebe6942..905e279 - The confusion with this form of the cherry pick merge is that the first hash listed in the range is not included in the commit. But it is convenient when merge commit should be skipped (to not search the first commit after merge, which is complicated to do manually)

git cherry-pick ebe6942^..905e279 - This syntax will include the first commit object. 

### Archive Single Commit
git archive -o archive_name.zip HEAD $(git diff --name-only HEAD^)

***

## Git Flow
 
 * A successful Git branching model

http://nvie.com/posts/a-successful-git-branching-model/

<img src="http://nvie.com/img/git-model@2x.png" width="400" />

Detailed Git Reference: https://git-scm.com/book/en/v2
<img src="https://git-scm.com/images/progit2.png" width="100" />

### Find branch by prt of the name

git branch --all | grep <some part>

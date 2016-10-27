# Move last commit to another branch

git reset --soft head~1
[stash][switch to the right branch]

# Changing git commit message after push
local: git commit --amend -m "New commit message"

remote: git push --force origin <BRANCH-NAME>
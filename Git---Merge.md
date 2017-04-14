### All Tools Comparison:
https://www.slant.co/topics/685/~best-merge-applications-for-git
https://www.slant.co/versus/4399/4402/~kdiff3_vs_winmerge

### K3diff
* Issue: sometimes does not see that a set of lines were added and compared the result line by line (in that case it is simpler to compare files in total commander diff tool - any other approach except total commander?);

> This cons is described here: https://www.slant.co/topics/685/viewpoints/5/~best-merge-applications-for-git~kdiff3
>
> CON Problems when files have different number of line
> For example, if you add 3 lines: A, B and C locally but on the other change there are only A and C, Kdiff3 will work out that A was added, then it says that B conflicts with C but adds C again anyway.

**Merge Flow**
* Merge projects that do not have dependencies first (?);
* Find the most recent common ancestor: `git merge-base <branch1> <branch2>`
* Find branches the commit is on: `git branch --contains <commit>`

**Merge Flow For WinForms Application**
* Trivial merge: no conflicts;
* Normal (exclude: proj, resx and designer files) file conflicts;
* The rest (sometimes is simpler to copy or recreate).

### Merge Flow Vs. Cherry Pick Flow
A table should of pros and cons be here.
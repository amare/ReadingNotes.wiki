# Quick Navigation
* [Git Commands](#Git Commands)
* [Examples](#Examples)

## Git Commands
### git add
### git commit
### git push
### git diff
### git remote
### git stash
保存当前的工作进度，回溯到上一个提交点，获得一个干净的工作区。  
[git-stash用法小结](https://www.cnblogs.com/tocy/p/git-stash-reference.html)
### git checkout
```bash
git checkout origin/remoteName -b localName   #拉取远程分支到本地，并切换到该分支
```

## Examples
### 撤销已经push到远端的提交
```bash
git log --oneline --decorate --graph         #查看提交日志
git reset --hard <版本号>                    #抛弃当前工作区修改，回退到指定版本
git push origin <分支名> --force             #使远端仓库回退到相应版本
```
### 撤销git reset --hard
```
git reflog                                   #查看所有HEAD的历史
git reset --hard commit_name                 #回退到指定commit_name
```
[如何在 Git 里撤销(几乎)任何操作](http://blog.jobbole.com/87700/)

# Quick Navigation
* [Git Commands](#Git-Commands)
* [Examples](#Examples)

## Git Commands
### git clone
```
            branch   submodules   The number of submodules fetched at the same time
              |          |               | 
git clone -b dev --recurse-submodules -j 3 git@git.jd.com:bag/mlp.jd.com.git
```
### git add
### git commit
```
撤销 git commit
git log --oneline                      # 查看commit历史
git reset commit_id                    # 抛弃之前的commit
```
### git push
```
git push origin <分支名> --force        # 删除当前提交的若干文件后，使用--amend追加信息后push会被拒绝，可以强制提交


撤销push
git log                                # 查看commit历史
git reset --hard commit_id             # 抛弃当前工作区的修改
git push origin <分支名> --force        # 覆盖掉远端的版本信息，使远端的仓库也回退到相应的版本
```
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

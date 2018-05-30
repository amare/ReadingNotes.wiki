# Quick Navigation
* [Git Commands](#Git Commands)
* [TroubleShooting](#TroubleShooting)

## Git Commands
### git add
### git commit
### git push
### git diff
### git remote

===========================

## TroubleShooting
### 撤销已经push到远端的提交
```bash
git log --oneline --decorate --graph         #查看提交日志
git reset --hard <版本号>                    #抛弃当前工作区修改，回退到指定版本
git push origin <分支名> --force             #使远端仓库回退到相应版本
```

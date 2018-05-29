# Quick Navigation

## 流程控制
### if
#### if语法格式
```bash
if condition
then
   command1
   command2
   ...
   commandN
else
   command
fi
```
写成一行
```bash
   if [ $(ps -ef | grep -c "ssh") -gt 1 ]; then echo "true"; fi    #[ condition ]方括号内的两个空格是必须的
   if test $(ps -ef | grep -c "ssh") -gt 1; then echo "true"; fi   #test等价于[]，经常与if语句搭配使用

```
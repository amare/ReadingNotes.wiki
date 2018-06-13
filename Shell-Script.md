# Quick Navigation
 * [特殊符号](#特殊符号)
 * [常用命令](#常用命令)
 * [流程控制](#流程控制)
   * [if](#if)
 * [Shell字符串](#Shell字符串)
   * [双引号](#双引号)
   * [单引号](#单引号)
   * [字符串拼接](#字符串拼接)
## 特殊符号
```bash
&> file        #将标准输出和错误输出到同一文件中
$@             #所有参数的列表
$*             #以单字符串的形式传递给脚本的参数
$0             #脚本本身的名字
$1             #传递给脚本的第一个参数
$n             #传递给脚本的第n个参数
$#             #传递给脚本的参数个数
$?             #显示最后一条命令的退出状态，0表示成功执行，其它表示出现错误
$$             #脚本运行的进程号
```
## 常用命令
### source
读取并执行给定文件内的命令并返回。用哪个shell执行？当前shell，而非给定文件内的#！shell？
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
```
[test](https://github.com/amare/ReadingNotes/wiki/Shell-Command#test)等价于方括号[]，经常与if语句搭配使用
```bash
   if test $(ps -ef | grep -c "ssh") -gt 1; then echo "true"; fi
```

## Shell字符串
### 双引号
双引号里可以出现变量和转义字符
```bash
   your_name='Alex'
   printf "Hello, I know you are \"$your_name\"! \n"    #Hello, I know you are "Alex"!
   echo "Hello, I know you are \"$your_name\"! \n"      #Hello, I know you are "Alex"! \n

```
### 单引号
单引号里的任何字符都会原样输出，变量和转义无效
```bash
   your_name='Alex'
   printf 'Hello, I know you are \"$your_name\"! \n'    #Hello, I know you are "$your_name"!
   echo 'Hello, I know you are \"$your_name\"! \n'      #Hello, I know you are \"$your_name\"! \n
```
### 字符串拼接
```bash
   your_name='Alex'
   echo "Hello, ${your_name}! "                         #Hello, Alex!
   echo "Hello, "$your_name"! "                         #Hello, Alex!
```
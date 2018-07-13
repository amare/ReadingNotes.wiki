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
# redirect
0        #标准输入stdin
<        #输入重定向
>        #重定向输出
1        #标准输出stdout，系统默认重定向为标准输出，即 > 等同于 1>
2        #标准错误stderr
command > /dev/null 2>&1        #将标准输出和错误输出全部输出到空设备中，即舍弃所有信息
command &> log                  #将标准输出和错误输出到日志
[reference](https://blog.csdn.net/ithomer/article/details/9288353)

tee 从标准输入中读取并同时写入到标准输出和指定的文件上

# script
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
### set -e
- 当命令执行的返回值为非零状态时，立刻退出脚本的执行
- 仅限于当前脚本，不作用与其创建的子进程
- 根据命令执行的返回值来输出对应的log时，不要采用set -e，可以通过配合exit命令来达到输出log并退出执行的目的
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
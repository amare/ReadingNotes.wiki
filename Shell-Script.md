# Quick Navigation
 * [特殊符号](#特殊符号)
 * [常用命令](#常用命令)
 * [流程控制](#流程控制)
   * [if](#if)
 * [Shell字符串](#Shell字符串)
   * [双引号](#双引号)
   * [单引号](#单引号)
   * [字符串拼接](#字符串拼接)
 * [echo](#echo)
 * [Variable](#Variable)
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
## echo 
### echo显示带颜色
格式如下: `echo -e "\033[字背景颜色;文字颜色m字符串\033[0m"`  
echo -e "\033[43;37m Tony \033[0m" 其中43的位置代表底色为黄色, 37的位置是代表字色为白色

控制选项说明 ：
```
\33[0m 关闭所有属性 
\33[1m 设置高亮度 
\33[4m 下划线 
\33[5m 闪烁 
\33[7m 反显 
\33[8m 消隐 
\33[30m -- \33[37m 设置前景色 
\33[40m -- \33[47m 设置背景色 
\33[nA 光标上移n行 
\33[nB 光标下移n行 
\33[nC 光标右移n行 
\33[nD 光标左移n行 
\33[y;xH设置光标位置 
\33[2J 清屏 
\33[K 清除从光标到行尾的内容 
\33[s 保存光标位置 
\33[u 恢复光标位置 
\33[?25l 隐藏光标 
\33[?25h 显示光标 
```
[echo命令显示带颜色的字](http://blog.51cto.com/onlyzq/546459)
### 不换行
```bash
echo -e "haha\c" >> haha
cat haha
# haha[guopeisong@A02-R12-I160-19 
```
## Variable
### [Capturing multiple line output into a Bash variable](https://stackoverflow.com/questions/613572/capturing-multiple-line-output-into-a-bash-variable)
1. echo "$RESULT"
2. echo $RESULT   

(1) the double-quoted version of the variable (echo "$RESULT") preserves internal spacing of the value exactly as it is represented in the variable — newlines, tabs, multiple blanks and all — whereas (2) the unquoted version (echo $RESULT) replaces each sequence of one or more blanks, tabs and newlines with a single space. Thus (1) preserves the shape of the input variable, whereas (2) creates a potentially very long single line of output with 'words' separated by single spaces (where a 'word' is a sequence of non-whitespace characters; there needn't be any alphanumerics in any of the words).
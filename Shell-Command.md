# Quick Navigation
* [Short Key](#terminal)
* [find](#find)
* [awk](#awk)
* [test](#test)
* [less](#less)
* [grep](#grep)
* [sed](#sed)
* [md5sum](#md5sum)
* [sha1sum](#sha1sum)
* [top](#top)
* [cp](#cp)
* [netstat](#netstat)
* [lsof](#lsof)
* [sudo](#sudo)
* [crontab](#crontab)
## Terminal
```bash
# ^ is equal to Ctrl
# A is equal to Alt

^s            #锁定当前屏幕
^q            #解锁当前屏幕

# --- command history ---
^r            #逆向搜索历史
^o            #执行搜索的当前命令
^g            #退出历史搜索模式，不执行任何命令

1. input      #输入搜索词后通过连续^r来找到想要的历史命令
2. Enter      #执行该条命令
3. Shift+A    #确定此条命令并定位到行首
4. Shift+E    #确定此条命令并定位到行末

^p            #上一条命令
^n            #下一条命令
Ar            #撤销你对当前历史命令的所有更改

# --- Move ---
^a               #光标移至行首
^e               #光标移至行末
^b               #光标左移一个字符
^f               #光标右移一个字符
A+b              #光标右移一个单词
A+f              #光标右移一个单词
^XX              #行首与当前位置来回切换
# --- Delete ---
^d               #删除光标所在的字符
^h               #删除光标前一个字符
^w               #删除光标前的一个单词
A+d              #删除光标后的一个单词
^u               #删除光标前至行首的所有内容
^k               #删除光标至行末的所有内容

^y               #粘贴或恢复上次的删除
^_               #撤销上一次的按键，可连续撤销
# --- Change ---
^t               #交换光标前的两个字符
A+t              #交换光标前的两个单词
A+u              #光标当前至词末大写
A+l              #光标当前至词末小写
A+c              #光标当前所在字母大写
```
## find
## awk
### [分隔符](http://www.zsythink.net/archives/1357)
输入分隔符 **F**ield **S**eparator
```bash
$ cat test
abc#123#def
$ awk -v FS='#' '{print $1,$2}' test
abc 123 def
# 其中-v选项用于指定变量
```
输出分隔符 **O**utpu **F**ield **S**eparator
```bash
$ cat test
abc#123#def
$ awk -v FS='#' -v OFS=':' '{print $1,$2}' test
abc:123:def
# 其中-v选项用于指定变量
```
## test
## less
### 导航
> m a    ->    使用字符a标记当前位置  
> ' a    ->    导航至字符a标记的位置
## grep
### 参数
```
> -i       ->    忽略字符大小写  
> -l       ->    输出匹配行所在的文件名称  
> -n       ->    显示匹配行的行号  
> -v       ->    输出不匹配的行  
> -o       ->    只输出匹配到的单词  
> -r       ->    递归地查找给定目录下的所有文件，相当于-d recurse  
> -f       ->    根据文件进行查找，文件内容为各种匹配模式  
> -c       ->    输出匹配行的数量，而非匹配单词的数量  
> -A[n]    ->    同时匹配行的后n行  
> -B[n]    ->    同时匹配行的前n行  
> -C[n]    ->    同时匹配行的前后各n行  
```

### Wildcards
#### Globbing Pattern(Standard Wildcards)
```
> ?        ->    匹配单个字符，a-z,0-9  
> \*       ->    匹配0个或多个字符  
> []       ->    匹配方括号内的任一字符  
> {}       ->    匹配曲括号内的任一单词或wildcard，是[]的扩展  
> [!]      ->    匹配方括号以外的其它字符  
> \        ->    避免特殊字符转义  
```
see more using `man 7 glob`

#### Regular Expressions
```
> .        ->    匹配单个字符  
> \        ->    避免特殊字符转义  
> .*       ->    匹配任意字符串，包括空串  
> item*    ->    前面的item匹配0次或多次  
> ^item    ->    以item开始的  
> item$    ->    以item结束的  
> []       ->    匹配方括号内任一字符  
> |        ->    匹配任一wildcard
> [^]      ->    匹配方括号以外的其它字符
```
see more using `man 7 regex`

### match pattern
```bash
grep ^start filename        #查找以start开始的行
grep end$ filename          #查找以end结束的行
grep ^$ filename            #查找空行
##############################################

```

## sed
### 替换
```bash
sed 's/old/new/g' 
sed 's/old//g'
```

## md5sum
## sha1sum
## top
实时显示进程动态
## cp
```bash
cp -a /source_directory/. dest_directory        # 拷贝原文件夹下的所有文件到目标文件夹，保留文件所有属性（比如软链，时间戳）
```
## netstat
显示当前网络状态
## lsof
查看当前打开的文件,在linux中所有事物都是以文件形式存在,包括网络连接及硬件设备.

## 磁盘空间
```bash
du -sh directory       #查看目录的磁盘使用空间
df -lh                 #查看磁盘的信息
tree directory         #查看目录的树形结构
```

## sudo
给某个用户的某条命令添加权限
```zsh
sudo visudo
john ALL = NOPASSWD: /sbin/poweroff, /sbin/start, /sbin/stop
```

## [crontab](https://linuxtools-rst.readthedocs.io/zh_CN/latest/tool/crontab.html)
添加定时任务
```console
crontab -l        # 列出当前定时任务
crontab -e        # 编辑定时任务
```
注：MacOS `/var/mail/guopeisong`会收集错误信息
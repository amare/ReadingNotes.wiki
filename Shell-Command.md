# Quick Navigation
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
* [lsof][#lsof]

## find
## awk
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
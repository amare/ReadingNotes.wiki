# Quick Navigation
* [find](#find)
* [awk](#awk)
* [test](#test)
* [grep](#grep)
* [less](#less)

## find
## awk
## test
## less
### 导航
> m a    ->    使用字符a标记当前位置
> ' a    ->    导航至字符a标记的位置
## grep
### 参数
> -i    ->    忽略字符大小写  
> -l    ->    输出匹配行所在的文件名称  
> -n    ->    显示匹配行的行号
> -v    ->    输出不匹配的行
> -r    ->    递归地查找给定目录下的所有文件，相当于-d recurse
> -f    ->    根据文件进行查找，文件内容为各种匹配模式
> -c    ->    输出匹配行的数量，而非匹配单词的数量
> -A[n] ->    同时匹配行的后n行
> -B[n] ->    同时匹配行的前n行
> -C[n] ->    同时匹配行的前后各n行

### match pattern
```bash
grep ^start filename        #查找以start开始的行
grep end$ filename          #查找以end结束的行
grep ^$ filename            #查找空行
##############################################

```
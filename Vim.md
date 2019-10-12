# Quick Navigation
 * [Tutorial](#Tutorial)
   * [分屏功能](#分屏功能)
     * [开启分屏](#开启分屏)
     * [移动光标至不同分屏](#移动光标至不同分屏)
     * [移动分屏](#移动分屏)
     * [更改分屏尺寸](#更改分屏尺寸)
   * [普通编辑](#普通编辑)
   * [Search](#Search)
   * [Substitute](#Substitute)
   * [块编辑](#块编辑)
   * [缓冲区](#缓冲区)
   * [寄存器](#寄存器)
   * [其它](#其它)
   * [文件](#文件)
   * [标记](#标记)
   * [全局命令](#全局命令)

## Configure

## Tutorial

### 分屏功能
#### 开启分屏
    vim -O[n] file1 file2     #垂直分成n个屏
    vim -o[n] file1 file2     #水平分成n个屏
    :vsp filename             #在当前界面左右分割，并打开一个新的文件
    :sp filename              #在当前界面上下分割，并打开一个新的文件

#### 移动光标至不同分屏
    ^w + w                    #移动光标至当前分屏的下一分屏
    ^w + [n]l                 #移动光标至当前分屏的右侧第n个分屏
    ^w + [n]h                 #移动光标至当前分屏的左侧第n个分屏
    ^w + [n]k                 #移动光标至当前分屏的上侧第n个分屏
    ^w + [n]j                 #移动光标至当前分屏的下侧第n个分屏

#### 移动分屏
    ^w + H                    #移动当前分屏至最右侧分屏
    ^w + L                    #移动当前分屏至最左侧分屏
    ^w + K                    #移动当前分屏至最上侧分屏
    ^w + J                    #移动当前分屏至最下侧分屏
    
#### 更改分屏尺寸
##### 纵向调整：
    :res(ize) num                  #指定当前窗口为num行
    :res(ize) +num                 #指定当前窗口高度增减num行
    :res(ize) -num                 #指定当前窗口为减少num行
##### 横向调整：
    :vertical res(ize) num         #指定当前窗口为num列
    :vertical res(ize) +num        #指定当前窗口高度增减num列
    :vertical res(ize) -num        #指定当前窗口为减少num列

[VIM的分屏功能](https://coolshell.cn/articles/1679.html)

### 滚动屏幕
```bash
^F         # 屏幕向下滚动一屏
^B         # 屏幕向上滚动一屏
^E         # 屏幕向下滚动一行
^Y         # 屏幕向上滚动一行
^D         # 屏幕向下滚动半屏
^U         # 屏幕向上滚动半屏
zz         # 当前光标位置滚动至屏幕中央
```

### 普通编辑
```bash
# ---- 光标移动 ---
```bash
fx            #在当前行移动光标至其右侧第一个字符x
3Fx           #在当前行移动光标至其左侧第三个字符x
tx            #在当前行移动光标至其右侧第一个字符x的前面
Tx            #在当前行移动光标至其左侧第一个字符x的后面
;             #重复之前的f,F,t,T命令
,             #反方向重复之前的f,F,t,T命令(实测反应很慢,没有实用价值)

^f            #向下翻页
^b            #向上翻页
^e            #逐行下滚
^y            #逐行上滚

30|           #移动到当前行的第30列

# --- 替换 --- 
r            #以单个字符替换当前字符
R            #从当前字符开始，连续替换此后的多个字符
s            #以多个字符替换当前字符
S            #替换当前行
~            #选中区域内的字母大小写互换

# --- 插入 ---
I                  #在行首插入文本
A                  #在行末插入文本
20i-Esc            #插入20次文本

# --- 删除 ---
dw            #删除下一个单词
db            #删除上一个单词
de            #删除光标所在位置直到当前单词结尾
dd            #删除当前行
d/unicorn     #按下Enter后，删除当前字符与单词unicorn之间的所有字符

# --- 大小写转换 ---
~                  #将光标下的字母改变大小写
3~                 #将光标位置开始的3个字母改变其大小写
g~~                #改变当前行字母的大小写
u                  #将可视模式下选择的字母全改成小写
U                  #将可视模式下选择的字母全改成大写字母
guu                #将当前行的字母全改成小写
gUU                #将当前行的字母改成大写
3gUU               #将从光标开始到下面3行字母改成大写
guw                #将光标下的单词改成小写
gUw                #将光标下的单词改成大写

# --- 行的合并 ---
3J                 #将光标所在行及以下两行共三行合并成一行
:10,15j            #第10行到第15行join
```


### Search
```bash
/search_word\c                #忽略大小写
?search_word                  #反向查找
q/,q?                         #列出查找历史
/\<search_word\>              #全字匹配
```

### Substitute
```bash
:m,ns/old/new                                   #替换第m行到第n行中每一行的第一个字符串old为new
:m,ns/old/new/g                                 #替换第m行到第n行中每一行所有字符串old为new
#--------------
:%s/old/new/g(equal to :g/old/s//new/g)         #替换全部行中所有字符串old为new
:%s+/parent/old/+/parent2/new/+g                #替换全部行中所有字符串/parent/old/为/parent2/new/,其中使用了+作为新的分隔符
:%s/\<old\>/new/g                               #替换全部行中的old单词为new单词
:s/[a-z]\([0-9]\)/\1/g                          #在替换时保留搜索到的指定组号的匹配内容
```
[Search_and_replace](http://vim.wikia.com/wiki/Search_and_replace#Details)

### 匹配符号内容的操作
```bash
yi' yi" yi< yi( yi[ yi{            #复制配对符号内的内容
ya' ya" ya< ya( ya[ ya{            #复制配对符号内的内容以及配对符号
#----------------------
ci' ci" ci< ci( ci[ ci{            #替换配对符号内的内容
ca' ca" ca< ca( ca[ ca{            #替换配对符号内的内容以及配对符号
di' di" di< di( di[ di{            #删除配对符号内的内容
da' da" da< da( da[ da{            #删除配对符号内的内容以及配对符号
vi' vi" vi< vi( vi[ vi{            #选中配对符号内的内容
va' va" va< va( va[ va{            #选中配对符号内的内容以及配对符号
```

### 块编辑
```bash
^v                     #进入块编辑模式v-block

j|k|h|l|w|b            #移动选择所有行的同列

I                      #在当前光标位置插入
A                      #在光标后面插入
c                      #替换选中块
r                      #替换选中字符
d                      #删除选中块

ESC                    #将更改应用于所有行


在多行末尾追加内容的操作步骤：
1. $定位到第一行的行末(关键步骤)
2. ^v进入块编辑模式
3. 移动光标添加要追加的行
4. A开始追加内容
5. Esc应用追加到所有行
```
```
shitf+v                #进入行级别的块编辑v-line
>                      #向右缩进一次
<                      #向左缩进一次

不进入v-line,
>>                     #向右缩进一次
<<                     #向左缩进一次
```

### 缓冲区
```bash
"ayy                   #把当前行复制到缓冲区a中
"bdw                   #把当前单词剪切到缓冲区b中
"ap                    #把缓冲区a中的内容粘贴到当前光标的右侧或下侧
"bP                    #把缓冲区b中的内容粘贴到当前光标的左侧或上侧
```
### 寄存器
```bash
<ctrl+r>"              #把默认寄存器中的内容粘贴到搜索/或者命令行:
<ctrl+r>a              #把寄存器a中的内容粘贴到搜索/或者命令行:
```

### 其它
```bash
q:            #显示历史命令
q/            #显示历史搜索
.             #重复执行上一条命令

:retab        #转换tab为space
```

### 文件
```bash
:b num                 #切换到编号为num的文件
:bn                    #在当前窗口切换到下一个文件
:bp                    #在当前窗口切换到上一个文件
:ls                    #查看当前打开的buffer(文件)
:f                     #显示正在编辑的文件信息
:f new_name            #更改当前编辑文档名称为new_name

```

### [标记](https://www.cnblogs.com/jianyungsun/archive/2011/02/14/1954057.html)
```bash
:marks                     # 列出所有的标记
:delmarks mark_name        # 删除指定的mark_name标记

m[a-z]                     # 标记当前光标位置(可选26个英文字母)
`a                         # 光标移动到a标记所在行的行首
'a                         # 光标移动到a标记所在行的列
''                         # 光标跳转回上一次所在位置
```

### [全局命令](http://einverne.github.io/post/2017/10/vim-global.html)
```
:[range]global[!]/{pattern}/{command}

# [range] 指定文本范围,默认为整个文档
# pattern 在范围 range 内的行如果匹配 pattern，则执行 command
# ! 表示取反，也就是不匹配的行，也可以使用 vglobal
# command 默认是打印文本

:1,$g/^/pu _        # will paste the blackhole register, which is empty so we get a blank line
:g/^<none>$/.-1,.d  # 删除匹配<none>行与上一行，.表示当前行
:g/^<none>$/.,.+2d  # 删除匹配<none>行与后两行
```
整个命令可以理解成，在 range 范围内匹配 patter 的行执行 Ex command。所有的 Ex command 可以使用 :help ex-cmd 来查看。  
常用的 Ex command 可以参考如下例子：  
* d 删除
* m 移动
* t 拷贝
* s 替换




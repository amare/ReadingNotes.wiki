# Quick Navigation
 * [Tutorial](#Tutorial)
   * [分屏功能](#分屏功能)
     * [开启分屏](#开启分屏)
     * [移动光标至不同分屏](#移动光标至不同分屏)
     * [移动分屏](#移动分屏)
     * [更改分屏尺寸](#更改分屏尺寸)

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
    ^w + =                    #重置分屏同样至同样高度
    ^w + -                    #减小当前分屏尺寸
    ^w + +                    #扩大当前分屏尺寸
[VIM的分屏功能](https://coolshell.cn/articles/1679.html)


### Search
```bash
:search_word\c                #忽略大小写
```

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

### 替换字符串
```bash
:m,ns/old/new                                   #替换第m行到第n行中每一行的第一个字符串old为new
:m,ns/old/new/g                                 #替换第m行到第n行中每一行所有字符串old为new
#--------------
:%s/old/new/g(equal to :g/old/s//new/g)         #替换全部行中所有字符串old为new
:%s+/parent/old/+/parent2/new/+g                #替换全部行中所有字符串/parent/old/为/parent2/new/,其中使用了+作为新的分隔符
```
## 块编辑
```bash
^v                     #进入块编辑模式

j|k|h|l|w|b            #移动选择所有行的同列

I                      #在当前光标位置插入
A                      #在光标后面插入
c                      #替换选中块
r                      #替换选中字符
d                      #删除选中块

ESC                    #将更改应用于所有行
```

### 缓冲区
```bash
"ayy                   #把当前行复制到缓冲区a中
"bdw                   #把当前单词剪切到缓冲区b中
"ap                    #把缓冲区a中的内容粘贴到当前光标的右侧或下侧
"bP                    #把缓冲区b中的内容粘贴到当前光标的左侧或上侧
```
### 其它
```bash
q:            #显示历史命令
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
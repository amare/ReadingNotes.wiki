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
ci' yi" yi< yi( yi[ yi{            #替换配对符号内的内容
ca' ya" ya< ya( ya[ ya{            #替换配对符号内的内容以及配对符号
di' yi" yi< yi( yi[ yi{            #删除配对符号内的内容
da' ya" ya< ya( ya[ ya{            #删除配对符号内的内容以及配对符号
vi' yi" yi< yi( yi[ yi{            #选中配对符号内的内容
va' ya" ya< ya( ya[ ya{            #选中配对符号内的内容以及配对符号

```
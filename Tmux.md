
## 前期准备
1. **交换按键ctrl和caps**
```bash
vim ~/.bashrc
setxkbmap -option crtl:swapcaps
```
windows交换按键：
```
(1)注册表 HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Keyboard Layout  
(2)添加 二进制数值 Scancode Map:00 00 00 00 00 00 00 00 03 00 00 00 1D 00 3A 00 3A 00 1D 00 00 00 00 00  
```

2. **创建tmux配置文件**
```bash
touch ~/.tmux.conf
```
3. **自定义按键**  
包括重置快捷键前缀Prefix以及其它功能快捷键，参考：[Tmux 配置](https://github.com/amare/ReadingNotes/blob/master/linux/.tmux.conf)
4. **快速应用配置**  
```bash
vim ~/.tmux.conf
bind r source-file ~/.tmux.conf \; display "Reloaded!" 
```

## 窗口操作
```bash
Prefix+c              #创建新的窗口
exit,C+d              #退出当前窗口
Prefix+n              #切换到下一个窗口(next)
Prefix+p              #切换到上一个窗口(previous)
Prefix+num            #跳转到编号为num的窗口

Prefix+w              #列出所有窗口,便于快速切换
Prefix+^l             #跳转到上一个工作窗口
Prefix+,              #重命名当前工作窗口

# 窗口重新排序
Prefix+:                       #进入tmux的命令行模式
swap-window -s 4 -t 1          #交换编号分别为1和4的窗口
move-window -t 0               #当编号为0没有被占用时移动到该位置

kill-window -t 4               #终止无响应的窗口

# 进入copy模式,浏览屏幕历史
Prefix+[                       #进入copy模式
q                              #退出copy模式
set-window-option -g mode-keys vi    #以vi模式操控tmux屏幕
```

## 面板操作
```bash
Prefix+-            #在下侧创建一个新的面板
Prefix+\            #在右侧创建一个新的面板
Prefix+x            #关闭当前面板

Prefix+h            #切换到左侧面板
Prefix+l            #切换到右侧面板
Prefix+k            #切换到上侧面板
Prefix+j            #切换到下侧面板

Prefix+q            #显示当前窗口所有面板编号,输入编号跳转到相应面板
Prefix+;            #跳转到上一个工作面板

Prefix+space        # 尝试下一个面板布局
Prefix+             # Arrange panes in one of the five preset layouts, M is Esc or Option:
  M-1    even-horizontal
  M-2    even-vertical
  M-3    main-horizontal
  M-4    main-vertical
  M-5    tiled
  
```
## 会话操作
```bash
Prefix+d            #后台运行会话，退出tmux
Prefix+s            #列出所有会话,方便快速选择

tmux ls                                #在终端列出所有会话
tmux new -s session_name               #在终端创建名为session_name的会话
tmux attach -t num                     #在终端进入编号为num的会话
tmux a                                 #在终端进入上一次开启后台运行的会话
tmux kill-session -t num               #在终端删除编号为num的会话
```
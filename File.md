# Index
* [Permission](#Permission)

## Permission
### suid、sgid 和 sticky bit
 * suid(set user id) - 设置文件所有者权限的可执行位，其它用户则能够以文件所有者的身份执行该文件。
 * sgid(set group id) - 设置同组用户权限的可执行位，其它用户则能够以文件所在组成员的身份执行该文件。
 * stick bit - 当目录的stick bit被设置时，尽管某用户可能对该目录下不属于自己的文件或目录具备写权限，此时却不能对这些文件或目录进行删除、重命名以及移动操作

#### 理解suid
**如何让每个用户更改自己的密码？**
```bash
ls -l /etc/passwd
-rw-r--r-- 1 root root 1659 May 28 17:56 /etc/passwd
```
从上面指令可以看到，`/etc/passwd`文件只有对root用户是可写的，那么普通用户如何通过运行`passwd`命令来修改这个`/etc/passwd`文件，以达到更改自己密码的目的呢？
首先，我们明确，进程在执行时，包括实际用户ID(uid)、实际组ID(gid)、有效用户ID(euid)和有效组ID(egid)。其中，实际用户ID和实际组ID，标识谁在运行这个程序；而有效用户ID和有效组ID，决定了进程在运行时对资源的访问权限。
```bash
ls -l /bin/passwd
-rwsr-xr-x. 1 root root 27832 Jun 10  2014 /bin/passwd
```
从上面指令可以看到，`passwd`命令文件的所有者为root，其可执行位被设置为s。故当普通用户通过`passwd`命令来更改密码时，进程的euid被设置为root的uid，而root用户具备`/etc/passwd`文件的写权限，进而普通用户可以实现对`/etc/passwd`文件进行修改。
#### suid、guid和stick bit的设置
```bash
# 设置suid
chmod u+s filename
# 取消suid设置
chmod u-s filename
# 设置guid
chmod g+s filename
# 取消guid设置
chmod g-s filename
# 设置stick bit
chmod o+t filename
# 取消stick bit
chmod o-t filename
```

|[What is SUID, SGID and Sticky bit ?](https://www.thegeekdiary.com/what-is-suid-sgid-and-sticky-bit/)|[How to Set and View StickyBit, SUID & SGID in Linux with Examples](https://linoxide.com/how-tos/stickbit-suid-guid/)|
|---|---|
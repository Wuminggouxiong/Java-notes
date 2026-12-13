# Linux安装

安装有两种方式，一是在裸机上安装（格式化本机的windows操作系统），二是在虚拟机上安装。推荐用第二种方式。

先安装虚拟机，然后通过虚拟机模拟出linux操作系统。使用vmware虚拟机。

**什么是虚拟机：**一个软件，作用是在一个操作系统中模拟出另一种操作系统，需要对应的镜像文件

**下载安装vmware：**

https://www.vmware.com/cn.html

**下载安装centos7：**

https://developer.aliyun.com/mirror/

Linux的磁盘分区：（20G）

/boot 引导区：Linux需要用到的引导程序和文件都在这个分区 1G

swap  分区：交换区，如果Linux内存不够，swap会临时充当内存 2G

/  根分区：17G

# Linux基本常识

## Linux网络连接的三种方式

桥接、网络地址转换、仅主机

桥接模式：在虚拟机里面的网络地址必须**和外部的网络地址保持在同一网段**，这样Linux操作系统才可以和外部的机器进行通信，但若用户数量太多容易造成ip冲突。统一网段，ipv4网络协议网址是4个数字用点分割，前三位一样在同一网段，最后一位区间是1~255，其中某些数字是预留的无法使用

NAT模式（网络地址转换）：在NAT模式下，虚拟机里面的网络可以不再和主机里面的网络保持在同一网段。但主机里面会存在虚拟网卡。这个虚拟网卡的ip地址必须和linux里面的ip地址在同一网段。这样linux就可以通过虚拟网卡和主机之间进行通信，同时linux也可以和外部网络进行通信。解决了ip冲突的问题

仅主机模式：Linux系统地址必须和主机的ip地址保持一致。本地ip地址变化需要改变主机的IP地址

## 虚拟机的克隆

如果已经安装了一台linux系统，还想要更多的，就没必要重新安装了。只需要在原来的基础上克隆一个就可以了。

克隆的时候先关闭linux操作系统

方式1：直接拷贝一份安装好的虚拟机文件，在已经安装的linux操作系统所在目录上直接复制粘贴即可

方式2：关闭虚拟机后，找到要克隆的虚拟机 右键-管理-克隆-创建链接克隆（克隆指向该虚拟机的引用，占用空间小）/完整克隆（复制粘贴）-设置虚拟机名称

## 虚拟机快照

使用linux操作系统时，回到原来的正常运行的状态某个状态（可能存在误操作上造成的系统异常）。vmware提供了这样的功能，叫快照管理。

直接右键虚拟机snapshot即可

## 虚拟机迁移和删除

迁移：剪切再粘贴

删除：关闭虚拟机-右键-移除，或右键-在磁盘中删除

## vmware中的vmtools工具

在windows和linux中设置一个共享目录。在windows设置一个common目录。

首先弹出桌面上的光驱

。。。

# Linux目录结构

树型目录，根目录`/`延伸出其它目录。在Linux里面一切事物都可以用文件描述

```tex
/
├── bin -> usr/bin          (用户命令，已链接到 /usr/bin)
├── boot                    (引导加载程序文件，内核、initrd)
├── dev                     (设备文件)
├── etc                     (系统配置文件)
├── home                    (普通用户的家目录)
│   └── username            (示例用户目录)
├── lib -> usr/lib          (共享库，已链接到 /usr/lib)
├── media                   (可移动介质挂载点，如 CD/DVD)
├── mnt                     (临时挂载文件系统)
├── opt                     (可选应用软件包)
├── proc                    (进程信息虚拟文件系统)
├── root                    (root 用户的家目录)
├── run                     (运行时变量数据，自上次启动以来)
├── sbin -> usr/sbin        (系统管理命令，已链接到 /usr/sbin)
├── srv                     (服务数据)
├── sys                     (系统设备与内核信息虚拟文件系统)
├── tmp                     (临时文件，重启常清空)
├── usr                     (用户系统资源，只读)
│   ├── bin                 (普通命令)
│   ├── lib                 (库文件)
│   ├── local               (本地安装的软件)
│   └── share               (架构无关的数据)
└── var                     (可变数据，如日志、缓存)
    ├── log                 (日志文件)
    └── tmp                 (持久化临时文件)
```

- `bin` ：binary里面放一些可执行的命令和文件
- `sbin`：存放管理员相关的文件或程序
- `home`：存放普通用户的用户信息
- `root`：系统管理员root用户所在目录
- `lib`：操作系统开机需要用到的资源 DLL文件
- `etc`：存放配置文件信息，如mysql配置文件就在这里生成
- `boot`：引导目录/启动目录，存放linux启动必须的文件
- `dev`：对设备（硬件）进行描述的目录
- `proc`：存放系统内存文件
- `tmp`：存放临时文件
- `sys`：linux内核相关文件
- `media`：和媒体相关文件，光驱、U盘、声卡
- `mnt`：和磁盘挂载相关
- `opt`：存放软件安装包
- `user/local`：程序安装默认安装地址
- `var`：系统日志信息

# Linux实操

## Linux远程登录

远程登录Linux的工具Xshell7

怎么连接xshell：查看要连接的Linux的地址打开终端-输入`ip addr`，找到虚拟网卡`ens33`里面就有地址。或是输入`ifconfig`。

打开xshell-文件-新建-协议默认SSH-主机填写linux地址-找到地址后通过端口连接

弹出SSH安全警告说明连接成功

```shell
#显示当前用户位置
pwd
```



## Linux常见问题与解决方法

### yum镜像源过期，无法使用yum下载并安装资源

`tree`用来查看操作系统的进程树，`yum`用于下载命令

```shell
[root@xq101 ~]# tree
bash: tree: 未找到命令...
[root@xq101 ~]# yum -y install tree
已加载插件：fastestmirror, langpacks
Loading mirror speeds from cached hostfile
Could not retrieve mirrorlist http://mirrorlist.centos.org/?release=7&arch=x86_64&repo=os&infra=stock error was
14: curl#6 - "Could not resolve host: mirrorlist.centos.org; 未知的错误"


 One of the configured repositories failed (未知),
 and yum doesn't have enough cached data to continue. At this point the only
 safe thing yum can do is fail. There are a few ways to work "fix" this:

     1. Contact the upstream for the repository and get them to fix the problem.

     2. Reconfigure the baseurl/etc. for the repository, to point to a working
        upstream. This is most often useful if you are using a newer
        distribution release than is supported by the repository (and the
        packages for the previous distribution release still work).

     3. Run the command with the repository temporarily disabled
            yum --disablerepo=<repoid> ...

     4. Disable the repository permanently, so yum won't use it by default. Yum
        will then just ignore the repository until you permanently enable it
        again or use --enablerepo for temporary usage:

            yum-config-manager --disable <repoid>
        or
            subscription-manager repos --disable=<repoid>

     5. Configure the failing repository to be skipped, if it is unavailable.
        Note that yum will try to contact the repo. when it runs most commands,
        so will have to try and fail each time (and thus. yum will be be much
        slower). If it is a very temporary problem though, this is often a nice
        compromise:

            yum-config-manager --save --setopt=<repoid>.skip_if_unavailable=true

Cannot find a valid baseurl for repo: base/7/x86_64

```

但若是下载资源的镜像源过期了，常因网络超时导致资源下载失败

首先检查当前centos7默认的镜像源

```shell
[root@xq101 ~]# yum repolist
```

只需要替换默认镜像源

**第一步：**备份原本镜像源

```shell
[root@xq101 ~]# cd /etc/
[root@xq101 etc]# mkdir repo_bak
[root@xq101 etc]# mv /etc/yum.repos.d/CentOS-Base.repo /et
```

```shell
# 1. 确保备份目录存在
mkdir -p /etc/repo_bak   # -p 选项：如果已存在不会报错

# 2. 把所有现有的 .repo 文件移到备份目录（不管叫什么名字）
mv /etc/yum.repos.d/*.repo /etc/repo_bak/ 2>/dev/null
# 上面的 2>/dev/null 可以忽略“没有文件”的提示

# 3. 下载新的 CentOS 7 源（阿里云 vault 归档版）
curl -o /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo

# 4. 修正源地址（因为 CentOS 7 已 EOL，需要指向 vault）
sed -i 's|http://mirror.centos.org/centos/\$releasever|https://mirrors.aliyun.com/centos-vault/7.9.2009|g' /etc/yum.repos.d/CentOS-Base.repo

# 5. 清理缓存并重建
yum clean all
yum makecache
```

## Linux远程文件传输

下载安装FileZilla：安装版.exe 绿色版.zip

连接linux：主机前加一个`sftp://`后面再写Linux的IP地址，端口默认22

界面分为2个目录，左边的是Windows的，右边是Linux的

要将Windows里的文件转移到opt文件内，`根目录-opt-找到windows对应文件，右键上传`

检查是否传输完毕：

```shell
#将文件切换到opt目录下
[root@xq101 etc]# cd /opt    
#罗列当前目录的文件信息
[root@xq101 opt]# ll
总用量 4
drwxr-xr-x. 2 root root    6 10月 31 2018 rh
drwxr-xr-x. 9 root root 4096 6月   9 18:15 Thonny
# 这个thonny就是刚刚传输过去的
```

把Linux的文件转移到Windows里：

在Windows中选择传输到的位置，找到Linux对应文件，右键下载

## Linux vi/vim编辑器

所有Linux系统都会内置vi文本编辑器。vim具有程序编辑的能力，可以看作是Vi的增强版本，可以主动以字体颜色辨别语法的正确性，方便程序设计。代码补完、编译及错误跳转等方便编程的功能丰富，被广泛使用。

语法：`vim 文件名称`

```shell
#创建文件并打开
vim Hello.java
```

vim文本编辑器的三种模式：

1、正常模式（普通模式）：在这种模式下，不能对文件编辑，但可以浏览

2、插入模式（i o a）：可以从普通模式转变为插入模式，可以在文本内部输入内容，按`ESC`键回到正常模式

3、命令行模式（底行模式）：按`ESC`键，再按`SHIFT`+`:`从插入模式切换到底行模式，输入`wq`保存并退出，`q`直接退出，`q!`不保存并退出，最后回车完成指令。

注意：如果意外按了`Ctrl+S`，这个组合在终端里是“停止输出”的信号，按`Ctrl+Q`解除

语法：`cat 文件名称`直接查看

----------------------------

快捷键：

- 复制：普通模式下，按`yyp`复制当前行，`2yyp`复制当前光标开始的下两行

- 删除：普通模式下`dd`删除当前行向下的几行
- 查找：底行模式下，输入`/+要查找的指定内容`
- 设置行号：底行模式下，`set nu`
- 取消行号：底行模式下，`set nonu`
- 普通模式下`G`快速将光标定位到文件末尾处，`gg`快速将光标定位到文件开始处
- 定位到某一行：普通模式下`行号+shift+g`
- 撤销：insert模式下`ESC+u`
- 文本内容替换：底行模式，`%s/被替换的文本/用什么替换/g`

## Linux关机重启

（1）`shutdown`

`shutdown -h now`立即关机

`shutdown -h 1`1分钟后关机

`shutdown -r now`立即重启

（2）`halt`和shutdown一样

（3）`sync`同步内存中的数据到硬盘

（3）`reboot`重启系统

注意细节：

​	1.不管是重启系统还是关闭系统，首先要运行sync命令，把内存中的数据写入到磁盘中

​	2.目前的shutdown、reboot、halt命令在关机前都运行了sync

## 用户登录和注销

- 切换用户:
  -  `su root`/`su - xq`切换到root用户

- 退出 注销:
  - `exit`按照用户登录的顺序退出


如果从低级别用户切换到高级别用户需要密码，反之不需要密码

注意`#`是root用户，`$`是普通用户，`pwd`输出当前目录的绝对路径，`whoami`获取当前系统登录用户的名称

两种切换用户的区别：

| 命令                    | 作用                                                         | 环境变量             | 工作目录                    |
| :---------------------- | :----------------------------------------------------------- | :------------------- | :-------------------------- |
| `su xq`                 | 只切换用户身份，但**保留**原来的环境变量和工作目录           | 继承自 root          | 仍然是 root 的 `/root`      |
| `su - xq` 或 `su -l xq` | 完全切换用户，**模拟一次登录**，环境变量、工作目录都会变成目标用户的 | 重新加载为 xq 的环境 | 变成 xq 的家目录 `/home/xq` |

# Linux用户管理、运行级、帮助指令

## Linux用户管理

管理员才有创建用户权限，一般用root用户

用户创建：

- `useradd 用户名`
- `useradd -d 目录名称 用户名`创建用户的同时，自定义用户名称

给指定用户设置密码：

- 切换到管理员后`passwd 用户名`

删除用户：

- `userdel`只是删除 用户数据，对应的用户目录不会删除
- `userdel -r 用户名`删除用户的同时删除用户目录

查询用户信息：

- `id 用户名称`
- 查询当前用户详细信息：`who am i`

## Linux用户组管理

用户组：可以将多个用户（具有相同的权限）统一管理

如果不手动创建组，系统会默认使用与用户同名的组名称

创建组命令：

- `groupadd 组名称`

删除组命令：

- `groupdel 组名称`

创建用户时指定用户的组：

- `useradd -g 组名称 用户名`

修改用户所属的组：

- `usermod -g 组名称 用户名`

## Linux运行级别

Linux的运行级别有7种：

- 0：关机
- 1：单用户（找回用户丢失的密码可以用单用户模式）
- 2：多用户状态但没有网络服务（少用）
- 3：多用户但有网络服务（没有图形化界面但有网络，最常用）
- 4：系统未使用，保留给用户（少用）
- 5：图形界面
- 6：系统重启

切换运行级别口令：`init 运行级别`

查看运行级别信息：`cat /etc/inittab`

## 重置Linux root密码

启动时按e进入GRUB界面

找到以linux16开头的行数，在行的后面输入`init=/bin/sh`

输入完成后快捷键Ctrl+X进入单用户模式

在光标闪烁位置输入`mount -o remount,rw /`回车

在新的一行最后面输入`passwd`回车后输入密码，确认密码

接着在光标闪烁的位置输入`touch /.autorelabel`回车

在光标闪烁的位置继续输入`exec /sbin/init`，回车，等待系统自动修改密码，之后系统重启，新密码生效

---------------------------------

```tex
开机 → 按 e 编辑 GRUB → 加 init=/bin/sh → Ctrl+X 启动
→ 进入 root shell（只读根目录）
→ mount -o remount,rw /   （根目录变为可写）
→ passwd root             （修改密码）
→ exec /sbin/init         （正常启动）
→ 系统启动完成，新密码生效
```

## Linux帮助指令

帮助指令：

- `man 想知道的信息`
- `help 想知道的信息` 获得当前shell内置信息

# Linux常用命令

`ll`查看当前文件内部

移动文件：`mv 文件名 /目录`

文件重命名：`mv 原名字 新名字`

将目录dir1移到目录dir2里：`mv dir1/ dir2/`

清除界面：`clear`

列出详细信息：`ls -l 目录`

查询进程状态：`ps`

- `-e`/`-A`显示所有进程
- `-ef`显示所有进程的完整详细信息，e所有进程，f完整格式列表
- `aux`另一种显示所有进程的格式
- `-u root`显示指定用户root的进程

管道符：`|`将前一个命令的输出作为后一个命令的输入

`>`覆盖重定向：将输出内容写入文件，如果文件已存在，会先清空文件内容再写入，若不存在，会创建新文件

`>`追加重定向：输出内容追加到文件末尾，不会删除或修改原内容，若文件不存在，也会创建新文件

`wc -l`统计个数

`more`分页浏览，一般配合管道符号使用

--------------------------------------

## Linux文件（目录）相关指令

### 文件（目录）操作

在Linux系统中，获取文件的方式有两种，一种是通过绝对路径方式获取文件，一种是通过相对路径获取文件。

相对路径就是当前用户所在目录下的路径

显示当前目录的绝对路径：

- `pwd`

显示当前目录下的所有文件（目录）：`ls`

- 常用选项：

  - `-a`：显示当前目录下面的所有文件（目录）

  - `-l`：以列表方式显示文件（目录）信息

切换到指定目录：

- `cd /`：后面写路径
- `cd ~`：切换到用户所在目录

- `cd ..`：回到当前目录的上一级目录
- `cd -`：切换到上一条命令所在目录

创建目录：

- `mkdir`：创建一个空的单文件夹
- `mkdir -p aaa/bbb`：创建多级文件夹 使用`-p`参数指定

删除目录：

- `rmdir`：只能删除空的、且不是任何进程（包括自己的shell）的当前工作目录

创建空文件，不进入内部：

- `touch 文件名`

拷贝文件、目录：

- `cp 文件 移到的目录`移到的地方可以写相对路径（当前位置内的路径）或绝对路径
- `cp -r 目录 位置` 拷贝目录

删除文件、目录：

- `rm`：询问删除之后输入yes/no
  - `-f`参数：不询问删除
  - `-r`参数：递归删除，一般删除一个非空的文件夹需要这个参数

移动文件（剪切）或重命名：`mv 文件名 位置`

- 如果在同一目录操作就是重命名
- 不同目录操作就是移动

### 查看操作

- `cat [选项] 要查看的文件`

- `-n`：显示行号

cat只能浏览文件，并不能修改文件，为方便浏览，一般会用上管道命令`| more`

```shell
cat -n /etc/profile | more #浏览文件 显示行号 分屏幕显示 回车下移，空格翻页
```

- `more`：more指令是一个基于vi编辑器的文本过滤器，以全屏的方式显示文本文件内容，more指令内置若干快捷键

| 操作   | 功能说明                       |
| ------ | ------------------------------ |
| 空格   | 向下翻页                       |
| Enter  | 向下翻一行                     |
| q      | 代表立刻more，不再显示文件内容 |
| Ctrl+F | 向下滚动一屏幕                 |
| Ctrl+B | 返回上一屏                     |
| =      | 输出当前行号                   |
| :f     | 输出文件名和当前房号           |

- `less`：分页显示文件

- `echo`：输出内容到控制台
  - `echo 输出的内容 > 对应文件`覆盖重定向，将`echo`输出内容写入文件，如果文件已存在，会先清空文件内容再写入，若不存在，会创建新文件
  - `echo 输出的内容 >> 对应文件`追加重定向，输出内容追加到文件末尾，不会删除或修改原内容，若文件不存在，也会创建新文件
- `head -n 5`：显示文件前几行

- `tail`：
  - 显示文件末尾内容
  - `tail -f`：动态监测文件内容，中断可以用ctrl+c，这也是大多数命令程序标准退出方式

- `ln`：软连接

  - `ln -s /目录 软连接名称`：创建软连接

  - ```shell
    linkRoot -> /root #会有这样一个箭头
    ```

  - `cd linkRoot`会直接跳转到软连接所在地，可以把它理解成快捷方式

- `history`：查看历史命令
  - `history 10`：查看最近10条

## Linux时间指令

`date`获取时间:

- `data +%Y`：只显示年，月`m`日`d`时`H`分`M`秒`S`
  - `data "+%Y-%m-%d %H:%M:%S"`

设置时间：

- `data -s "2026-06-11 18:10:00"`

日历指令：

- `cal`输入当前月
- `cal 2022`输出整年

## Linux搜索查找相关指令

- `find 搜索范围 选项`从指定目录下递归地遍历各个目录，将所有满足条件的目录显示在控制台

| 选项  | 功能                 |
| ----- | -------------------- |
| -name | 按照名称查找文件     |
| -user | 查找指定用户所属文件 |
| -size | 按照指定大小查找文件 |

- `locate`：快速搜索指定文件，不是递归遍历，使用了locate数据库。使用前需用`updatedb`来更新数据库

- `which`：查看**指令**位于哪个目录下面

- `grep`：对已有结果过滤。一般配合管道符号`|`使用，即把管道符左边的结果给右边继续操作
  - `cat Hello.java | grep -ni 'Hello'`拿到前面的结果后，用grep过滤出带有Hello的结果
    - `-n`显示行号
    - `-i`忽略自动大小写

## Linux压缩和解压

Linux里的压缩文件一般是.gz

`gzip`:压缩后会**删除原文件**，只保留 `.gz` 压缩文件（除非用 `-c` 重定向）。

- `gzip`文件压缩

- `gunzip`解压

`zip`：默认**保留原文件**，同时生成新的 `.zip` 文件。

- `zip`压缩 `-r`对指定文件夹递归压缩
  - `zip -r 新名字 目录`

- `unzip`解压，`-d`解压到指定目录
  - `unzip -d /位置 解压的文件名`

`tar`命令：既可压缩也可解压 .tar.gz

- `tar 选项 压缩/解压后文件的名称 要解压/压缩的文件` 

- ```shell
  tar -zxvf kobe.tar.gz -C /home/xq
  ```

  - `-c`产生tar文件（打包文件）

  - `-v`压缩和解压时，显示对应详细信息

  - `-f`指定压缩后的文件名

  - `-z`打包的同时并压缩

  - `-x`解压tar包文件
  - `-C`解压文件到指定目录

# Linux组管理、权限管理

## Linux的组

Linux里的文件，属于对应的用户，也属于对应的组

改变文件所属的用户：`chown 用户名 文件名`

改变文件所属的组：`chgrp 组名 文件名`

修改用户所属的组：`usermod -g 新组名 用户名`

## Linux的权限

```shell
[root@xq101 kobe]# ll
总用量 8
-rw-r--r--. 1 root root 16 6月  11 17:42 aaa.py
-rw-r--r--. 1 root root 10 6月  11 17:34 hellp.txt
lrwxrwxrwx. 1 root root  5 6月  11 17:49 linkRoot -> /root

```

前面有10位字符，它表示文件类型和权限

第一位：描述文件类型

- d：文件夹（目录）
- -：文件
- l:软链接

后面几位三位一组：

第一组u：当前文件所属的用户对文件的操作权限（r：读  w：写  x：可执行）

第二组g：当前用户所属组内其它用户对文件的操作权限

第三组o：当前用户所属组之外的其它用户对文件的操作权限

改变文件权限：

- `chmod u=rwx,g=rx,o=rx 文件名`
- `chmod u-x,g+w,o+x 文件名`
- `chmod a+r 文件名`a表示所有
- 通过数字改变权限r=4 w=2 x=1

# Linux定时任务调度

## crond任务调度

定时任务调度：每个指定时间，执行特定命令或程序

任务调度的命令：`cron`，须在root用户下用

- `crontab`
  - `-e`：编辑定时任务
  - `-l`：查询定时任务
  - `-r`：删除定时任务
  - `service crond restart`：重启任务调度

- 程序：通过脚本实现

------------------------

命令：`ls -l /etc > /tmp/etc.txt`这个命令的意思是：将`/etc`目录下的文件和子目录的详细信息（长格式列表）保存到`/tmp/etc.txt`文件中，而不是显示在屏幕上。

实际用crontab编辑时会输入：

```shell
*/1 * * * * ls -l /etc/ > /tmp/etc.txt
```

| 占位符（*） | 含义                   | 范围                  |
| ----------- | ---------------------- | --------------------- |
| 第一个      | 一个小时当中的第几分钟 | 0~59                  |
| 第二个      | 一天当中第几个小时     | 0~23                  |
| 第三个      | 一个月当中的第几天     | 1~31                  |
| 第四个      | 一年当中第几个月       | 1~12                  |
| 第五个      | 一周当中的星期几       | 0~7(0和7都代表星期日) |

| 特殊符号 | 含义                                                         |
| :------- | ------------------------------------------------------------ |
| *        | 代表任何时间，比如第一个*就代表1小时每分钟都执行一次         |
| ,        | 代表不连续的时间，比如`0 8,12,16 * * *`代表1天中的8点过0分，12点过0分，16点过0分都会执行一次 |
| -        | 代表连续时间范畴`0 5 * * 1`代表周一到周六的凌晨5点过分都会执行 |
| */n      | 代表每隔多久执行一次                                         |

-------------------------------------

脚本调度：

新建一个.sh的脚本，将用户对其的权限改为可执行

```shell
[root@xq101 home]# vim my.sh
[root@xq101 home]# chmod u+x my.sh
[root@xq101 home]# crontab -e
```

my.sh脚本内信息：在这个文件追加日期日历信息

```shell
date >> /home/mycal.txt
cal >> /home/mycal.txt
```

crontab内部：一小时内每分钟执行一次脚本

```shell
*/1 * * * * /home/my.sh
```

## at任务调度

- at任务调度时一次性定时执行任务计划，at的守护线程atd以后台的模式运行，检查作业队列来运行

- 默认情况下，atd守护线程每60秒检查作业队列，有作业时会检查作业运行时间，如果时间与当前时间匹配，则运行此作业

- at命令时一次性定制的任务计划，执行完一个任务后就不再执行此任务了

- 在使用at命令时，一定要保证atd进程的启动，可以用相关指令来查看

显示所有任务的进程，并过滤出含义atd的进程：

```shell
[root@xq101 home]# ps -ef | grep atd
root       1064      1  0 05:24 ?        00:00:00 /usr/sbin/atd -f
root      22061  17726  0 14:38 pts/4    00:00:00 grep --color=auto atd
```

-----------------

at时间定义：

| 格式                   | 含义                                                         | 举例                     |
| ---------------------- | ------------------------------------------------------------ | ------------------------ |
| HH:MM                  | 当天HH:MM执行，若当天时间已过，则明天执行                    | -                        |
| 英文单词粗略估计       | midnight(00:00)、noon(12:00)、teatime(16:00)、tomorrow(明天) | -                        |
| 英文月名A日期B [年份C] | -                                                            | `January 15 2026`        |
| 日期时间戳             | 绝对计时法<br/>时间+日期<br/>时间：HH:MM<br/>日期：MMDDYY 或MM/DD/YY或MM.DD.YY | 011526 01/15/26 01.15.18 |
| now+数量 单位          | 相对计时法，以minutes、hours、days或weeks为单位              | now+5 days               |

------------------------

常用选项：

- `-m`当前任务执行后，想用户发送邮件
- `-l`（=`atq`指令）list列出当前用户的at任务队列
- `-d`（=`atrm`指令）delete删除掉at任务
- `-v`显示任务即将被执行的时间
- `-c`输出任务内容（任务指令）
- `-V`显示版本信息
- `-f <文件>`从指定文件读入，而不是从标准读入
- `-t <时间参数>`以时间参数的形式提交要运行的任务，时间参数MMDDhhmm

-------------------------

语法格式：

```shell
at [选项] [时间]
at > 命令(输入两次Ctrl+D)
```



例如：

```shell
[root@xq101 home]# at 6pm +2 days  #指定时间
at> ll<EOT>  #要执行什么指令  按两次ctrl+D结束命令输入吗
job 2 at Mon Jun 15 18:00:00 2026
[root@xq101 home]# atq  #使用atq查看系统中有没有执行工作任务
1	Mon Jun 15 18:00:00 2026 a root
2	Mon Jun 15 18:00:00 2026 a root
```

# Linux磁盘分区

## 磁盘分区机制

### 磁盘分区和Linux文件系统的关系

- Linux系统中的文件系统的总体结构是一定的：只有一个根目录，根目录下的目录结构独立且唯一（如/boot、/dec、/bin、/etc目录都是唯一的），Linux中的磁盘分区都是文件系统中的一部分
- 计算机的硬盘可以有多个、磁盘的分区也可以有多个。但每个磁盘要连接到Linux系统中，需要将分区映射到文件系统的某一个目录下，这样访问目录即可访问对应磁盘分区，这种映射称为“挂载”
- 任何目录或其父目录都要挂载到硬盘的某个分区下，如：需要将某一分区挂载到根目录下，Linux才能正常工作
- 某个分区所挂载的目录称为次分区的**挂载点**
- 磁盘的不同分区可以挂载到Linux文件系统的不同分区下，但不能同时挂载到一个相同的目录。即多个分区不可能挂载到同一个目录下

```tex
┌─────────────────────────────────────────────────────────────────┐
│                        物理磁盘（例如 /dev/sda）                  │
│  ┌──────────────┬──────────────┬──────────────┬─────────────┐  │
│  │   分区1      │   分区2      │   分区3      │   分区4     │  │
│  │ /dev/sda1    │ /dev/sda2    │ /dev/sda3    │ /dev/sda4   │  │
│  │ (大小: 1GB)  │ (大小: 50GB) │ (大小: 100GB)│ (大小: 8GB) │  │
│  └──────┬───────┴──────┬───────┴──────┬───────┴──────┬──────┘  │
└─────────┼──────────────┼──────────────┼──────────────┼─────────┘
          │              │              │              │
          ▼              ▼              ▼              ▼
    [格式化]         [格式化]         [格式化]         [格式化]
          │              │              │              │
          ▼              ▼              ▼              ▼
   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
   │ 文件系统 │   │ 文件系统 │   │ 文件系统 │   │ 文件系统 │
   │   ext4   │   │   xfs    │   │   ext4   │   │  swap    │
   └─────┬────┘   └─────┬────┘   └─────┬────┘   └─────┬────┘
         │              │              │              │
         │  挂载         │  挂载        │  挂载         │  用作交换空间
         │              │              │              │ （无挂载点）
         ▼              ▼              ▼              │
    ┌────────┐     ┌────────┐     ┌────────┐         │
    │ 挂载点  │     │ 挂载点  │     │ 挂载点  │         │
    │  /boot │     │   /    │     │ /home  │         │
    └────┬───┘     └───┬────┘     └───┬────┘         │
         │             │              │              │
         └─────────────┼──────────────┘              │
                       ▼                             │
         ┌─────────────────────────────┐             │
         │     Linux 根目录树 (/)       │             │
         │  ├── bin                    │             │
         │  ├── boot  ─────────────────┼─ (链接到分区1)│
         │  ├── dev                    │             │
         │  ├── etc                    │             │
         │  ├── home ──────────────────┼─ (链接到分区3)│
         │  ├── ...                    │             │
         │  └── var                    │             │
         └─────────────────────────────┘             │
                                                     │
                               swap分区 ──────────────┘ (内存交换，不挂载)
```

命令：`lsblk`查看分区 `-f`

```shell
[root@xq101 home]# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0   20G  0 disk 
├─sda1   8:1    0    1G  0 part /boot
├─sda2   8:2    0    2G  0 part [SWAP]
└─sda3   8:3    0   17G  0 part /
sr0     11:0    1  4.4G  0 rom  
```

```shell
[root@xq101 home]# lsblk -f
NAME   FSTYPE LABEL UUID                                 MOUNTPOINT
sda                                                      
├─sda1 xfs          52302862-8ce5-4db5-8ee1-f7f8055ab4ee /boot
├─sda2 swap         84b428e1-0a2c-43d3-b39e-4904d676b42b [SWAP]
└─sda3 xfs          4ac31817-d82a-4d83-9f25-9ec8355b2d2f /
sr0                                                      
```

这个UUID是不重复的，每一个分区在格式化之后都会生成一个唯一的UUID。如果分区不格式化，就无法挂载文件目录

sda表示硬盘的内容或者标识。在Linux里，硬盘分为两种类型：

IDE硬盘：

- hd：标识硬盘类型 IDE的硬盘
- x：不同的硬盘（a基本盘 b基本从属盘 c辅助盘 d辅助从属盘）
- ~：磁盘分区 1 2 3 4 5

SCSI硬盘sdx：

- sd：SCSI硬盘标识
- x：描述的是第几块硬盘 a b c d
- ~：磁盘分区

## 磁盘挂载

打开虚拟机，右键设置，添加硬盘。重启系统

```shell
[root@xq101 ~]# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0   20G  0 disk 
├─sda1   8:1    0    1G  0 part /boot
├─sda2   8:2    0    2G  0 part [SWAP]
└─sda3   8:3    0   17G  0 part /
sdb      8:16   0    1G  0 disk  #发现多了一块盘，但是没有分区
sr0     11:0    1 1024M  0 rom  

```

新的盘没有分区，那么要怎么分区呢：

```shell
[root@xq101 ~]# fdisk /dev/sdb
欢迎使用 fdisk (util-linux 2.23.2)。

更改将停留在内存中，直到您决定将更改写入磁盘。
使用写入命令前请三思。

Device does not contain a recognized partition table
使用磁盘标识符 0x9f81eecc 创建新的 DOS 磁盘标签。

命令(输入 m 获取帮助)：m
命令操作
   a   toggle a bootable flag
   b   edit bsd disklabel
   c   toggle the dos compatibility flag
   d   delete a partition
   g   create a new empty GPT partition table
   G   create an IRIX (SGI) partition table
   l   list known partition types
   m   print this menu
   n   add a new partition
   o   create a new empty DOS partition table
   p   print the partition table
   q   quit without saving changes
   s   create a new empty Sun disklabel
   t   change a partition's system id
   u   change display/entry units
   v   verify the partition table
   w   write table to disk and exit
   x   extra functionality (experts only)

命令(输入 m 获取帮助)：n
Partition type:
   p   primary (0 primary, 0 extended, 4 free)
   e   extended
Select (default p): p
分区号 (1-4，默认 1)：1
起始 扇区 (2048-2097151，默认为 2048)：
将使用默认值 2048
Last 扇区, +扇区 or +size{K,M,G} (2048-2097151，默认为 2097151)：
将使用默认值 2097151
分区 1 已设置为 Linux 类型，大小设为 1023 MiB

命令(输入 m 获取帮助)：w
The partition table has been altered!

Calling ioctl() to re-read partition table.
正在同步磁盘。
```

这时候就分区成功了

但我们发现还没有格式化，即没有UUID

```shell
[root@xq101 ~]# lsblk -f
NAME   FSTYPE LABEL UUID                                 MOUNTPOINT
sda                                                      
├─sda1 xfs          52302862-8ce5-4db5-8ee1-f7f8055ab4ee /boot
├─sda2 swap         84b428e1-0a2c-43d3-b39e-4904d676b42b [SWAP]
└─sda3 xfs          4ac31817-d82a-4d83-9f25-9ec8355b2d2f /
sdb                                                      
└─sdb1                                                   
sr0                                                      
```

格式化：

```shell
[root@xq101 ~]# mkfs -t ext4 /dev/sdb1
mke2fs 1.42.9 (28-Dec-2013)
文件系统标签=
OS type: Linux
块大小=4096 (log=2)
分块大小=4096 (log=2)
Stride=0 blocks, Stripe width=0 blocks
65536 inodes, 261888 blocks
13094 blocks (5.00%) reserved for the super user
第一个数据块=0
Maximum filesystem blocks=268435456
8 block groups
32768 blocks per group, 32768 fragments per group
8192 inodes per group
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376

Allocating group tables: 完成                            
正在写入inode表: 完成                            
Creating journal (4096 blocks): 完成
Writing superblocks and filesystem accounting information: 完成

```

就完成了格式化，但发现并没有挂载对应目录

```shell
[root@xq101 ~]# lsblk -f
NAME   FSTYPE LABEL UUID                                 MOUNTPOINT
sda                                                      
├─sda1 xfs          52302862-8ce5-4db5-8ee1-f7f8055ab4ee /boot
├─sda2 swap         84b428e1-0a2c-43d3-b39e-4904d676b42b [SWAP]
└─sda3 xfs          4ac31817-d82a-4d83-9f25-9ec8355b2d2f /
sdb                                                      
└─sdb1 ext4         6380e7d6-18da-4f9f-b10e-0bb9e6985903 
sr0                                                      
```

挂载：

```shell
[root@xq101 ~]# cd /
[root@xq101 /]# mkdir newdisk   #创建一个新文件夹
[root@xq101 /]# mount /dev/sdb1 /newdisk/  #将新的分区挂载到对应文件夹
```

这样就可以了：

```shell
[root@xq101 /]# lsblk -f
NAME   FSTYPE LABEL UUID                                 MOUNTPOINT
sda                                                      
├─sda1 xfs          52302862-8ce5-4db5-8ee1-f7f8055ab4ee /boot
├─sda2 swap         84b428e1-0a2c-43d3-b39e-4904d676b42b [SWAP]
└─sda3 xfs          4ac31817-d82a-4d83-9f25-9ec8355b2d2f /
sdb                                                      
└─sdb1 ext4         6380e7d6-18da-4f9f-b10e-0bb9e6985903 /newdisk
sr0                                                 
```

但这只是一个临时挂载，即当重启时会失效。

打开并编辑

```shell
[root@xq101 /]# vim /etc/fstab
```

```shell
#
# /etc/fstab
# Created by anaconda on Tue Jun  9 15:10:04 2026
#
# Accessible filesystems, by reference, are maintained under '/dev/disk'
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
#
/dev/sdb1                                 /newdisk                ext4    defaults        0 0
UUID=4ac31817-d82a-4d83-9f25-9ec8355b2d2f /                       xfs     defaults        0 0
UUID=52302862-8ce5-4db5-8ee1-f7f8055ab4ee /boot                   xfs     defaults        0 0
UUID=84b428e1-0a2c-43d3-b39e-4904d676b42b swap                    swap    defaults        0 0

```

就可以了

## 磁盘查询情况指令

查询磁盘占用情况：`df -h`

```shell
[root@xq101 ~]# df -h
文件系统        容量  已用  可用 已用% 挂载点
devtmpfs        895M     0  895M    0% /dev
tmpfs           910M     0  910M    0% /dev/shm
tmpfs           910M   11M  900M    2% /run
tmpfs           910M     0  910M    0% /sys/fs/cgroup
/dev/sda3        17G  5.5G   12G   33% /
/dev/sdb1       991M  2.6M  922M    1% /newdisk
/dev/sda1      1014M  180M  835M   18% /boot
tmpfs           182M  8.0K  182M    1% /run/user/42
tmpfs           182M     0  182M    0% /run/user/0
```

查询指定目录磁盘占用情况：`du -h [目录]`

| -s            | 指定目录大小汇总         |
| ------------- | ------------------------ |
| -h            | 带计量单位               |
| -a            | 含文件                   |
| --max-depth=1 | 子目录深度               |
| -c            | 列出明细的同时增加汇总值 |

```shell
[root@xq101 ~]# du -h --max-depth=1 /opt
0	/opt/rh
330M	/opt/Thonny
330M	/opt
```

```shell
[root@xq101 ~]# du -hac --max-depth=1 /opt
0	/opt/rh
330M	/opt/Thonny
4.0K	/opt/Hello.java
330M	/opt
330M	总用量

```

## 磁盘操作指令

`wc -l`统计个数

- 统计/opt文件夹下文件个数

  ```shell
  [root@xq101 opt]# ll
  总用量 8
  -rw-r--r--. 1 root root  102 6月   9 18:43 Hello.java
  drwxr-xr-x. 2 root root    6 10月 31 2018 rh
  drwxr-xr-x. 9 root root 4096 6月   9 18:15 Thonny
  [root@xq101 opt]# ls -l /opt | grep "^-" | wc -l  #"^-" 以文件开头 
  1
  ```

- 统计/opt文件夹下目录的个数

  ```shell
  [root@xq101 opt]# ls -l /opt | grep "^d" | wc -l  #"^d" 以目录开头
  2
  ```

- 统计/opt文件夹下的文件的个数，包括子文件夹下的

  ```shell
  [root@xq101 opt]# ls -lR /opt | grep "^-" |wc -l
  14186
  ```

- 统计/opt文件夹下的目录的个数，包括子文件夹下的

  ```shell
  [root@xq101 opt]# ls -lR /opt | grep "^d" | wc -l  #R代表递归
  1505
  ```

- 以树状结构显示目录结构（若没有tree，则用yum install tree安装）

  ```shell
  [root@xq101 opt]# tree /home
  bash: tree: 未找到命令...
  [root@xq101 opt]# yum install tree
  [root@xq101 opt]# tree /home
  /home
  ├── fox
  │   └── fox.txt
  ├── jack
  │   └── jack.txt
  ├── jerry
  ├── kobe
  │   ├── aaa.py
  │   ├── hellp.txt
  │   └── linkRoot -> /root
  ├── kobe.tar.gz
  ├── kobe.zip
  ├── mycal.txt
  ├── my.sh
  ├── xh
  ├── xm
  ├── xq
  │   └── kobe
  │       ├── aaa.py
  │       ├── hellp.txt
  │       └── linkRoot -> /root
  └── zhangsanfeng
  
  11 directories, 10 files
  ```

  

# Linux NAT网络配置

linux既能访问本地，又能访问外网是因为存在着无线网卡作中转。

```tex
Linux虚拟机            虚拟NAT路由器          Windows物理网卡              外网
(192.168.xxx.2)    →   (192.168.xxx.1)   →   (192.168.1.100)        →   (8.8.8.8)
      │                      │                        │                      │
      │ 1. 请求包             │                        │                      │
      │ 源:xxx.2:4000         │                        │                      │
      │ 目的:8.8.8.8:80       │                        │                      │
      └────────────────────→ │                        │                      │
                             │ 2. SNAT                │                      │
                             │ 源→1.100:50001         │                      │
                             │ 映射表记录             │                      │
                             └────────────────────→ │                      │
                                                    │ 3. 转发包            │
                                                    │ 源:1.100:50001       │
                                                    │ 目的:8.8.8.8:80      │
                                                    └──────────────────→ 
```

## Linux网络配置的指令

- `ipaddr`在linux查看ip地址

- `ifconfig`在linux查看ip地址

- `ping`是否ping通指定的ip地址

  ```shell
  [root@xq101 opt]# ping 192.168.83.1
  PING 192.168.83.1 (192.168.83.1) 56(84) bytes of data.
  64 bytes from 192.168.83.1: icmp_seq=1 ttl=128 time=0.923 ms
  64 bytes from 192.168.83.1: icmp_seq=2 ttl=128 time=0.473 ms
  64 bytes from 192.168.83.1: icmp_seq=3 ttl=128 time=0.383 ms
  64 bytes from 192.168.83.1: icmp_seq=4 ttl=128 time=0.374 ms
  64 bytes from 192.168.83.1: icmp_seq=5 ttl=128 time=0.413 ms
  ```

- `ipconfig`在Windows操作系统里查看网络的ip地址

### 固定ip操作

找到网络配置文件打开/etc/sysconfig/network-scripts/ifcfg-ens33

```tex
TYPE="Ethernet"
PROXY_METHOD="none"
BROWSER_ONLY="no"
BOOTPROTO="dhcp"
DEFROUTE="yes"
IPV4_FAILURE_FATAL="no"
IPV6INIT="yes"
IPV6_AUTOCONF="yes"
IPV6_DEFROUTE="yes"
IPV6_FAILURE_FATAL="no"
IPV6_ADDR_GEN_MODE="stable-privacy"
NAME="ens33"
UUID="eddc29ec-d020-46b8-81bc-f5a92e22e13c"
DEVICE="ens33"
ONBOOT="yes"
```

```tex
TYPE="Ethernet"
PROXY_METHOD="none"
BROWSER_ONLY="no"
BOOTPROTO="static"
DEFROUTE="yes"
IPV4_FAILURE_FATAL="no"
IPV6INIT="yes"
IPV6_AUTOCONF="yes"
IPV6_DEFROUTE="yes"
IPV6_FAILURE_FATAL="no"
IPV6_ADDR_GEN_MODE="stable-privacy"
NAME="ens33"
UUID="eddc29ec-d020-46b8-81bc-f5a92e22e13c"
DEVICE="ens33"
ONBOOT="yes"
IPADDR=192.168.83.135 分配给该网卡静态ip地址，表示这台机器在局域网内的固定地址
NETMASK=255.255.255.0 子网掩码，用于划分网络号和主机号
GATEWAY=192.168.83.2  默认网关
DNS1=114.114.114.114  用于把域名转换成ip地址
DNS2=1.2.4.8
```

然后重启网络服务

`systemctl restart network`

## Linux设置主机名和host映射

为方便记忆，可以给linux系统设置主机名，也可以根据需要修改主机名

可以通过`hostname`查看主机名的名称

也可以修改/etc/hostname指定主机名称，修改完后重启生效

不可以直接ping linux主机名来ping通linux。所以需要将主机名称和ip地址进行映射：修改windows的hosts文件。找到C:\windows\System32\drivers\etc下的hosts文件进行相关编辑

```tex
# Copyright (c) 1993-2009 Microsoft Corp.
#
# This is a sample HOSTS file used by Microsoft TCP/IP for Windows.
#
# This file contains the mappings of IP addresses to host names. Each
# entry should be kept on an individual line. The IP address should
# be placed in the first column followed by the corresponding host name.
# The IP address and the host name should be separated by at least one
# space.
#
# Additionally, comments (such as these) may be inserted on individual
# lines or following the machine name denoted by a '#' symbol.
#
# For example:
#
#      102.54.94.97     rhino.acme.com          # source server
#       38.25.63.10     x.acme.com              # x client host

# localhost name resolution is handled within DNS itself.
#	127.0.0.1       localhost
#	::1             localhost
```

在后面写上linuxip地址和linux主机名称即可建立映射关系

同理linux里pingwindows也是一样，找到/etc/hosts文件，建立起Windowsip和设备名的映射

# Linux进程与服务管理

## 进程概述

可以分成前台的进程和后台的进程

`ps`查看系统中有那些进程正在运行

- PID：进程号

- TTV：终端机号

- TIME：当前进行消耗的cpu时间

- CMD：当前进程的名称或者执行对应进程的命令
- user：进程所属的用户信息
- %CPU：进程占用CPU百分比
- %MEM：进程占用内存百分比
- STAT：进程的状态 S：睡眠 R：正在运行 Z：僵死程序
- START：进程的开启时间
- TIME：进程消耗CPU的时间
- COMMAND：进程启动需要用到的命令和参数

选项：

- `-a`显示进程终端的详细xinx
- `-u`以用户格式显示进程信息
- `-x`显示后台进程运行的参数

## 进程相关指令

- `ps -aux | more`

- `ps -ef`使用全格式查看所有进程信息
  - `-e`所有进程信息
  - `-f`全格式信息

- `ps -ef | grep 进程名称`查看指定进程信息

  ```shell
  [root@xq101 etc]# ps -ef | grep sshd
  root       1032      1  0 16:08 ?        00:00:00 /usr/sbin/sshd -D
  root       1174   1032  0 16:08 ?        00:00:00 sshd: root@pts/0
  root      14635   1032  0 17:35 ?        00:00:00 sshd: root@pts/2
  root      17813  14658  0 18:20 pts/2    00:00:00 grep --color=auto sshd
  
  ```

  一个进程后面标注的是父进程

- `kill 进程号`终止进程

- `kill -9 进程id`杀死某个进程 -9表示强迫某个进程立即停止

- `killall`杀死当前的进程及其子进程

- `pstree`进程树

  - `-p`显示进程id
  - `-u`显示所属用户

## 服务管理

服务就是进程，但是运行在后台，通常会监听某个窗口，等待其它程序请求，因此又称为守护进程。

- 服务管理`service`指令

  - ```shell
    [root@xq101 ~]# cd /etc/init.d/
    [root@xq101 init.d]# ll
    总用量 40
    -rw-r--r--. 1 root root 18281 5月  22 2020 functions
    -rwxr-xr-x. 1 root root  4569 5月  22 2020 netconsole绿
    -rwxr-xr-x. 1 root root  7928 5月  22 2020 network绿
    -rw-r--r--. 1 root root  1160 10月  2 2020 README
    ```

    绿色的就是被service所管理的服务 

  - `service network status`
  - `service network stop/start`
  - `setup`进入，能看到被service管理的服务，tab键切换栏

- 服务管理`chkconfig`指令

  - ```
    [root@xq101 ~]# chkconfig --list
    
    注：该输出结果只显示 SysV 服务，并不包含
    原生 systemd 服务。SysV 配置数据
    可能被原生 systemd 配置覆盖。 
    
          要列出 systemd 服务，请执行 'systemctl list-unit-files'。
          查看在具体 target 启用的服务请执行
          'systemctl list-dependencies [target]'。
    
    netconsole     	0:关	1:关	2:关	3:关	4:关	5:关	6:关
    network        	0:关	1:关	2:开	3:开	4:开	5:开	6:关
    
    ```

  - `chkconfig --list | grep network `

  - `chkconfig --level 5 network on`在运行级别为5打开网络

- `systemctl`服务管理指令：ctos7之后主要用这个管理在/usr/lib/systemd/system中查看，这个目录下的内容可以被systemctl管理，`systemctl list-unit-files`用以罗列
  - `systemctl start 服务名称`
  - `systemctl status 服务名称 `，查看状态
  - `systemctl stop 服务名称`
  - `systemctl restart 服务名称`
  - `systemctl is-enabled`配置自启动
  - `systemctl disabled未配置自启动`

- 防火墙指令：远程连接linux，需要访问对应端口，在进入后台服务程序。而在访问端口之前，会通过防火墙
  - `firewall-cmd --query-port=3306/tcp`查询防火墙是否开启端口的访问权限
  - `firewall-cmd --list-ports`查看防火墙端口有哪些
  - `firewall-cmd --permanent --add-port=3306/tcp`开放防火墙对端口的访问权限
  - `firewall-cmd --reload`重载防火墙
  - `firewall-cmd --list-port`

## 进程管理动态监控指令top

与ps一样都用于显示正在进行的进程。top与它最大的不同在于top可以在执行一段时间更新正在运行的程序

- `-d`指定秒数刷新，默认3秒
- `-i`不显示闲置/僵死进程
- `-p`

交互操作

- `P`以CPU使用率来排序，默认此项
- `M`以内存使用来排序
- `N`以PID排序
- `q`退出top

监控：进入top，按u，输入用户名

强制杀死：进入top，k，进程号，9

## 网络监控指令netstat

`netstat`

- `-an`按一定属性排列输出
- `-p`显示哪个进程正在调用
- `| more`增加可读性
- `| grep`过滤

# rpm与yum

rpm是互联网下载包和打包和安装工具

相关指令：

- `rpm -qa | more`分页查询linux里安装的rpm包
  - firefox-68.10.0-1.el7.centos.x86_64
    - firefox包的名称
    - 68.10.0-1.el7版本号
    - centos适配的操作系统
    - x86_64适配64位操作系统，i686 i286结尾的就是32位，noarch表示通用

- `rpm -q`查看是否通过rpm安装
- `-i`查看安装详细信息

- `-ql`查看安装后的文件
- `-qf 路径`查看指定文件所属的rpm包
- `rpm -e`删除rpm包文件，当该rpm包被其它rpm包所依赖时，会失败
- `rpm -e --nodeps firefox`强制删除rpm包，慎重
- `rpm -ivh 包的全名`，i安装，v显示安装详细信息，h显示安装进度条

-------------------------------

yum可以从网络上下载rpm包，并能自动处理好rpm包间的依赖关系

- `yum list | grep rpm包名称`
- `yum install rpm包名称`下载并安装

--------------------

安装tomcat：

```shell
# 安装Tomcat 7及其依赖（包括Java）[reference:0][reference:1]
sudo yum install tomcat

# 如需安装管理界面等附加组件[reference:2][reference:3]
sudo yum install tomcat-webapps tomcat-admin-webapps
```



# shell编程

shell是命令行解释器，为用户提供向linux内核发送请求以便运行程序的界面系统程序，用户可以用shell启动、挂起、停止甚至是编写一些程序。

## shell脚本编写执行方式：

- 脚本格式要求
  - 以#!/bin/bash开头
  - 脚本要有可执行权限

- 常用执行方式
  - 给要执行的脚本添加可执行权限
  - 直接用sh脚本文件名命令执行，无需赋予脚本可执行权限

```
root@xq101 ~]# mkdir shellCode
root@xq101 ~]# cd shellCode
[root@xq101 shellCode]# vim hello.sh
```

```
写程序
#i/bin/bash
echo 'Hello world'         
```

```
[root@xq101 shellCode]# ll
总用量 4
-rw-r--r--. 1 root root 32 7月  14 10:57 hello.sh
```

发现不具备权限

方法1：直接执行

```
sh hello.sh
```

方法2：赋予权限

```shell
chmod u+x hello.sh
./hello.sh #当前目录下相对路径执行
/root/shellCode/hello.sh #绝对路径
```

 ## shell变量

Linux中shell变量分为系统变量和用户自定义变量。系统变量：$HOME、$PWD、$SHELL、c等，echo $HOME等。

查询当前shell所有变量：

```
set | more
```

查询指定系统变量：

```
echo $HOME
echo $PWD
echo $SHELL
echo $USER
```

--------------------------------------------

用户自定义变量：

- 定义变量：变量=值（注意等号两边没有空格）
- 撤销变量：unset 变量
- 声明静态变量：readonly 变量（注意该变量不能unset）

```shell
vim vr.sh  #移动到对应文件夹创建文件
```

```shell
#!/bin/bash
A=100
echo $A #输出变量要加上$符号
unset A
readonly B=2 #静态变量
echo "B=$B"
unset B #这里会提示无法撤销
-------------------------------------
#也可以把linux指令的结果赋值给变量
C=`date` #反引号
echo "C=$C"
#另一种声明方式
D=$(date)
echo "D=$D"
```

```shell
chmod u+x vr.sh #修改可执行权限
./vr/sh
```

----------------------------

设置环境变量：

- 基本语法：
  - `export 变量名=变量值`：将shell变量输出为环境变量/全局变量。什么是环境变量/全局变量：一个文件设置环境变量/全局变量，其它脚本可以共享文件里的变量名

- `source`配置文件：让修改后的配置文件立刻生效
- `echo $变量名`：查询环境变量的值

-------------------------

注释：

```shell
#这是单行内容
:<<!
Here Document重定向输入配合空命令，实现多行注释
!
```

-----------------------------

设置位置参数变量：

执行shell脚本时，如果希望获取到命令行的参数信息，就可以使用到位置参数变量。比如./myshell.sh 100 200，就是一个执行shell的命令行，可以在myshell脚本中获取到参数信息。

- 基本语法：
  - `$n`n为数字，$0代表命令本身，$1~$9代表第1~9个参数，10以上的参数要用大括号，如${10}
  - `$*`代表命令行中的所有参数，把所有参数看成一个整体
  - `$@`代表命令行中所有参数，每个参数区别对待
  - `$#`代表命令行中所有参数的个数

--------------

预定义变量：

shell设计者已事先定义好的变量，可直接在shell脚本中使用

- 基本语法：
  - `$$`当前进程的进程号
  - `$!`后台运行最后一个进程的进程号
  - `$?`最后一次执行命令的返回状态。如果这个变量的值为0，证明上一个命令正确执行；如果这个变量的值为非0，则证明上一个命令执行不正确

```shell
#!/bin/bash
echo "当前进程号PID=$$"
#以后台方式运行 vr.sh
./vr/sh &
echo "最后执行程序的进程号=$!"
echo "执行的值=$?"
```

## 运算符、条件判断、循环、输入、函数

基本语法：
```shell
$((表达式))
$[表达式]
```

```shell
#!/bin/bash
total=$((1+1*1))
echo "total=$total"
tmp=`expr 10 + 10 \* 10`
echo "tmp=&tmp"
num=$[$1+$2]
```

---------------------------

判断：

```shell
if [ condition ] then
	执行代码
fi
```

- 常用判断条件

  - 字符串比较`=`
  - 两个整数比较 -lt小于 -gt大于 -le小于等于 -ge大于等于 -nt不等于
  - 按照文件权限进行判断：
    - -r可读
    - -w可写
    - -x可执行

  - 按照文件类型判断
    - -f文件存在且是常规文件，后面根文件的绝对路径
    - -e文件存在
    - -d文件存在并且文件是一个目录

特殊写法

```shell
if [true]
then
	条件恒成立
fi

if []
then
	条件恒不成立
fi
```

----------------------

if-elif-else：

```shell
if [条件判断式]
then
elif [条件判断式]
then
else
fi
```

---------------------

case：

```shell
case $变量名 in
	"值1")
	如果变量名等于值1，执行的代码;;
	"值2")
	如果变量名等于值2，执行的代码;;
	... ...
	*)
	都不满足执行的代码
esac
```

-------------------------

for：

```shell
for 变量 in $@          值1 值2 值3
do

done
```

```shell
for((i=1;i<=100;i++))
do

done
```

----------

while：

```shell
while [条件判断式]
do

done
```

------------------

read：

基本语法：`read 选项 参数`

选项：

- -p指定读取时的提示符
- -t指定读取时等待的时间（秒），如果没在指定时间内输入，就不再等待（放弃输入）

```shell
read -p "请输入：" num1
read -t 10 -p "请输入" num2
```

-------------------------

函数

系统函数：

- `basename 文件完整路径 [文件后缀]` 获取文件名
- `dirname 文件完整路径 [文件后缀]` 获取路径

自定义函数

```shell
function getSum(){
	sum=$[$n1+$n2];
}
read n1
read n2
getSum $n1 $n2
```

# linux日志管理

日志：日志文件时重要的系统信息文件，其中记录了很多重要的系统事件，包括用户的登录信息、系统的启动信息、系统的安全信息、邮件相关信息、各种服务相关信息等。

日志对于安全来说也很重要，它记录了系统每天发生的各种事情，通过日志来检查错误发生的原因，或者收到攻击时攻击者留下的痕迹。

日志时用来记录重大事件的工具

Linux绝大多数日志文件保存在/var/log目录中

| 日志文件          | 说明                                                         |
| ----------------- | ------------------------------------------------------------ |
| /var/log/boot.log | 系统的启动日志                                               |
| /var/log/cron     | 记录与系统定时任务相关的日志                                 |
| /var/log/cups     | 记录打印信息的日志                                           |
| /var/log/dmesg    | 记录了系统在开机时内核自检的信息，也可以使用dmesg命令直接查询内核自检信息 |
| /var/log/btmp     | 记录错误登录的日志。这是二进制的文件，不能直接使用cat vi命令查看，应使用lastb命令查看 |
| /var/log/lastlog  | 记录系统中所有用户最后一次登录时间的日志。二进制文件，用lastlog打开 |
| /var/log/mailog   | 记录邮件信息的日志                                           |
| /var/log/message  | 记录系统重要消息的日志。这个日志文件会记录linux系统的绝大多数重要信息。如果系统出现问题，首先要检查这个日志文件 |
| /var/log/secure   | 记录验证和授权方面的信息。只要涉及账户和密码的程序都会记录。比如系统的登录、ssh登录、su切换用户、sudo授权、甚至添加用户和修改用户密码都会记录在这个日志文件中 |

| 日志文件      | 说明                                                         |
| ------------- | ------------------------------------------------------------ |
| /var/log/wtmp | 永久记录所有用户的登录、注销信息。同时记录系统的启动、重启、关机事件。二进制文件，使用last命令查看 |
| /var/log/ulmp | 记录当前已登录的用户信息。这个文件会随着用户的登录和注销而不断变化，只记录当前登录用户的信息。这个文件不能使用vi查看，应使用w、who、users命令查看 |

------------------

centos7日志服务是rsysloged

```shell
[root@xq101 shellCode]# ps -aux | grep rsyslog
root       1060  0.0  0.3 222740  7248 ?        Ssl  07:15   0:01 /usr/sbin/rsyslogd -n
root      13059  0.0  0.0 112828   980 pts/0    S+   12:43   0:00 grep --color=auto rsyslog

```

```shell
[root@xq101 shellCode]# systemctl list-unit-files | grep rsyslog
rsyslog.service                               enabled 
```

```shell
[root@xq101 shellCode]# more /etc/rsyslog.conf
#查看它的配置文件，#都是注释可以不用看
```

第一个*代表日志类型：

| 日志类型             | 日志描述                    |
| -------------------- | --------------------------- |
| autj                 | pam产生的日志               |
| authpriv             | ssh ftp等登陆信息的验证信息 |
| corn                 | 时间任务相关的信息          |
| kern                 | 内核相关                    |
| lpr                  | 打印相关的信息              |
| mail                 | 邮件相关信息                |
| mark(syslog)-rsyslog | 服务内部信息                |
| news                 | 新闻组                      |
| user                 | 用户程序产生的相关信息      |
| local 1-7            | 自定义日志设备              |

第二个*代表日志级别：

| 日志级别 | 日志级别的描述信息                                           |
| -------- | ------------------------------------------------------------ |
| debug    | 有调试信息的，记录日志信息最多                               |
| info     | 一般日志信息，最常用                                         |
| notice   | 提醒信息，需要检查程序，不理会可能出现错误                   |
| warning  | 警告信息，出现警告时，程序可能已经出现问题，但不影响程序正常运行，尽快进行处理，以免导致服务宕机 |
| err      | 错误信息，出现这一项时。服务出现问题，无法确认是否能正常运行 |
| crit     | 严重级别，阻止整个系统或者程序不能正常工作的信息             |
| alert    | 需立即修改的信息                                             |
| emerg    | 记录内核崩溃信息                                             |
| none     | 什么都不记录                                                 |

从上到下，日志级别从低到高，记录的信息越来越少

由日志服务rsyslogd记录的日志文件，

从左到右记录事件产生事件，主机名称，sshd服务进程，事件描述

```shell
[root@xq101 log]# cat secure
Jul 13 20:34:10 xq101 sshd[6390]: Accepted password for root from 192.168.83.1 port 49272 ssh2
Jul 13 20:34:10 xq101 sshd[6390]: pam_unix(sshd:session): session opened for user root by (uid=0)
```

---------------------------------

自定义日志：

在/etc/rsyslog.conf中添加一个日志文件/var/log/xq.log，当有事件发生时，比如sshd相关服务的事件。该文件会接收到信息并保存。

编辑/etc/rsyslog.conf文件，添加自定义日志信息

```shell
vim /etc/rsyslog.conf
```

```shell
# 自定义日志文件 各种类型各种级别都能录入
*.*                                                     /var/log/xq.log
```

```shell
reboot
```

```shell
[root@xq101 ~]# cd /var/log
[root@xq101 log]# cat xq.log
Jul 14 13:05:42 xq101 kernel: Initializing cgroup subsys cpuset
Jul 14 13:05:42 xq101 kernel: Initializing cgroup subsys cpu
Jul 14 13:05:42 xq101 kernel: Initializing cgroup subsys cpuacct
Jul 14 13:05:42 xq101 kernel: Linux version 3.10.0-1160.el7.x86_64 (mockbuild@kbuilder.bsys.centos.org) (gcc version 4.8.5 20150623 (Red Hat 4.8.5-44) (GCC) ) #1 SMP Mon Oct 19 16:18:59 UTC 2020
```

------------------------

日志轮替：按照一定规则，将一些不需要的旧文件删掉

用/etc/logrotate.conf这个配置文件进行管理

几个重要的默认参数：

- weekly每周轮替一次
- rotate 4一个日志文件最多保存4个版本，多了会删除
- create产生轮替之后生成一个新的空白文件放在其后
- dateext：日志轮替文件名字的命名方式

注意看这条规则:如果你要添加自己的日志轮转规则，**新建一个文件**放到 `/etc/logrotate.d/` 目录下（例如 `/etc/logrotate.d/myapp`）。系统每天执行 logrotate 时，会自动扫描并应用这个文件里的规则。

```shell
# RPM packages drop log rotation information into this directory
include /etc/logrotate.d
```

进入后是系统自己的轮替规则

```shell
[root@xq101 ~]# cd /etc/logrotate.d
[root@xq101 logrotate.d]# ll
总用量 68
-rw-r--r--. 1 root root  91 9月  30 2020 bootlog
-rw-r--r--. 1 root root 160 9月  19 2018 chrony
-rw-r--r--. 1 root root  71 9月  30 2020 cups
-rw-r--r--. 1 root root  93 10月  1 2020 firewalld
-rw-r--r--. 1 root root 758 10月  2 2020 glusterfs
-rw-r--r--. 1 root root 172 9月  30 2016 iscsiuiolog
-rw-r--r--. 1 root root 165 10月 14 2020 libvirtd
-rw-r--r--. 1 root root 142 10月 14 2020 libvirtd.qemu
-rw-r--r--. 1 root root 106 4月  11 2018 numad
-rw-r--r--. 1 root root 136 2月  28 2020 ppp
-rw-r--r--. 1 root root 408 8月   3 2017 psacct
-rw-r--r--. 1 root root 115 10月 14 2020 samba
-rw-r--r--. 1 root root 237 10月 16 2020 sssd
-rw-r--r--. 1 root root 224 10月 13 2020 syslog
-rw-r--r--. 1 root root 132 11月 17 2020 tomcat
-rw-r--r--. 1 root root 100 10月 31 2018 wpa_supplicant
-rw-r--r--. 1 root root 103 10月  2 2020 yum
```

如何将自定义日志文件加入日志轮替：

- 第一种：直接在/etc/logrotate.conf配置文件中写入对该日志的轮替策略（不推荐）
- 第二种：在/etc/logrotate.d目录下新建该日志的轮替文件。在轮替文件中定义轮替策略，因为该目录中的文件都会被包含到主配置文件logrotate.conf中。

推荐用第二种办法，因为系统中需要轮替的日志文件非常多，为了可读性方便，建立单独定义轮替规则

```shell
cd /etc/logrotate.d
vim xqlog
```

```shell
/var/log/xq.log
{
 missingok      # 如果日志文件不存在，不报错，静默跳过
 daily          # 轮替频率：每天执行一次轮替
 copytruncate   # 轮替方式：先拷贝当前日志内容到新文件，再清空原文件（不改变文件句柄，无需重启服务）
 rotate 4       # 保留份数：最多保留 4 个历史归档文件（即 xq.log.1 ~ xq.log.4）
 notifempty     # 如果日志文件为空，则不进行轮替
}
```

------------------------------------------------------------------

Logrotate 常用规则全清单（按功能分类）

根据需求，把下面这些参数组合进你的 `{}` 中。

轮替周期（触发条件）

| 参数           | 含义                                                    |
| :------------- | :------------------------------------------------------ |
| `daily`        | 每天轮替（通常配合 cron 每日执行）                      |
| `weekly`       | 每周轮替（默认以周一开始）                              |
| `monthly`      | 每月轮替（每月第一天）                                  |
| `yearly`       | 每年轮替（1月1日）                                      |
| `size 100M`    | **按大小触发**（大于 100MB 时立即轮替，优先级高于时间） |
| `maxsize 100M` | 在定时执行时，若日志超过 100M 则轮替（兼顾时间与大小）  |

归档文件命名与保留

| 参数                 | 含义                                                     |
| :------------------- | :------------------------------------------------------- |
| `rotate 5`           | 保留 5 个旧归档（轮替第 6 次时删除最旧的）               |
| `rotate 0`           | 不保留任何归档，轮替后直接删除旧日志                     |
| `maxage 7`           | 删除超过 7 天的归档文件（与 `rotate` 数量限制取交集）    |
| `dateext`            | 归档文件后缀使用日期（如 `xq.log-20260714`）而非数字序号 |
| `dateformat -%Y%m%d` | 自定义日期格式（配合 `dateext` 使用）                    |
| `extension .log`     | 指定归档文件的后缀名                                     |

轮替动作（核心操作方式）—— **重要**

| 参数                    | 含义                                                         |
| :---------------------- | :----------------------------------------------------------- |
| `create 0640 root root` | **（默认）** 轮替后**新建**一个空日志文件，并赋予权限和属主（需重启服务读取新句柄） |
| `copytruncate`          | **拷贝并截断**原文件（不改变 inode，进程无需重启，但可能丢微量数据） |
| `renamecopy`            | 将当前日志重命名为归档，再新建空文件（适用于某些特定文件系统） |

错误处理与特殊场景

| 参数            | 含义                                                         |
| :-------------- | :----------------------------------------------------------- |
| `missingok`     | 文件不存在时不报错（你已启用）                               |
| `notifempty`    | 文件为空时不轮替（你已启用）                                 |
| `nomissingok`   | （默认）文件丢失时抛出错误                                   |
| `ifempty`       | （默认）即使文件为空也轮替（与 `notifempty` 相反）           |
| `sharedscripts` | 配合 `prerotate/postrotate` 时，所有匹配的日志只执行一次脚本（而非每个文件一次） |

压缩相关

| 参数                        | 含义                                                         |
| :-------------------------- | :----------------------------------------------------------- |
| `compress`                  | 轮替后使用 gzip 压缩归档（变为 `.gz`）                       |
| `nocompress`                | 不压缩（默认）                                               |
| `delaycompress`             | 推迟压缩：最近一次轮替的文件不压缩，下次再压缩（通常配合 `compress` 使用） |
| `compresscmd /usr/bin/gzip` | 指定压缩工具                                                 |

------------------------------------------------------------------------------

linux中内存日志：

linux中，有一部分日志信息是没有写到日志文件里面去的，而是写在内存当中的。这些日志的特点是日志信息随时发生变化。比如linux内核的信息日志。内存日志还有一个特点是linux系统在重新启动的适合，内存日志被清空。

常用指令如下：

- journalctl查看所有内存日志
- journalctl -n 3 查看最新3条
- journalctl --since 15:00 --until 15:10 查看区间时间内的日志 可加日期
- journalctl -p err 查看报错日志
- journalctl -o verbose 日志详细内容
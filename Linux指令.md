[[_TOC_]]

# 基本操作
* 打开终端 Ctrl+Alt+T
* [Ubuntu终端基础操作](https://blog.csdn.net/gaojinshan/article/details/9314435)
* sudo 管理者权限
* 查看IP和MAC地址
  * hostname -I -> tueimmk-argos 主机名
  * ip addr show -> 129.187.227.229 IP地址
  * ifconfig -a -> ether: 08:60:6e:86:4a:2f MAC地址
* [复制转移删除文件](https://www.cnblogs.com/liaojie970/p/6746230.html)
  * 复制：
    * cp -r 原路径 目标路径 （复制目录下(-r)所有文件recursive）
    * 多文件原路径为 /home/usr/dir/{file1,file2,file3,file4}
  * 转移：mv -i 原路径 目标路径 （(-i)如有则询问是否覆盖）
  * 删除：rm -ir 文件
  * 创造：mkdir 文件夹路径
  * ls -l 文件夹 查看文件夹和文件的读写权限
* [解压文件](https://www.cnblogs.com/cursorhu/p/5891699.html)：unzip filename.zip -d 目标文件夹
* 查看文件信息磁盘占用
  * [文件信息](https://blog.csdn.net/qq446282412/article/details/10414499)：du -h (-h是human-readable 以K，M，G为单位，提高信息的可读性)
  * [磁盘占用](https://blog.csdn.net/achenyuan/article/details/78674102)：df -h
* 添加删除PYTHONPATH环境变量
  * echo $PYTHONPATH 查看 （echo命令用于在shell中打印shell变量的值，或者直接输出指定的字符串。）
  * export PYTHONPATH=/usr/local/bin:$PYTHONPATH 暂时修改
  * vim ~/.bashrc  export PATH=/usr/local/bin:$PATH 当前用户永久修改
  * [添加](https://blog.csdn.net/weixin_38870322/article/details/80169531)，和[gedit](https://blog.csdn.net/c20081052/article/details/79715132): gedit ~/.bashrc export PYTHONPATH=/usr/local/bin:$PYTHONPATH source ~/.bashrc
  * [删除](https://www.it-swarm.dev/zh/linux/%E4%BB%8E-path%E5%8F%98%E9%87%8F%E4%B8%AD%E5%88%A0%E9%99%A4%E5%86%97%E4%BD%99%E8%B7%AF%E5%BE%84/1068333844/)
  * export PATH=路径1:路径2:路径4

# screen
* screen远程结果不会随ssh中断而中断
 1. 本地 Tools→Start SSH session 连接打开远程命令窗口
 2. 在命令窗口输入screen打开进入一个窗口
 3. python3 FaceID.py 运行一个程序
* Ctrl-A then Ctrl-D或关闭命令窗口 退出detach the screen session
* “Ctrl-a” “k” 删除会议 或者 退出后直接screen -list 看到pid之后 kill+pid
* screen -r 重新进入resume your screen session
* screen —help
* Ctrl-C中断程序 Ctrl-Z暂停fg重新开始 https://blog.csdn.net/gaojinshan/article/details/9314435
* 挂起screen，显示attached无法重连
  * screen -ls  （列出状态为Attached的session id）
  * screen -D  -r ＜session-id>  （-D -r 先踢掉前一用户，再登陆）
* 命名
  * screen -S yourname -> 新建一个叫yourname的session
  * https://www.cnblogs.com/mchina/archive/2013/01/30/2880680.html
  * Ctrl+A:sessionname newname
  * https://superuser.com/questions/370510/rename-screen-session
* Linux Screen 怎么查看之前输出
  * Screen link: http://blog.sina.com.cn/s/blog_83dc494d0101fvit.html
  * 直接在screen翻页。[Ctrl] + [A]，再按[ESC]，进入复制模式，默认翻页快捷键是[Ctrl]+[F]，[Ctrl]+[B]
  * Linux link: https://blog.csdn.net/ocean20/article/details/80913251

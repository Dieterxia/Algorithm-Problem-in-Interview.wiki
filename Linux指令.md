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

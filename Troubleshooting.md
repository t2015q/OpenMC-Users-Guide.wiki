# 问题与解决
下面内容总结了我认识OpenMC以来，所遇到的小问题以及解决方案。希望能帮到你。

## sudo  apt-get  update  error
当你输入这个指令，碰到如下问题：<br>
>
              tang@tang-VirtualBox:~$ sudo  apt-get  update
             [sudo] password for tang: Reading package lists... Done
             E: Could not get lock /var/lib/apt/lists/lock - open (11: Resource temporarily unavailable)
             E: Unable to lock directory /var/lib/apt/lists/

你需要使用命令移除一些文件：<br>
>
             sudo  rm  /var/lib/apt/lists/lock
             假如问题还存在：
             sudo  rm  /var/cache/apt/archives/lock
             sudo  rm  /var/lib/dpkg/lock


## conda  not  found 
当你在终端输入： conda <br>
出现如下情况：<br>
>
             conda: commond  not  found

还记得安装Anaconda的过程吗?出现这个问题的原因是你没有为anaconda添加bash指令。 <br>
请在终端输入 ：<br>
>
             gedit  ~/.bashrc   …………. 将会显示一份文档
             export  PATH="/home/user_name/anaconda3/bin:$PATH"   ……在文档末尾处添加这句指令   
             保存并退出 (user_name是你Linux的用户名)
             source  ~/.bashrc            ……. 终端输入，立即执行修改
             结束

你再输入conda试试，会不会提示错误呢？<br>

## 设置Ubuntu的代理
假如你是在虚拟系统使用Ubuntu，以下方法可以帮你设置代理：<br>
查看 :[链接1](https://www.jianshu.com/p/bac7acda1720)  [链接2](http://www.zhimengzhe.com/linux/269426.html) <br><br>

寻找免费的Shadowsocks节点，请访问：[ss账号](https://github.com/Alvin9999/new-pac/wiki/ss%E5%85%8D%E8%B4%B9%E8%B4%A6%E5%8F%B7)<br><br>
如何使用和下载Shadowsocks？请访问：[shadowsocks](https://github.com/shadowsocks/shadowsocks-windows/wiki/Shadowsocks-Windows-%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)<br><br>

# 未完，待续.......................


Openmc v1和V2版本
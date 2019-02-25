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

## HDF5 error
当你完成openmc的编译与安装，尝试下载截面库的时候，发生了这样的错误：<br>
> 
               tang@tang-VirtualBox:~$ openmc-get-nndc-data
               Warning! ***HDF5 library version mismatched error***
               The HDF5 header files used to compile this application do not match
               the version used by the HDF5 library to which this application is linked.
               Data corruption or segmentation faults may occur if the application continues.
               This can happen when an application was compiled by one version of HDF5 but
               linked with a different version of static or shared HDF5 library.
               You should recompile the application or check your shared library related
               settings such as 'LD_LIBRARY_PATH'.
               You can, at your own risk, disable this warning by setting the environment
               variable 'HDF5_DISABLE_VERSION_CHECK' to a value of '1'.
               Setting it to 2 or higher will suppress the warning messages totally.
               Headers are 1.10.1, library is 1.10.2
	       SUMMARY OF THE HDF5 CONFIGURATION
	       =================================

这是由于HDF5版本太高的缘故，需要重新编译HDF5和OpenMC。<br>
我发现的是0.10.0版本的OpenMC支持hdf5版本不高于1.10.1<br>
如何解决？<br>
>   
               你安装Anaconda时候，它自动帮你安装了HDF5了。
               先检查一下conda列表，如果你hdf5在conda列表里，请移除它。
               conda  list            显示conda程序列表
               conda  remove  hdf5    移除已经安装的hdf5
               conda  install  hdf5=1.10.1      安装1.10.1版本hadf5
               重新编译、安装OpenMC，这步应该会吧？不用我教了。

##  OpenMC的1.0和2.x版本
当你运行OpenMC时候，发现如下错误：<br>
> 
          ERROR: HDF5 data format uses version 1.0 whereas your installation of OpenMC
                 expects version 2.x data.

OpenMC自0.10.0发布以来，为了适应光子传输能力以及运行耦合中子、光子计算的能力，数据文件的格式做了改变。目前openMC 1.10.0分为1.0 和 2.x 版本，这就需要核数据库的格式与版本兼容，才能运行openMC。2.x版本的数据库将支持0.10.0即以上的版本。openMC 0.10.0早期发布时候是1.0版本，因为我用conda方法安装的openMC是1.0版本的，而使用源码编译openMC时候，就变成2.x版本了。可能conda上的openMC文件库，开发人员还没有改动吧。<br>

#### 如果你使用NNDC数据库，请访问：
下载需要代理：[NNDC_1.0](https://anl.app.box.com/s/a6sw2cep34wlz6b9i9jwiotaqoayxcxt) 、 [NNDC_2.x](https://anl.app.box.com/s/snrluuy79o2fffpvpng9bsuis5kl811d)<br>

#### 如果你使用JEFF数据库，请访问：
下载需要代理：[JEFF3.2_2.x](https://openmc.mcs.anl.gov/other-data-libraries/)<br>

##  JEFF  add_element('C',1) error
openMC使用JEFF数据库来划分天然核素的时候，要注意一点：<br>
当你打算划分碳的时候会报错：<br>
>  
        add_element('C',1) 
        报错，提示无法划分这一元素

我们必须改成：<br>
> 
        add_nuclide('C0',1)

其他关于天然核素的问题我暂时没有发现。<br>
NNDC数据库，可以正常使用此功能。 <br>


# 未完，待续.......................



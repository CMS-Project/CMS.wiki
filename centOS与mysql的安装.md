## 安装centos
### 首先，要有一张CentOS的安装介质。这里我们采用自己烧制U盘。在bios引导菜单选择USB启动，进入centos安装界面
### 选择第一项安装或升级现有的系统
![](http://files.jb51.net/file_images/article/201304/CentOS64/image001.png)
 
###  出现安装引导界面，点击next；
### 语言选择，中文和英语皆可，貌似选择中文之后可能会出现乱码，所以我们在这里先选择English
![](http://files.jb51.net/file_images/article/201304/CentOS64/image004.png)
### 键盘选择U.S.English进入下一步
![](http://files.jb51.net/file_images/article/201304/CentOS64/image005.png)
### 选择Basic Storage Devies进入下一步
### 询问是留存已经存在的数据，由于这次是装一台单系统选择Yes,discard any data进入下一步
### Hostname随意填写（名.姓）进入下一步
### 一路next到填写root密码（要是密码太简单会提示你，选择useanyway即可）
### 硬盘分区这里，我们选择useallspace，然后使用系统默认分区方式（要自己分区的话勾上review and modify partitioning layout 选项）
![](http://files.jb51.net/file_images/article/201304/CentOS64/image012.png)
### 将更改写入硬盘，选择write changes to disk
![](http://files.jb51.net/file_images/article/201304/CentOS64/image015.png)
### 选择安装引导程序的硬盘
![](http://files.jb51.net/file_images/article/201304/CentOS64/image016.png)
### 选择安装系统类型，这里我们安装服务器版本选择basic server
![](http://files.jb51.net/file_images/article/201304/CentOS64/image017.png)
### 下一步安装完成，点击reboot，重启之后就进入系统了，输入之前设置的root密码进入系统，到这里centos就安装完成了
## 接下来安装mysql，不过要先配置网络
### 进入系统后，输入    vi  /etc/sysconfig/network-scripts/ifcfg-eth0   （可能部分机器默认网卡配置文件为ifcfg-em1）
### 文件内容参照以下更改
BOOTPROTO=static   #启用静态IP地址

ONBOOT=yes  #开启自动启用网络连接

IPADDR=192.168.21.129  #设置IP地址（根据自己局域网情况填写）

NETMASK=255.255.255.0  #设置子网掩码

GATEWAY=192.168.21.2   #设置网关（根据自己局域网情况填写）

DNS1=8.8.8.8 #设置主DNS

DNS2=8.8.4.4 #设置备DNS

IPV6INIT=no  #禁止IPV6


### 保存退出后，重启网络服务     service network restart
### 测试网络    ping www.baidu.com   ,成功ping通进行下一步
### 查看是否已经存在mysql，使用命令 rpm -qa | grep mysql，如果存在使用rpm -e mysql删除之前的mysql。
### 输入yum list | grep mysql来查看可安装的mysql版本
### 输入yum install -y mysql-server mysql mysql-deve来安装mysql及其组件，这里是从网络上下载，所以在complete出现之前不要进行其他操作。
### 出现complete，代表安装完成，接下来配置就不做详细介绍了
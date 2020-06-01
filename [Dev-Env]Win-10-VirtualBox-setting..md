操作系统win 10



运行 VirtualBox-5.1.30-118389-Win.exe 安装

管理->全局设定->更新->去掉检查更新.

新建-> 类型:linux 版本:Ubuntu(64-bit) 名字:linux-remote

下一步->下一步->下一步->创建

安装

设置共享文件夹:

https://jingyan.baidu.com/article/2fb0ba40541a5900f2ec5f07.html







安装node:
```
curl -L https://git.io/n-install | bash
cd ./n/bin
./n 8.9.3
npm install n -g
npm install -g cnpm --registry=https://registry.npm.taobao.org
cnpm i supervisor -g
```
网卡设置
关闭ubuntu

设置->网络->网卡2->hostOnly->dhcp: min->192.168.56.101 max->192.168.56.101

启动ubuntu

sudo vim /etc/network/interfaces

---------------------------------------------

auto enp0s8

iface enp0s8 inet dhcp

---------------------------------------------




reboot ubuntu

安装SSH-server: sudo apt-get install openssh-server

https://blog.csdn.net/netwalk/article/details/12952051




## window firewall config

https://blog.csdn.net/qq_2300688967/article/details/80356613
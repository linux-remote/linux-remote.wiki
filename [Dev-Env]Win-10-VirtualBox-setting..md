操作系统win 10



安装 VirtualBox， 必须 5.1.30 版本以上。

管理->全局设定->更新->去掉检查更新.

新建-> 类型:linux 版本:Ubuntu(64-bit) 名字:linux-remote

下一步->下一步->下一步->创建
加载 server 版 iso：`ubuntu-20.04-live-server-amd64.iso`, 不要装 desktop 版， 那玩意真机上都很卡。

安装 断网装快
选择安装 SSH server？ 不要装, 内部通信使用 telnet 就好, 它会一直保持连接，即使window待机睡眠也不会断。而SSH长时间不用就会断开。<br>
telnet 使用 putty，很稳。比 window 自己的好用（颜色格式不会乱）。

设置共享文件夹:

https://jingyan.baidu.com/article/2fb0ba40541a5900f2ec5f07.html

共享文件夹权限：

`sudo usermod -aG vboxsf linux-remote`

https://blog.csdn.net/superbfly/article/details/50844206

1.关闭ubuntu的防火墙 
```
ufw disable
```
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

<!--
主机设置 -> 网络 -> 网卡2 -> hostOnly

vmbox -> 管理 -> 主机网络管理器 -> 选中 hostonly 网卡 -> 属性 -> dhcp: min->192.168.56.101 max->192.168.56.101<br>
https://www.jianshu.com/p/891920b172fc

### ubuntu < 18.04 netwrok setting

sudo vim /etc/network/interfaces

```
auto enp0s8

iface enp0s8 inet dhcp

```
-->
### ubuntu >= 18.04 netwrok setting
https://oldtang.com/2314.html
```
# Host Only
network:
  ethernets:
    enp0s8:
      addresses:
      - 192.168.56.101/24
      nameservers:
        addresses: [223.5.5.5, 223.6.6.6]
  version: 2

```

reboot ubuntu

### 不要使用 SSH
使用 telnet, 它会一直保持连接，即使window待机睡眠也不会断。而SSH长时间不用就会断开。



共享文件夹权限： `sudo usermod -aG vboxsf linux-remote`

安装SSH-server: sudo apt-get install openssh-server

https://blog.csdn.net/netwalk/article/details/12952051


如果ping 不通 192.168.56.101 需要配置 window firewall config

https://blog.csdn.net/qq_2300688967/article/details/80356613
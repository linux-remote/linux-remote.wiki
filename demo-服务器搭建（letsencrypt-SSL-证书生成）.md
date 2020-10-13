# 停服务证书生成
获取 certbot-auto
```sh
wget https://dl.eff.org/certbot-auto
chmod a+x certbot-auto
```
配置80端口接收服务器
```
cd /opt
git clone https://github.com/hezedu/entrance-80.git --depth=1
cd entrance-80
npm run pro
```

[不使用泛域名](https://community.letsencrypt.org/t/wildcard-certificate-using-webroot-certbot/56586/2)

Dev 有用的参数: `--dry-run`
# 生成
./certbot-auto certonly --webroot --agree-tos --email hezedu@hotmail.com --webroot-path /opt/entrance-80/certbot-web-root/ -d demo.linux-remote.org


## 坑
### webroot
certbot 的临时文件不是直接放在 webroot 的，而是 webroot 下的 `.well-known/acme-challenge/`。 所以你需要: `mkdir -p .well-known/acme-challenge/`
# Renew
`./certbot-auto renew`

90天有效期。需在过期前 30 天 renew.
## 坑
### 配置文件
它是根据 /etc/letsencrypt/renewal/你的域名.conf 来更新的。如果你之前用了ngnix 后来又不用了，就得修改该配置文件。我是删了，结果只好拷了个别的过来。

### 配置项目 SSL 证书
```
mkdir /opt/linux-remote/secure
chmod 700 /opt/linux-remote/secure
cd /etc/letsencrypt/demo.linux-remote.org/
cp privkey1.pem /opt/linux-remote/secure/privkey.pem
cp fullchain1.pem /opt/linux-remote/secure/fullchain.pem
chown -R linux-remote /opt/linux-remote/secure
```
## 开启注册服务
```
cd /opt
git clone https://github.com/linux-remote/demo-adduser-server.git --depth=1
cd demo-adduser-server
npm run pro
```
<!-- 
### 删除不要的域名
需要清理下面三个文件夹：

- `/etc/letsencrypt/archives`
- `/etc/letsencrypt/live`
- `/etc/letsencrypt/renewal`
-->
## 参考
[参考](https://community.letsencrypt.org/t/correct-way-to-completely-remove-issued-certificate-s-for-a-domain/7409/5)<br>
[生成](https://moxo.io/blog/2018/01/30/obtain-and-renew-tls-certs-using-letsencrypt/)<br>
[安装certbot](https://www.jianshu.com/p/23aa1eef5b23)

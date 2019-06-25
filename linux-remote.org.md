# 不用停服务证书生成
[不使用泛域名](https://community.letsencrypt.org/t/wildcard-certificate-using-webroot-certbot/56586/2)

Dev 有用的参数: `--dry-run`
## 生成
./certbot-auto certonly --webroot --agree-tos --email hezedu@hotmail.com --webroot-path /opt/public -d linux-remote.org -d register.linux-remote.org -d  demo.linux-remote.org

## Renew
`./certbot-auto renew`

90天有效期。需在过期前 30 天 renew.

## 参考
https://moxo.io/blog/2018/01/30/obtain-and-renew-tls-certs-using-letsencrypt/
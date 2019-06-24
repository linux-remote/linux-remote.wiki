# 不用停服务证书生成
### 不可使用泛域名 
https://community.letsencrypt.org/t/wildcard-certificate-using-webroot-certbot/56586/2

<del>./certbot-auto --webroot --webroot-path /opt/public/.well-known/acme-challenge/ -m hezedu@hotmail.com --agree-tos --server https://acme-v02.api.letsencrypt.org/directory -d "*.linux-remote.org" --preferred-challenges dns-01 certonly</de>

https://moxo.io/blog/2018/01/30/obtain-and-renew-tls-certs-using-letsencrypt/

certbot certonly --webroot --agree-tos --email hezedu@hotmail.com --webroot-path /var/www/letsencrypt --domains linux-remote.org register.linux-remote.org demo.linux-remote.org static.linux-remote.org api.linux-remote.org

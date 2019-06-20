# 不用停服务泛域名证书生成

./certbot-auto --webroot --webroot-path /opt/public/.well-known/acme-challenge/ -m hezedu@hotmail.com --agree-tos --server https://acme-v02.api.letsencrypt.org/directory -d "*.linux-remote.org" --preferred-challenges dns-01 certonly

https://moxo.io/blog/2018/01/30/obtain-and-renew-tls-certs-using-letsencrypt/
location ^~ /.well-known/acme-challenge/ {
  default_type "text/plain";
  root /var/www/letsencrypt;
}
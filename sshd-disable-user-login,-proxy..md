## disable user login
```
vim /etc/ssh/sshd_config
AllowUsers  root
# DenyUsers  username
systemctl restart sshd.service
```
http://blog.itpub.net/29626120/viewspace-1689845/
https://www.cnblogs.com/xiaochina/p/5920057.html
https://www.alibabacloud.com/help/zh/faq-detail/41501.html
## only disable user proxy
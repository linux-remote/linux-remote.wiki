### 命令
```
su guest
exit
```
### tail -f /var/log/auth.log
auth.log 会动
```
Jun 25 22:04:35 dw-VirtualBox su[5870]: pam_unix(su:session): session opened for user guest by (uid=1000)
Jun 25 22:04:35 dw-VirtualBox su[5870]: pam_systemd(su:session): Cannot create session: Already running in a session
Jun 25 22:04:55 dw-VirtualBox su[5870]: pam_unix(su:session): session closed for user guest
```
### w 查看
无反应 `su guest --login` 也一样。
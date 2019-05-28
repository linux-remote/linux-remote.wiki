```
session store 获取最后更新时间.

server.getConnections((err, result) => {}); 获取是否还存在连接.
ws 会使 connection + 1;
上传文件会使 connection + 1;
上传文件 aborted 会在中断后二分钟左右触发. connection 会减一.
```
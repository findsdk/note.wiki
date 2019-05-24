步骤 2: 安装
yum 安装 Nginx，非常简单，一条命令。

$ sudo yum install nginx
步骤 3: 配置 Nginx 服务
设置开机启动

$ sudo systemctl enable nginx
启动服务

$ sudo systemctl start nginx
停止服务

$ sudo systemctl restart nginx
重新加载，因为一般重新配置之后，不希望重启服务，这时可以使用重新加载。

$ sudo systemctl reload nginx
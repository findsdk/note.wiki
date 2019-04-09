sudo su


cd /usr/local     # golang安装到此路径下

wget https://storage.googleapis.com/golang/go1.6.3.linux-amd64.tar.gz

tar -xvf go1.6.3linux-amd64.tar.gz

vim /etc/profile # 设置系统 GOROOT 并添加环境变量 

    export GOROOT=/usr/local/go

    export PATH=$PATH:$GOROOT/bin

source /etc/profile     # 重载此文件

cd ~     # 到家目录下面设置自己的GOPATH 这样不会污染其他用户的
vim .bash_profile
    export GOPATH=$HOME/shadowsocks
source .bash_profile



go get github.com/shadowsocks/shadowsocks-go/cmd/shadowsocks-server

cd shadowsocks/

ls
    bin pkg src

cd bin/

shadowsocks-server -h # 查看帮助

vim config.json # 编写配置文件
    {
        "server":"127.0.0.1",
        "server_port":8388,
        "local_port":1080,
        "password":"xxxx",
        "method": "aes-128-cfb-auth",
        "timeout":600
    }

./shadowsocks-server > log & # 在后台运行ss服务


nginx 
$ /usr/sbin/nginx –s reload


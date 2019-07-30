## 需求

1、VPS需要开启25端口，这个直接发工单要主机商开启。

2、域名解析，如果你想邮件地址格式都为*@xx.com的形式，则为xx.com设置MX记录，需要添加以下2条解析记录。

```
#MX记录
xx.com MX 10 mx.xx.com
#A记录 
mx.xx.com A 服务器IP
```

## NPM安装

### 1、安装NPM
```
#Debian/Ubuntu系统
curl -sL https://deb.nodesource.com/setup_10.x | bash -
apt-get install -y nodejs git screen

#Centos系统
curl -sL https://rpm.nodesource.com/setup_10.x | bash -
yum install nodejs git screen -y
```

### 2、安装Forsaken Mail

```
git clone https://github.com/denghongcai/forsaken-mail.git
cd forsaken-mail
#安装Forsaken Mail
npm install
#后台运行Forsaken Mail
screen -S forsakenmail
npm start
```

最后按Ctrl+A，再按D键返回主界面，然后打开http//mx.xx.com:3000就可以查看Forsaken Mail邮箱界面了，如果你打不开界面，可能还需要开启防火墙端口，一般该情况在CentOS系统上出现最多，这里就说下CentOS开启操作。

```
#Centos 6系统
iptables -I INPUT -p tcp --dport 3000 -j ACCEPT
service iptables save
service iptables restart

#CentOS 7系统
firewall-cmd --zone=public --add-port=3000/tcp --permanent 
firewall-cmd --reload
```

## Docker安装
### 1、安装Docker
```
#CentOS 6
rpm -iUvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
yum update -y
yum -y install docker-io
service docker start
chkconfig docker on

#CentOS 7、Debian、Ubuntu
curl -sSL https://get.docker.com/ | sh
systemctl start docker
systemctl enable docker
```
### 2、安装Forsaken Mail
```
docker run --name forsaken-mail -d -p 25:25 -p 3000:3000 denghongcai/forsaken-mail
```

安装成功后打开http//mx.xx.com:3000就可以了，如果打不开界面请参考NPM安装步骤。

## 配置Https访问

如果你不习惯使用http//mx.xx.com:3000，或者想使用Https域名访问主界面，那我们可以使用Caddy反代。

这里所使用的域名只能是上面设置MX记录的xx.com，并提前将域名A记录解析到服务器IP。

### 1、安装Caddy

使用命令：

```
wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubiBackup/doubi/master/caddy_install.sh && chmod +x caddy_install.sh && bash caddy_install.sh
#备用地址
wget -N --no-check-certificate https://www.moerats.com/usr/shell/Caddy/caddy_install.sh && chmod +x caddy_install.sh && bash caddy_install.sh
```

### 2、配置Caddy

```
#以下全部内容是一个整体，请修改2个域名后一起复制到SSH运行！
echo "xx.com {
 gzip
 tls admin@moerats.com
 proxy / mx.xx.com:3000
}" > /usr/local/caddy/Caddyfile
```

tls参数会自动帮你签发ssl证书，如果你要使用自己的ssl，改为tls /root/xx.crt /root/xx.key即可。后面为ssl证书路径。

### 3、启动Caddy

```
/etc/init.d/caddy start
```

最后可以打开 https://xx.com 访问了。
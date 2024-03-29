# ubuntu server 在terminal下配置科学上网
## 1、下载clash并上传到server
从[这里](https://github.com/Kuingsmile/clash-core/releases)下载linux下的clash，这里使用的是clash-linux-amd64-v1.18.0.gz
x64需要下载下面的文件，解压后是clash-linux-amd64-v1.18.0
<img width="907" alt="image" src="https://github.com/yangzijia/linux_clash/assets/23122269/e2716672-43e3-4f4a-99b0-e1bb47c422be">

## 2、配置并运行clash
```shell
makedir /opt/clash
mv clash-linux-amd64-v1.18.0 /opt/clash/clash
cd /opt/clash
# 下载订阅链接
wget -O config.yaml [clash的订阅链接]

# --2021-05-01 22:39:37--  [订阅链接]
# Resolving www.sub-speeder.com (www.sub-speeder.com)... 104.21.18.176, 172.67.182.209, 2606:4700:3035::ac43:b6d1, ...
# Connecting to www.sub-speeder.com (www.sub-speeder.com)|104.21.18.176|:443... connected.
# HTTP request sent, awaiting response... 200 OK
# Length: 44830 (44K) [application/octet-stream]
# Saving to: ‘config.yaml’

# 100%[======================================>] 44,830       287KB/s   in 0.2s   

# 2021-05-01 22:39:38 (287 KB/s) - ‘config.yaml’ saved [44830/44830]

wget -O Country.mmdb [Country.mmdb的下载地址]
# 这里我没找到Country.mmdb的下载地址在哪，所以直接从windows上的clash配置文件目录下复制的。

chmod +x clash 
# 现在/opt/clash下应该有以下内容
# clash config.yaml Country.mmdb

# 启动方法    这里 [-d .] 是指指定配置目录
./clash -d .

```

显示下面的内容表示启动成功
<img width="815" alt="image" src="https://github.com/yangzijia/linux_clash/assets/23122269/9944f0c5-824b-4720-80cd-45af7659ca01">


## 3、启动系统代理
这里可以先不用配置，我没有验证这一步是否是必须做的。当时从网上找的方法配置了这些，不知道怎么删除配置，可以操作下面步骤4之后看看能不能成功。
```
[root@localhost ~]# gsettings set org.gnome.system.proxy mode 'manual'
[root@localhost ~]# gsettings set org.gnome.system.proxy.http port 7890
[root@localhost ~]# gsettings set org.gnome.system.proxy.http host '127.0.0.1'
[root@localhost ~]# gsettings set org.gnome.system.proxy.socks port 7891
[root@localhost ~]# gsettings set org.gnome.system.proxy.socks host '127.0.0.1'
[root@localhost ~]# gsettings set org.gnome.system.proxy ignore-hosts "['localhost', '127.0.0.0/8', '::1']"
```
## 4、使用代理
利用 Export 命令使用代理
Clash 运行后，其在后台监听某一端口。Ubuntu 下使用代理，需要 export 命令。根据 config 配置文可以查看到件Clash 代理端口（订阅转换后，端口为7890），设置系统代理命令为：
```
export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 all_proxy=socks5://127.0.0.1:7890
```
可以将该命令添加到 .bashrc 中，登陆后该用户自动开启代理。
取消系统代理：

```
unset  http_proxy  https_proxy  all_proxy
```
## 5、验证是否成功
```
curl www.google.com
```
<img width="1699" alt="image" src="https://github.com/yangzijia/linux_clash/assets/23122269/010c697e-bc2e-4b19-ae49-f1bc3c45ddc8">

## 6、设置密码
export 命令其他用户执行后也可以使用该代理，此时通过可以更换代理端口、添加密码等措施加以限制。修改 /etc/clash/config.yaml 文件部分配置：
```
mixed-port: 12345
authentication:
  - "用户名1:密码1"
  - "用户名2:密码2"
allow-lan: true
mode: Rule
log-level: info
external-controller: :9090
```
mixed-port: 12345 就是混合代理端口，即使用代理时所指定的端口。然后需要重启 Clash，命令为：
```
sudo systemctl restart clash
```
根据上述配置文件，export 命令变为
```
export https_proxy=http://用户名1:密码1@127.0.0.1:12345 http_proxy=http://用户名1:密码1@127.0.0.1:12345 all_proxy=socks5://用户名1:密码1@127.0.0.1:12345

```
## 7、参考
https://blog.iswiftai.com/posts/clash-linux/

https://github.com/ghostxu97/clash-for-linux?tab=readme-ov-file

https://www.moralok.com/2023/05/27/how-to-install-clash-on-ubuntu/

https://cmacp.com/auth/register?code=mtoT

https://github.com/Kuingsmile/clash-core/releases

https://clash.razord.top/#/proxies

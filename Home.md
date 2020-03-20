我们不生产水，我们只是大自然的搬运工！！！
233boy的一键SS搭建:
https://github.com/233boy/ss/wiki/Shadowsocks%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B

233BOY的一键安装V2RAY脚本:
https://github.com/233boy/v2ray/wiki/V2Ray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC

主页是这个
https://github.com/233boy/v2ray/wiki
备注:233boy还提供一键SS安装等，牛🐮


wulabing的一键安装V2RAY脚本，NGNIX:

https://github.com/wulabing/V2Ray_ws-tls_bash_onekey


WINDOWS客户端v2rayN:
https://github.com/2dust/v2rayN/releases

安卓客户端v2rayNG:
https://github.com/2dust/v2rayNG/releases

这是多PC系统客户端:
https://github.com/v2ray/v2ray-core/releases

-----波仔的V2RAY分享-
准备好你的域名
申请地址：https://freenom.com （若你是申请不了免费的，那么请移步下面）
收费申请地址：https://www.namesilo.com   (随便申请一个年付 0.99/美元的域名，支付宝支付)
解析好你的域名（指向 VPS IP），波仔推荐你使用二级域名（XXX.XXX.XXX）
若不懂二级域名为何物，请移步视频区：点击观看
安装好 curl、wget
yum -y install wget    ##ContOS Yum 安装 wget
apt-get install wget   ##Debian Ubuntu 安装 wget
apt-get update -y && apt-get install curl -y    ##Ubuntu/Debian 系统安装 Curl 方法
yum update -y && yum install curl -y            ##Centos 系统安装 Curl 方法
安装/更新方式（h2 和 ws 版本已合并）
Vmess+websocket+TLS+Nginx+Website
wget -N --no-check-certificate -q -O install.sh "https://raw.githubusercontent.com/wulabing/V2Ray_ws-tls_bash_onekey/master/install.sh" && chmod +x install.sh && bash install.sh
启动方式
systemctl start v2ray #启动 V2ray 
systemctl stop v2ray #停止 V2ray 
systemctl start nginx #启动 Nginx 
systemctl stop nginx #停止 Nginx 
相关目录
伪装的 Web 目录：/home/wwwroot/3DCEList
V2ray 服务端配置：/etc/v2ray/config.json
Nginx 目录： /etc/nginx
证书文件: /data/v2ray.key 和 /data/v2ray.crt

-----------------------一键Trojan-------------------------------------

https://www.atrandys.com/2019/1963.html

波仔在 atrandys 的基础之上，合成了 4 IN 1 的一个 BBRPLUS 加速脚本，方便大家使用
安装好 curl，若是有此环境，请跳过
apt-get update -y && apt-get install curl -y    ##Ubuntu/Debian 系统安装 Curl 方法
yum update -y && yum install curl -y            ##Centos 系统安装 Curl 方法
有些 VPS 需要安装 XZ 压缩工具
apt-get install xz-utils   #Debian/Ubuntu 安装 XZ 压缩工具命令
yum install xz    #CentOS 安装 XZ 压缩工具
Trojan 一键脚本代码：
bash <(curl -s -L https://github.com/V2RaySSR/Trojan/raw/master/Trojan.sh)

trojan服务端怎么修改密码
trojan服务端配置文件路径如下，如需修改内容，修改以下文件即可。
/usr/src/trojan/server.conf
修改完成后，重启trojan服务端即可，同时客户端的密码也要同步修改哦。
systemctl restart trojan

TRAJAN安卓客户端igniter，感谢波仔的收集:
https://github.com/V2RaySSR/Trojan/releases
及
https://github.com/trojan-gfw/igniter/releases


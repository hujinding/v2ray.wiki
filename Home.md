我们不生产水，我们只是大自然的搬运工！！！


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

这是多系统客户端，没搞懂
https://github.com/v2ray/v2ray-core/releases

-----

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


# ipsec.conf 部分选项的解释

选项|含义
--|--
auto=add | 开机时仅读取连接配置参数, 不主动发起连接。适用于服务器端等待客户端主动发起连接请求的情况。
auto=route | 直到左右两端子网的任意主机向对方发起访问请求时才会创建 IPsec 连接。
auto=start | 开机主动建立 IPsec 安全连接。
auto=ignore | 该条配置将被忽略。

https://wiki.strongswan.org/projects/strongswan/wiki/ConnSection

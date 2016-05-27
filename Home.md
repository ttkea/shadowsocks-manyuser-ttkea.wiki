Welcome to the shadowsocks-manyuser-ttkea wiki!
版权属于: 伪技术の宅
原文地址: http://blog.liujason.com/2941.html
多个shadowsocks-manyuser服务器下分出部分节点给高级付费用户使用 ss-panel moess适用

在使用sspanel时经常会想要部分用户，比如付费用户能不仅可用免费用户能用的节点，还要能用vip节点。

这里我给出一个完美的解决方案可以实现各种类型用户的细分。重点是思路，如何操作看大家的想象力吧

普通用户plan A，付费用户plan B。
然后到pro节点的后端修改db_transfer.py，在81行
SELECT port, u, d, transfer_enable, passwd, switch, enable FROM user后面加上where plan=’B’
SELECT port, u, d, transfer_enable, passwd, switch, enable FROM user where plan=’B’
如果只让那个节点自己用就改成plan c这样的
我这里后台不能修改用户信息，只能进数据库修改

补充：
shadowsocks开启udp的方法  http://blog.liujason.com/archives/2944

shadowsocks开启UDP方法：修改server_pool.py
把51行，110行-112行的注释去掉
self.udp_servers_pool = {}
udp_server = udprelay.UDPRelay(a_config, self.dns_resolver, False)
udp_server.add_to_loop(self.loop)
self.udp_servers_pool.update({port: udp_server})

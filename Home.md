Welcome to the shadowsocks-manyuser-ttkea wiki!
版权属于: 伪技术の宅
原文地址: http://blog.liujason.com/2941.html
多个shadowsocks-manyuser服务器下分出部分节点给高级付费用户使用 ss-panel moess适用

在使用sspanel时经常会想要部分用户，比如付费用户能不仅可用免费用户能用的节点，还要能用vip节点。

这里我给出一个完美的解决方案可以实现各种类型用户的细分。重点是思路，如何操作看大家的想象力吧

普通用户plan A，付费用户plan B。
然后到pro节点的后端修改db_transfer.py，在121行
allow = switchrule.isTurnOn(row) and row['enable'] == 1 and row['plan'] == b and row['u'] + row['d'] < row['transfer_enable']


如何设置高级节点并仅允许高级用户连接
1.修改ssmanyuser目录下shadowsocks文件夹中的db_transfer.py 第81行
将cur.execute里面的的sql语句后面加上WHERE plan = 'xxx'
比如
cur.execute("SELECT port, u, d, transfer_enable, passwd, switch, enable FROM user WHERE plan = 'pro'")
2.如果节点上ss已经运行,清先停止服务,然后删除这个目录里的所有.pyc文件,再启动服务即可


补充：
shadowsocks开启udp的方法  http://blog.liujason.com/archives/2944

shadowsocks开启UDP方法：修改server_pool.py
把51行，110行-112行的注释去掉
self.udp_servers_pool = {}
udp_server = udprelay.UDPRelay(a_config, self.dns_resolver, False)
udp_server.add_to_loop(self.loop)
self.udp_servers_pool.update({port: udp_server})

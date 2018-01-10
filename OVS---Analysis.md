```
datapath/vport-netdev.c :43    netdev_port_receive
datapath/vport.h :83

struct sk_buff - kernel stuff
https://wiki.linuxfoundation.org/networking/sk_buff
http://www.skbuff.net/skbuff.html

datapath/linux/compat/skbuff-openvswitch.c:293     rpl_skb_scrub_packet

lib/netdev-provider.h : ~150
datapath/vport.c : 481    ovs_vport_receive

lib/netdev.c: 641 - skusit ci po pridany wlan0 nevrati error

```

http://docs.openvswitch.org/en/latest/topics/porting/

Odin agent src:
https://github.com/lalithsuresh/odin-agent/blob/e15712e2cd14ad857ee30124372b04dcacfefbfc/src/odinagent.cc#L383
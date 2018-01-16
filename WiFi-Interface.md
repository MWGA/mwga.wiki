```
     +------------------+                   +------------------+
     |   WiFi Interface |                   |       OVS        |
     |                  |                   |                  |
 +--------+          +--------+         +--------+             |
 |WiFi NIC|          | vEth0  +---------+  vEth1 |             |
 +--------+          +--------+         +--------+             |
     |                  |                   |                  |
     +------------------+                   +------------------+
```

WiFi Inerface program is in Python using Scrapy Library. It consists of two main functions: receive_encapsulate, decapsulate_send.

### recieve_encapsulate
1. Receive 802.11 frame from NIC
1. Encapsulate the entire frame in Ethernet (src, dst, type ?)
1. Forward the frame to OVS (vEth0 interface) 


### decapsulate_send
1. Receive Ethernet frame from OVS (vEth0)
1. Decapsulate the Ethernet frame 
1. Maybe update some fields?
1. Inject the 802.11 frame to NIC

![](https://cdn.discordapp.com/attachments/360053172494139393/402501268750467083/IMG_20180115_173513.jpg)
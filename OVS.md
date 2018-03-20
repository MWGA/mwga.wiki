### OVS components:
- **ovs-vswitchd**, a daemon that implements the switch, along with a companion Linux kernel module for flow-based switching.
- **ovsdb-server**, a lightweight database server that ovs-vswitchd queries to obtain its configuration.
- **ovs-dpctl**, a tool for configuring the switch kernel module.
- Scripts and specs for building RPMs for Citrix XenServer and Red Hat Enterprise Linux. The XenServer RPMs allow Open vSwitch to be installed on a Citrix XenServer host as a drop-in replacement for its switch, with additional functionality.
- **ovs-vsctl**, a utility for querying and updating the configuration of ovs-vswitchd.
- **ovs-appctl**, a utility that sends commands to running Open vSwitch daemons.
- **ovs-ofctl**, a utility for querying and controlling OpenFlow switches and controllers.
- **ovs-pki**, a utility for creating and managing the public-key infrastructure

### Basic Install
Ubuntu dependencies:
```
sudo apt-get install -y git automake autoconf gcc uml-utilities libtool libssl-dev libcap-ng-dev
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
sudo python get-pip.py
sudo pip install six
```
Install:
```
git clone https://github.com/MWGA/ovs
cd ovs
./boot.sh
./configure
make -j4      # -j4 means use 4 CPU cores to compile -> its quicker
sudo make install
```

Installed directories:
```
cd /usr/local/share/openvswitch/scripts
cd /usr/local/bin/
```
___
Or include ovs binaries in your PATH, hence add this to `.bashrc`
```
export PATH=$PATH:/usr/local/share/openvswitch/scripts
```
From now on only binary names will be used. It is assumed that the installation is correct!

### Installing custom OVS in mininet VM
https://github.com/mininet/mininet/wiki/Installing-new-version-of-Open-vSwitch
```
apt-get remove openvswitch-common openvswitch-datapath-dkms openvswitch-controller openvswitch-pki openvswitch-switch
git clone https://github.com/MWGA/ovs && cd ovs
./boot.sh
./configure --prefix=/usr --with-linux=/lib/modules/`uname -r`/build
make -j2
make install
make modules_install
rmmod openvswitch
depmod -a
```

___

### Running OVS
```
[root@localhost utilities]# ./ovs-ctl start          # this should start the necessary services, like so:
/usr/local/etc/openvswitch/conf.db does not exist ... (warning).
Creating empty database /usr/local/etc/openvswitch/conf.db [  OK  ]
Starting ovsdb-server                                      [  OK  ]
system ID not configured, please use --system-id ... failed!
Configuring Open vSwitch system IDs                        [  OK  ]
Inserting openvswitch module                               [  OK  ]
Starting ovs-vswitchd                                      [  OK  ]
Enabling remote OVSDB managers                             [  OK  ]
```
Now the OVS components are running. You can interact with them using: `ovs-vsctl` or `ovs-appctl` or others...

### Using OVS as a gateway for VM (as described [here][1])
```
      +---------------------------------------------------------------+
      |                                                               |
      |                              VM                               |
+-----+-----+                                                         |
|           |                                                         |
|   eth0    +------------+                                            |
|           |            |                                            |
+-----+-----+            |                                            |
      |                  |                                            |
      |                  |                                            |
      |        +---------+--------+          +-------------------+    |
      |        |                  |          |                   |    |
      |        |                  |          |                   |    |
      |        |   ovs bridge     +----------+    IP STACK       |    |
      |        |    (mybridge)    |          |                   |    |
      |        |                  |          |                   |    |
      |        +------------------+          +-------------------+    |
      |                                                               |
      |                                                               |
      |                                                               |
      |                                                               |
      +---------------------------------------------------------------+

```
```
ovs-vsctl add-br mybridge
ifconfig mybridge up
ovs-vsctl add-port mybridge eth0      # this will drop ssh connnection to VM!
ifconfig eth0 0
dhcient mybridge                      # at this point ping google.com should work!
route -n                              # only to verify 
```

```
ifconfig wlx004f81048a95 down
iwconfig wlx004f81048a95 mode monitor
ifconfig wlx004f81048a95 up

ovs-vsctl add-br mybridge
ifconfig mybridge up
ovs-vsctl add-port mybridge wlx004f81048a95
 
```
Perform restart, with configuration wipe:
```
ovs-ctl stop; rm /usr/local/etc/openvswitch/conf.db; ovs-ctl start;
```

### OVS Log levels & debug
```
ls /usr/local/var/log/openvswitch      # from: ovs-ctl --help
ovs-appctl vlog/list
ovs-appctl vlog/set ANY:file:dbg
```
Default log files: `/usr/local/var/log/openvswitch`

### Install iwconfig (like ifconfig for wifi)
```
yum -y install epel-release
yum -y install wireless-tools
```
---
### Useful stuff:
If you get error like this in log file (tail -f /usr/local/var/log/openvswitch/ovs-vswitchd.log)
```
2018-01-10T11:10:25.504Z|00031|dpif|WARN|system@ovs-system: failed to add wlx004f81048a95 as port: Invalid argument
2018-01-10T11:10:25.504Z|00032|bridge|WARN|could not add network device wlx004f81048a95 to ofproto (Invalid argument)
```
Just re-plug the wifi adapter, or try different USB port.

### References: 
- [Introduction to Open vSwitch (OVS)][1]
- [Open vSwitch on Linux, FreeBSD and NetBSD][2] 
- [Open vSwitch Deep Dive The Virtual Switch for OpenStack][3]
- [OVS man pages][4]
- https://www.usenix.org/node/188961
- https://gist.github.com/olegslavkin/af989e7a850eb67fa779
- [Porting Open vSwitch to New Software or Hardware][5]
- [Software-Defined Wi-Fi Networks with Wireless Isolation][6]

[1]: https://www.youtube.com/watch?v=rYW7kQRyUvA
[2]: http://docs.openvswitch.org/en/latest/intro/install/general/
[3]: https://www.youtube.com/watch?v=x-F9bDRxjAM
[4]: http://openvswitch.org/support/dist-docs/
[5]: http://docs.openvswitch.org/en/latest/topics/porting/
[6]: https://wiki.helsinki.fi/display/WiFiSDN/Software-Defined+Wi-Fi+Networks+with+Wireless+Isolation
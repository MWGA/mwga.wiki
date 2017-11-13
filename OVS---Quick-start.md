Good into video: https://www.youtube.com/watch?v=rYW7kQRyUvA
https://www.usenix.org/node/188961

```
vagrant up centos-7
vagrant ssh centos-7

cd /vagrant
git pull
./boot.sh
./configure
make
make install

export PATH=$PATH:/usr/local/share/openvswitch/scripts
ovs-ctl start     # this should start the necessary services, like this:
```
```
[root@localhost utilities]# ./ovs-ctl start
/usr/local/etc/openvswitch/conf.db does not exist ... (warning).
Creating empty database /usr/local/etc/openvswitch/conf.db [  OK  ]
Starting ovsdb-server                                      [  OK  ]
system ID not configured, please use --system-id ... failed!
Configuring Open vSwitch system IDs                        [  OK  ]
Inserting openvswitch module                               [  OK  ]
Starting ovs-vswitchd                                      [  OK  ]
Enabling remote OVSDB managers                             [  OK  ]

```

More details: https://github.com/MWGA/ovs/blob/master/Documentation/intro/install/general.rst

OVS comes with different components:
- **ovs-vswitchd**, a daemon that implements the switch, along with a companion Linux kernel module for flow-based switching.
- **ovsdb-server**, a lightweight database server that ovs-vswitchd queries to obtain its configuration.
- **ovs-dpctl**, a tool for configuring the switch kernel module.
- Scripts and specs for building RPMs for Citrix XenServer and Red Hat Enterprise Linux. The XenServer RPMs allow Open vSwitch to be installed on a Citrix XenServer host as a drop-in replacement for its switch, with additional functionality.
- **ovs-vsctl**, a utility for querying and updating the configuration of ovs-vswitchd.
- **ovs-appctl**, a utility that sends commands to running Open vSwitch daemons.
- **ovs-ofctl**, a utility for querying and controlling OpenFlow switches and controllers.
- **ovs-pki**, a utility for creating and managing the public-key infrastructure

### Install iwconfig
```
yum -y install epel-release
yum -y install wireless-tools
```
### Log levels & debug
```
ovs-appctl vlog/list
ovs-appctl vlog/set ANY:file:dbg
```
Default log files: `/usr/local/var/log/openvswitch`
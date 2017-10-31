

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
ovs-ctl start
```

More details: https://github.com/MWGA/ovs/blob/master/Documentation/intro/install/general.rst
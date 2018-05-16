* https://stackoverflow.com/questions/25641630/virtual-networking-devices-in-linux
* https://www.fir3net.com/Networking/Terms-and-Concepts/virtual-networking-devices-tun-tap-and-veth-pairs-explained.html
* https://stackoverflow.com/questions/25641630/virtual-networking-devices-in-linux

```bash
> ip link add veth0 type veth peer name veth1
> ifconfig veth0 up
> ifconfig veth1 up
```
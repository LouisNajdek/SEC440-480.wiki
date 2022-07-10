### Interface configuration

Your network interfaces can edited at `/etc/network/interfaces`

The public interface can be sent to DHCP if your network allows it.

`# ENS 224`

`auto ens224`

`allow-hotplug ens224`

`iface ens224 inet dhcp`

The private interface for your internal network will be a static address.

`# ens192 `

`auto ens192`

`iface ens192 inet static`

`address 192.168.100.1/24`

`dns-nameservers 192.168.100.2`

Restart networking with `systemctl restart networking`

### NAT & Masquerading 

The firewall used is nftables, which is used instead of the common iptables. 

`systemctl enable nftables.service && systemctl start nftables.service`

This will start the nftables service. The rules for nftables can be edited at the location `/etc/nftables.conf` with the text editor of your choice.

The following addition to that file will enable network address translation and masquerading. 

![nftables](https://i.imgur.com/adAEapA.png)


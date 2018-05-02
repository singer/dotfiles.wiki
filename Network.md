#### Docker networks
http://docker-k8s-lab.readthedocs.io/en/latest/docker/bridged-network.html

####
sudo ip addr flush dev enp0s25


### MTS
`sudo iptables -t mangle -A POSTROUTING -j TTL --ttl-set 65`

### Using nmcli to create static lan ethernet connection
```
# nmcli con add con-name "static-ens32" ifname ens32 type ethernet ip4 xxx.xxx.120.44/24 gw4 xxx.xxx.120.1
# nmcli con mod "static-ens32" ipv4.dns "xxx.xxx.120.1,8.8.8.8"
# nmcli con up "static-ens32" iface ens32```
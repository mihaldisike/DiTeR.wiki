https://en.opensuse.org/LXD
```
zypper -n in lxd lxc attr
systemctl start lxc.service
systemctl enable lxc.service
systemctl enable lxd
systemctl start lxd
lxd init --minimal
#
```

all default are ok, we just do not care about ipv6 at this moment


########September 2023
the default of the firewall are BROKEN!

#we only run php so is ok, but in theory we should use another one where the machine are more isolated
```
firewall-cmd --permanent --zone=trusted --add-interface=lxdbr0
```
#this specific operation REQUIRES a full restart, not just a normal reload
```
firewall-cmd --list-all-zones
```


#show available image
```
lxc image list images: | grep -i 'opensuse' | grep x86_64 | grep CONTAINER
```

#we base on the current 15.5 

```
lxc launch images:c85bf2a77569 container2
```

#execute inside the container

```
lxc exec $containername-dominio bash
lxc exec $containername-dominio -- zypper -n in vim
```

install vim in container


# additional link
#### confirm is enought to use the trusted zone
https://discuss.linuxcontainers.org/t/setup-bridge-networking-with-firewalld/14952

# additional postfix
```
zypper -n in postfix lmdb
cd /etc/postfix
postmap relay
postfix start
postfix enbale

```

remember to allow to trust mynetwork
remember inet interfaces all

DiTer will save all important information  into database and then reuse when need
get 

```
lxc exec $containername-dominio -- hostname -I
```
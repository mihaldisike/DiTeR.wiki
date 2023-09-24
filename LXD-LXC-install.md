https://en.opensuse.org/LXD
```
zypper in -n lxd lxc attr
systemctl start lxc.service
systemctl enable lxc.service
systemctl enable lxd
systemctl start lxd
```
rclxd start

lxd init #how to run this in auto ?

all default are ok, we just do not care about ipv6 at this moment

#show available image

`lxc image list images: | grep -i 'opensuse' | grep x86_64 | grep CONTAINER`

#we base on the current 15.5 

`lxc launch images:c85bf2a77569 container2`

#execute inside the container

`lxc exec container2 bash`
zypper in -n lxd lxc attr
systemctl start lxc.service
systemctl enable lxc.service

rclxd start

lxd init #how to run this in auto ?
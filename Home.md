Welcome to the zfs-ha wiki!

Assume base system configured with EL7 via puppet, add ZFS filesystem.

yum install pcs fence-agents-all

# disable firewall
systemctl stop firewalld
systemctl disable firewalld

yum install device-mapper-multipath.x86_64
touch /etc/multipath.conf

systemctl start multipathd
systemctl enable multipathd

cd /usr/lib/ocf/resource.d/heartbeat/
wget https://github.com/skiselkov/stmf-ha/raw/master/heartbeat/ZFS

# Cluster build 
# Password
# 
passwd hacluster
systemctl enable pcsd
systemctl enable corosync
systemctl enable pacemaker
systemctl start pcsd

pcs cluster auth node1 node2
pcs cluster setup --start --name zfsX node1,node1-ext node2,node2-ext

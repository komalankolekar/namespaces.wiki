ip link  --> list interfaces

ip netns add <nsamespace_name> --> create network namespace

ip netns  --> list netwprk namespace

ip route

arp 



inside network namespace

ip netns exec <namespace_name> ip link  --> list network namespace inside the namespace

ip -n <namespace_name> list network namespace inside the namespace

ip netns exec <namespace_name> arp

ip netns exec <namespace_name> route


Create network interface between inside  name space

creating veth interface --> The VETH (virtual Ethernet) device is a local Ethernet tunnel. Devices are created in pairs, as shown in the diagram below.

Packets transmitted on one device in the pair are immediately received on the other device. When either device is down, the link state of the pair is down.

sudo ip link add veth-red type veth peer name veth-blue


# Stage 1

Disclaimer: The exec-timeout 0 0  removes the timeout function and is to prevent unnecessary lockouts, do not use in enterprise environments.

Layer 3 switch

```jsx
enable
conf ter
ip routing
hostname router-switch
vlan 10
name Engineering
vlan 20
name HR
vlan 30
name Sales
vlan 40
name Management

interface vlan 10
ip address 192.168.10.1 255.255.255.0
no shutdown

interface vlan 20
ip address 192.168.20.1 255.255.255.0
no shutdown

interface vlan 30
ip address 192.168.30.1 255.255.255.0
no shutdown

interface vlan 40
ip address 192.168.40.1 255.255.255.0
no shutdown
exit

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool vlan-10-pool
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
exit

ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool vlan-20-pool
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
exit

ip dhcp excluded-address 192.168.30.1 192.168.30.10
ip dhcp pool vlan-30-pool
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
exit

ip dhcp excluded-address 192.168.40.1 192.168.40.10
ip dhcp pool vlan-40-pool
network 192.168.40.0 255.255.255.0
default-router 192.168.40.1
exit

end
show run | section ip dhcp

conf ter
lldp run
line console 0
logging synch
exec-timeout 0 0 
exit
lldp run
end

```

- [Next Page](stage-2.md)
- [Readme](readme.md)
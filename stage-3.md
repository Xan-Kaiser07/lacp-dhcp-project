# Stage 3

Layer 3 switch

```jsx
show lldp neighbor

conf ter
int port-channel 1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
no shutdown
```

Note: The interfaces used to create the port number where gotten from LLDP 

```jsx
int range fa0/1-2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
channel-group 1 mode active
no shutdown
exit

int port-channel 2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
no shutdown

int range fa0/3-4
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
channel-group 2 mode active
no shutdown
end

```

switch 1

```jsx
conf ter
vlan 10 
name v1
vlan 20
name v2
vlan 30
name v3
vlan 40
name v4
end
show vlan brief

conf ter
int port-channel 1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
no shutdown

int range fa0/1-2
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
channel-group 1 mode active
no shutdown

int port-channel 3
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
no shutdown

int range fa0/6-7
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
channel-group 3 mode active
no shutdown
end

show etherchannel summary
show int trunk
show int port-channel 1

```

switch 2

```jsx
conf ter
vlan 10 
name v1
vlan 20
name v2
vlan 30
name v3
vlan 40
name v4

int port-channel 2
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
no shutdown

int range fa0/1-2
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
channel-group 2 mode active
no shutdown

int port-channel 3
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
no shutdown

int range fa0/6-7
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
channel-group 3 mode active
no shutdown
end

```

Verify changes per device

layer3 switch

```jsx
show etherchannel summary

show int port-channel 1

show int port-channel 2

```

switch 1

```jsx
show etherchannel summary

show int port-channel 1

show int port-channel 3
```

switch 2

```jsx
show etherchannel summary

show int port-channel 2

show int port-channel 3

```

- [Next Page](stage-4.md)
- [Previous Page](stage-2.md)
- [Readme](readme.md)
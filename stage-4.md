# Stage 4

Connecting to PC’s

switch 1

```jsx
conf ter
int range fa0/3-4
switchport mode access
switchport access vlan 10
spanning-tree portfast

int fa0/5
switchport mode access
switchport access vlan 20
spanning-tree portfast
end
show vlan brief
```

switch 2

```jsx
conf ter
int range fa0/3-4
switchport mode access
switchport access vlan 30
spanning-tree portfast

int fa0/5
switchport mode access
switchport access vlan 40
spanning-tree portfast
end
show vlan brief
```

- [Next Page](save-configurations.md)
- [Previous Page](stage-3.md)
- [Readme](readme.md)
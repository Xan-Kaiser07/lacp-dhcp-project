# Stage 2

Disclaimer: The exec-timeout 0 0  removes the timeout function and is to prevent unnecessary lockouts, do not use in enterprise environments.

switch 1

```jsx
en
conf ter
lldp run
hostname switch-1
line console 0
logging synch
exec-timeout 0 0 
lldp run
end
show lldp neighbor
```

switch 2

```jsx
en
conf ter
lldp run
hostname switch-2
line console 0
logging synch
exec-timeout 0 0
lldp run 
end
show lldp neighbor
```

Note: this is to figure out what interfaces are connected to the Layer 3 switch to help determine what ports for LACP

- [Next Page](stage-3.md)
- [Previous Page](stage-1.md)
- [Readme](readme.md)
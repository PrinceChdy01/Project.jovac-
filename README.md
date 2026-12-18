# Configuring RIP Protocol Between R1 and R2

## Project Overview

This project demonstrates the configuration of the Routing Information Protocol (RIP) between two routers, R1 and R2, using a network simulation environment.

RIP is a distance-vector dynamic routing protocol. It allows routers to exchange routing information automatically and select routes based on hop count.

## Group Details

**Group Number:** 12

## Team Members

1. Prashant Kumar
2. Prashant Pandey
3. Prashant Shukla
4. Prince

## Project Objectives

- Understand the working of the RIP routing protocol.
- Configure IP addresses on router interfaces.
- Enable RIP on R1 and R2.
- Advertise connected networks using RIP.
- Verify routing information exchanged between routers.
- Test connectivity between the networks.

## Tools and Technologies

- PNETLab / Network Simulator
- Router CLI
- IPv4 Addressing
- RIP (Routing Information Protocol)

## Network Topology

The project uses two routers:

```text
       Network 1                 Network 2
           |                         |
          R1 -------- Link -------- R2
```

*Add a screenshot of your actual PNETLab topology here.*

## RIP Configuration

The following are example Cisco IOS commands. Replace the network statements with the actual networks used in your lab.

### Router R1

```bash
enable
configure terminal
router rip
version 2
no auto-summary
network <R1-connected-network>
network <link-network>
end
write memory
```

### Router R2

```bash
enable
configure terminal
router rip
version 2
no auto-summary
network <R2-connected-network>
network <link-network>
end
write memory
```

## Verification Commands

Run these commands on both routers:

```bash
show ip interface brief
show ip protocols
show ip route
show ip route rip
ping <destination-ip>
```

- `show ip interface brief` checks interface IP addresses and status.
- `show ip protocols` displays the active routing protocol.
- `show ip route` displays the routing table.
- `show ip route rip` displays routes learned through RIP.
- `ping` tests network connectivity.

## Project Workflow

1. Create the network topology with R1 and R2.
2. Connect the routers.
3. Configure IP addresses on the router interfaces.
4. Enable RIP version 2 on both routers.
5. Advertise the connected networks.
6. Verify RIP routes in the routing table.
7. Test connectivity using ping.

## Project Demo

The demonstration video is available in this repository:

[View project.mp4](./project.mp4)

## GitHub Repository

[Group 12 – JOVAC Project](https://github.com/PrinceChdy01/Project.jovac-)

## Conclusion

This project demonstrates how RIP version 2 enables R1 and R2 to exchange routing information dynamically. It provides practical experience in configuring and verifying dynamic routing between routers.

---

**Group 12 | JOVAC Networking Project**

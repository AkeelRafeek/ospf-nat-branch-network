# OSPF & NAT Multi-Site Branch Network

Multi-site Cisco Packet Tracer lab featuring a full-mesh serial OSPF Area 0 WAN triangle (`HQ-R1`, `BranchA-R2`, `BranchB-R3`), default route propagation, and PAT (NAT overload) for internet access via `ISP-Router`.

![Network Topology](topology.png)

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `HQ-R1` | `GigabitEthernet0/0` | `10.1.0.1` | `255.255.255.0` | HQ LAN gateway (`nat inside`) |
| `HQ-R1` | `GigabitEthernet0/1` | `203.0.113.2` | `255.255.255.252` | ISP uplink (`nat outside`) |
| `HQ-R1` | `Serial0/0/0` | `172.16.12.1` | `255.255.255.252` | WAN to `BranchA-R2` (`nat inside`) |
| `HQ-R1` | `Serial0/0/1` | `172.16.13.1` | `255.255.255.252` | WAN to `BranchB-R3` (`nat inside`) |
| `BranchA-R2` | `GigabitEthernet0/0` | `10.2.0.1` | `255.255.255.0` | Branch A LAN gateway |
| `BranchA-R2` | `Serial0/0/0` | `172.16.12.2` | `255.255.255.252` | WAN to `HQ-R1` (DCE `2000000`) |
| `BranchA-R2` | `Serial0/0/1` | `172.16.23.1` | `255.255.255.252` | WAN to `BranchB-R3` (DCE `2000000`) |
| `BranchB-R3` | `GigabitEthernet0/0` | `10.3.0.1` | `255.255.255.0` | Branch B LAN gateway |
| `BranchB-R3` | `Serial0/0/0` | `172.16.13.2` | `255.255.255.252` | WAN to `HQ-R1` (DCE `2000000`) |
| `BranchB-R3` | `Serial0/0/1` | `172.16.23.2` | `255.255.255.252` | WAN to `BranchA-R2` |
| `ISP-Router` | `GigabitEthernet0/0` | `203.0.113.1` | `255.255.255.252` | Link to `HQ-R1` |
| `ISP-Router` | `GigabitEthernet0/1` | `8.8.8.1` | `255.255.255.0` | External server LAN gateway |
| `HQ - Server` | `FastEthernet0` | `10.1.0.10` | `255.255.255.0` | Default gateway `10.1.0.1` |
| `Branch A - PC` | `FastEthernet0` | `10.2.0.10` | `255.255.255.0` | Default gateway `10.2.0.1` |
| `Branch B - PC` | `FastEthernet0` | `10.3.0.10` | `255.255.255.0` | Default gateway `10.3.0.1` |
| `Internet-web-server` | `FastEthernet0` | `8.8.8.8` | `255.255.255.0` | Default gateway `8.8.8.1` |

## Routing & NAT Summary

* **OSPF Process `10` (Area `0`):** Configured on `HQ-R1` (`1.1.1.1`), `BranchA-R2` (`2.2.2.2`), and `BranchB-R3` (`3.3.3.3`) with `passive-interface GigabitEthernet0/0`.
* **Default Route Propagation:** `HQ-R1` routes `0.0.0.0/0` to `203.0.113.1` and advertises it to both branch routers with `default-information originate`.
* **PAT (NAT Overload):** `HQ-R1` translates `10.1.0.0/24`, `10.2.0.0/24`, and `10.3.0.0/24` (ACL `1`) to `GigabitEthernet0/1` (`203.0.113.2`).

## Files Included

* `ospf-nat-branch-network.pkt` — Saved Cisco Packet Tracer lab
* `topology.png` — Network topology diagram
* `configs/hq-r1-config.txt` — `HQ-R1` running configuration
* `configs/brancha-r2-config.txt` — `BranchA-R2` running configuration
* `configs/branchb-r3-config.txt` — `BranchB-R3` running configuration
* `configs/isp-router-config.txt` — `ISP-Router` running configuration

## Verification Commands

```text
show ip interface brief
show ip ospf neighbor
show ip route
show ip nat translations
```


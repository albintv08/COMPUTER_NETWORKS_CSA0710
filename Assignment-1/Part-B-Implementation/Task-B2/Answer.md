# Task B2 – Network Topology Implementation

## 1. Objective
To implement and investigate network topologies using Cisco Packet Tracer.

## 2. Model 1 – Star-Based Laboratory LAN

The designed network contains:
- One Cisco 2960 access switch.
- One Cisco 3560 multilayer distribution switch.
- Four PCs.
- One server.

Total devices: 7.

## 3. IP Addressing

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.10.13 | 255.255.255.0 | 192.168.10.1 |
| PC3 | 192.168.10.14 | 255.255.255.0 | 192.168.10.1 |
| Server0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |

## 4. Connectivity and Failure Investigation

- PC-to-server connectivity was successfully tested using ping.
- PC-to-PC connectivity was successfully tested.
- A Simple PDU test was successfully completed in Simulation mode.
- Disconnecting a host link isolated the connected PC while other PCs continued communicating.
- Disconnecting the access-to-distribution uplink interrupted communication with the server, while local communication between PCs continued.

## 5. Topology Comparison

| Feature | Star topology | Shared-segment topology |
|---|---|---|
| Central device | Switch | Hub |
| Fault isolation | Easier | More difficult |
| Performance | Dedicated switched links | Shared bandwidth |
| Scalability | Better | Limited |
| Collision handling | Separate switch ports | Shared collision domain |

The Hub-based alternative was not implemented in Packet Tracer.

## 6. Transmission Media Comparison

| Copper Ethernet | Optical Fibre |
|---|---|
| Suitable for desktop access | Suitable for campus backbone |
| Lower installation cost | Higher initial installation cost |
| Limited transmission distance | Supports longer distances |
| Susceptible to electromagnetic interference | Immune to electromagnetic interference |

A separate fibre-link experiment was not completed. These are theoretical comparisons, not measured simulator results.

## 7. Limitations

The second hierarchical campus model and Hub-based alternative were not completed. The fibre backbone comparison is theoretical. Packet Tracer results represent simulated behaviour and are not physical network measurements.

## 8. Conclusion

The star-based laboratory LAN demonstrated successful connectivity and the effect of host-link and uplink failures. A switched star topology offers easier fault isolation and better scalability than a shared hub segment. Optical fibre is recommended for inter-building backbone connections, while copper Ethernet is suitable for endpoint access.

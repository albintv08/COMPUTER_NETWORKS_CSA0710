@'
# Task B4 – Network Expansion and Design Validation

## 1. Objective
To evaluate the campus network design for future expansion, scalability, reliability and performance.

## 2. Campus Requirements

The proposed campus network must support:
- 600 wired desktop computers.
- 250 wireless devices during peak usage.
- Administration, Engineering, Library, Digital Learning Centre and two hostels.
- Future laboratory and building expansion.
- High-speed communication between the data centre and campus buildings.

## 3. Bandwidth Estimation

Assuming 3 Mbps per active system and 28 simultaneously active systems:

Required bandwidth = 28 × 3 Mbps = 84 Mbps.

At 70% maximum planned utilisation:

Minimum link capacity = 84 / 0.70 = 120 Mbps.

A 1 Gbps Ethernet connection is recommended for the access/distribution connection to provide capacity for additional traffic and future growth.

## 4. Proposed Network Architecture

A hierarchical star/tree architecture is recommended.

- Access layer: Connects desktop computers, printers and wireless access points.
- Distribution layer: Aggregates traffic from building access switches.
- Core layer: Provides high-speed communication between buildings and the data centre.
- Data centre: Hosts centralised services and applications.

## 5. Transmission Media

| Medium | Recommended use | Advantages |
|---|---|---|
| Cat6 copper Ethernet | Desktop-to-access-switch links | Affordable and easy to maintain |
| Optical fibre | Inter-building backbone | High bandwidth, long distance and immunity to electromagnetic interference |
| Wi-Fi | Mobile devices and wireless users | Mobility and flexible deployment |

Optical fibre is recommended for inter-building links, while copper Ethernet is suitable for individual desktop connections.

## 6. Reliability and Scalability

- Use managed switches and VLANs to separate departments.
- Provide redundant backbone paths where practical.
- Monitor network utilisation and errors.
- Use structured IP addressing and subnetting.
- Expand access switches and wireless access points according to demand.
- Apply appropriate network security and access controls.

## 7. Validation Summary

| Validation item | Status |
|---|---|
| Subnet calculations | Completed in A4 |
| Real Wi-Fi diagnostics | Completed in B1 and B3 |
| Star LAN connectivity | Tested in B2 Model 1 |
| Host-link failure | Tested in B2 Model 1 |
| Uplink failure | Tested in B2 Model 1 |
| Full campus tree simulation | Incomplete |
| Wired throughput measurement | Not available |

## 8. Conclusion

The proposed hierarchical campus architecture provides a scalable approach for connecting multiple buildings and supporting future expansion. Copper Ethernet is appropriate for endpoint access, while optical fibre is recommended for the campus backbone. VLANs, monitoring and redundant links can improve network management and reliability. Further testing is required to validate the complete campus topology under realistic traffic conditions.
'@ | Set-Content -Encoding UTF8 "Assignment-1/Part-B-Implementation/Task-B4/Answer.md"
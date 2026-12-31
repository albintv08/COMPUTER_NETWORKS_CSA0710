# Task A1 – Understand Network and Communication Requirements

## A1.1 Network Components and Communication

A computer network consists of end devices, intermediary devices, transmission media and network software.

- **End devices:** Desktop computers, laptops, printers, servers and IoT devices.
- **Intermediary devices:** Switches, routers and wireless access points.
- **Network interface card (NIC):** Connects a device to the network and provides its MAC address.
- **Transmission media:** Copper cables, fibre-optic cables and wireless signals.
- **Network software:** Operating systems, device drivers, protocols and network applications.

When a student requests a file from a campus server, the application sends a request through the network protocol layers. The NIC converts the data into network frames and transmits them through switches and routers. The server receives the request and sends the requested file back.

**Recommended laboratory equipment:** Managed Gigabit Ethernet switches, Cat6 cables and fibre-optic uplinks for connecting the laboratory to the campus backbone.

## A1.2 Types of Networks and Communication Links

| Network type | Description | Example |
|---|---|---|
| PAN | Personal Area Network | Bluetooth connection |
| LAN | Covers a limited area | Computer laboratory |
| MAN | Covers a city or metropolitan area | City-wide network |
| WAN | Covers large geographical areas | Internet |

**Communication links:**

- Point-to-point: A dedicated connection between two devices.
- Multipoint: Multiple devices share a communication link.

**Campus recommendations:**

- Computer laboratory: Wired Ethernet LAN.
- Library: Wired Ethernet and Wi-Fi.
- Hostels: Wireless access points connected through a wired campus backbone.

## A1.3 Bandwidth and Network Performance

Given:

- Number of laboratory systems = 40
- Active systems = 70%
- Bandwidth required per active system = 3 Mbps
- Maximum target utilisation = 70%

**Step 1: Calculate active systems**

Active systems = 40 × 70 / 100 = 28 systems.

**Step 2: Calculate total bandwidth requirement**

Required bandwidth = 28 × 3 = 84 Mbps.

**Step 3: Calculate minimum link capacity**

Minimum link capacity = 84 / 0.70 = 120 Mbps.

Therefore, a 100 Mbps link is insufficient because its recommended usable capacity at 70% utilisation is only 70 Mbps.

A 1 Gbps Ethernet connection is recommended to provide sufficient capacity and room for future growth.

**Hub versus switch:**

With a 100 Mbps hub shared equally by 28 active systems, the ideal bandwidth per system is:

100 / 28 = 3.57 Mbps.

A hub shares bandwidth among connected devices and creates a common collision domain. A switch provides dedicated port bandwidth and supports full-duplex communication, reducing collisions and improving performance. However, its uplink capacity must also be sufficient.

# Task A3 – Transmission Media, Ethernet and 5G

## A3.1 Types of Transmission Media

| Medium | Characteristics | Suitable application |
|---|---|---|
| UTP cable | Affordable and commonly used for Ethernet; standard Ethernet channel length is up to 100 metres. | Laboratory connections |
| Coaxial cable | Shielded cable with good resistance to interference. | Specialised and legacy RF applications |
| Fibre-optic cable | High bandwidth, long-distance transmission and immunity to electromagnetic interference. | Inter-building campus connections |
| Wireless | Provides mobility but can experience interference and signal loss. | Library and outdoor Wi-Fi |

**Campus recommendations:**

- Laboratory: Cat6 UTP cable for a 70-metre connection.
- Inter-building connection: Fibre-optic cable for a 500-metre connection.
- Outdoor events: Wireless access points for temporary connectivity.

## A3.2 Ethernet and MAC Addressing

A MAC address is a hardware-level address used to identify a network interface at the Data Link layer.

An Ethernet frame contains:

1. Preamble and Start Frame Delimiter.
2. Destination MAC address.
3. Source MAC address.
4. EtherType or Length field.
5. Payload and padding, when required.
6. Frame Check Sequence (FCS).

**Transmission time calculation:**

Given:

- Frame payload size = 1500 bytes
- Link speed = 1 Gbps

Transmission time = (1500 × 8) / 1,000,000,000

= 0.000012 seconds

= **12 microseconds**.

Actual application throughput can be lower because of Ethernet framing, inter-frame gaps, IP/TCP headers, acknowledgements, congestion and device limitations.

**Full-duplex communication:** Allows a device to transmit and receive simultaneously.

**Auto-negotiation:** Allows connected Ethernet devices to select a mutually supported speed and duplex setting.

## A3.3 Role of 5G in Campus Networking

5G supports three major service categories:

- **eMBB:** Enhanced Mobile Broadband for high-speed data access.
- **URLLC:** Ultra-Reliable Low-Latency Communication for time-sensitive applications.
- **mMTC:** Massive Machine-Type Communications for connecting large numbers of IoT devices.

**Possible campus applications:**

- High-speed mobile Internet for students.
- Smart security and environmental monitoring.
- Connected sensors and IoT applications.
- Low-latency communication for selected research applications.

**5G versus Wi-Fi:** 5G uses cellular mobile network infrastructure, while Wi-Fi provides local wireless networking through access points. Both can provide wireless Internet access.

**Fibre versus 5G for a 500-metre campus connection:**

| Fibre | 5G |
|---|---|
| Provides predictable high-capacity connectivity. | Provides wireless connectivity and mobility. |
| Not affected by electromagnetic interference. | Performance depends on coverage and radio conditions. |
| Requires cable installation. | Can be deployed without a physical inter-building cable. |
| Suitable as the primary campus backbone. | Useful as a complementary connection or backup where coverage is available. |

**Recommendation:** Use fibre as the primary inter-building connection and 5G as a complementary technology for mobile applications and backup connectivity.

# Task A2 – Network Models, Topologies and Standards

## A2.1 Network Topologies

| Topology | Description | Advantages and limitations |
|---|---|---|
| Bus | All devices share one backbone cable. | Simple, but backbone failure affects the entire network. |
| Star | All devices connect to a central switch. | Easy to manage; central switch failure affects connected devices. |
| Ring | Devices connect in a circular arrangement. | Organised data flow, but a link failure can disrupt a basic ring. |
| Mesh | Devices have multiple interconnected paths. | Highly reliable, but expensive and complex. |
| Tree | Multiple star networks are connected hierarchically. | Scalable, but backbone or aggregation failures can affect branches. |

**Recommended campus topology:** A hierarchical tree topology with star connections at the access layer and redundant fibre links between buildings.

## A2.2 OSI Model and Encapsulation

The OSI model contains seven layers:

| Layer | Function | Example |
|---|---|---|
| 7. Application | Provides network services to applications. | HTTP, FTP |
| 6. Presentation | Handles data formatting, encryption and compression. | Data encryption |
| 5. Session | Establishes and manages communication sessions. | Session management |
| 4. Transport | Provides end-to-end data delivery. | TCP, UDP |
| 3. Network | Handles logical addressing and routing. | IP |
| 2. Data Link | Handles frames and MAC addressing. | Ethernet |
| 1. Physical | Transmits raw bits through the medium. | Cables, radio signals |

**Encapsulation:** When data is sent, each network layer adds its own control information, such as headers, to prepare it for transmission.

**Decapsulation:** At the receiving device, these headers are processed and removed layer by layer to recover the original data.

Ethernet framing takes place at the Data Link layer, while physical signalling takes place at the Physical layer.

## A2.3 Protocols, Standards and TCP/IP Model

A protocol is a set of rules that controls communication between devices. A standard is an agreed specification that helps different manufacturers develop compatible products.

**Important organisations:**

- **ISO:** Develops international standards, including the OSI reference model.
- **IEEE:** Develops networking standards such as Ethernet (802.3) and Wi-Fi (802.11).
- **IETF:** Develops Internet standards, including IP and TCP, through RFC documents.

**OSI and TCP/IP comparison:**

| OSI model | TCP/IP model |
|---|---|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |

The OSI model has seven layers, while the TCP/IP model commonly has four layers.

**Importance of interoperability:** Standards allow devices from different manufacturers to communicate correctly.

**TCP/IP troubleshooting examples:**

1. Physical cable disconnection: Check the network interface and cable.
2. Incorrect IP address or gateway: Check IP configuration and routing.
3. DNS or application failure: Check name resolution and the application service.

The OSI model provides more detailed layers for identifying the source of network problems.

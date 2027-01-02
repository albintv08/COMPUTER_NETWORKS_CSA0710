# Task A5 – Network Design Comparison and Recommendations

## A5.1 Comparison of 1-Gbps Copper and 10-Gbps Fibre

The campus requires a reliable connection over a distance of 500 metres between buildings.

| Feature | 1-Gbps Copper Ethernet | 10-Gbps Fibre Ethernet |
|---|---|---|
| Speed | 1 Gbps | 10 Gbps |
| Typical maximum channel distance | 100 metres for 1000BASE-T | Depends on fibre type and optical standard |
| EMI interference | More susceptible | Immune to electromagnetic interference |
| Installation | Generally simpler and cheaper | Requires fibre installation and optical equipment |
| Upgrade potential | Limited compared with 10-Gbps fibre | Supports higher-capacity backbone links |
| Best use | Desktop and access connections | Inter-building backbone connections |

A standard 1000BASE-T copper Ethernet connection supports a maximum channel length of 100 metres. Therefore, a single copper Ethernet cable is not suitable for the required 500-metre connection.

A suitable 10-Gbps fibre link can cover 500 metres if the selected fibre type, optical transceivers, wavelength and Ethernet standard support that distance.

## A5.2 Compatibility Checks Before Installation

The network team should verify:

1. **PHY standard:** Confirm that both switches support the selected Ethernet physical-layer standard.
2. **Fibre type:** Select suitable multimode or single-mode fibre based on the required distance and transceiver specification.
3. **Transceivers:** Ensure that both ends use compatible optical modules, speeds and wavelengths.
4. **Connectors:** Check connector type, polarity and cable termination.
5. **Optical power budget:** Verify that fibre attenuation and connector losses remain within the transceiver's supported limits.
6. **Switch ports:** Confirm that the switches have compatible fibre ports or supported modules.

The installed link should be tested and certified before being used for campus traffic.

## A5.3 Recommended Campus Network Design

A hierarchical switched-star topology is recommended.

- **Core layer:** High-capacity Layer 3 switches connect the campus buildings.
- **Distribution layer:** Managed switches aggregate traffic from each building.
- **Access layer:** Cat6 or Cat6A copper Ethernet connects desktops, printers and other wired devices.
- **Fibre backbone:** Fibre connects the administration block, engineering block, library, digital-learning centre and hostels.
- **Wireless network:** Managed Wi-Fi access points provide wireless access, with suitable channel planning and capacity.
- **5G connectivity:** 5G can support mobile applications and provide complementary connectivity where appropriate.

Fibre should be used for the 500-metre inter-building backbone, while copper should be used for shorter connections to end devices.

## A5.4 Wireless Bridge Alternative

A wireless bridge could be considered where laying fibre is difficult. However, the campus must check line of sight, Fresnel-zone clearance, signal strength, interference, throughput, latency, weather effects and security. A backup connection is also recommended for important links.

## A5.5 Three Priority Improvements

| Priority | Improvement | Reason |
|---|---|---|
| 1 | Install a fibre backbone between buildings | Supports long-distance, high-speed and reliable communication |
| 2 | Upgrade access switches and Wi-Fi infrastructure | Reduces congestion and improves wired and wireless performance |
| 3 | Introduce network monitoring and redundant links | Helps identify failures and improves availability |

## Conclusion

A 10-Gbps fibre backbone is the preferred solution for the 500-metre campus connection, provided the selected optical equipment supports the required distance. Copper Ethernet remains suitable for shorter access connections. A hierarchical switched-star design with managed Wi-Fi, network monitoring and suitable redundancy provides a scalable solution for future campus expansion.
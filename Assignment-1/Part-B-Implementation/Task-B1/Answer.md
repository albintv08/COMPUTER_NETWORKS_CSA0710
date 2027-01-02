# Task B1 – Network Diagnostic and Performance Testing

## 1. Objective

To examine network configuration, connectivity, DNS resolution, routing and basic network performance using Windows networking commands.

## 2. System and Network Configuration

The tests were performed on a Windows computer using a Realtek 8922AE-VP WiFi 7 wireless network adapter.

| Parameter | Observed value |
|---|---|
| Connection type | Wi-Fi |
| IPv4 address | 192.168.29.177 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.29.1 |
| DNS server | 192.168.29.1 |
| DHCP | Enabled |

## 3. Connectivity Testing

The `ping` command was used to test communication with the local gateway and an external internet destination.

| Destination | Packets sent | Packets received | Packet loss | Average response |
|---|---:|---:|---:|---:|
| 192.168.29.1 | 10 | 10 | 0% | 2 ms |
| 8.8.8.8 | 10 | 10 | 0% | 9 ms |

Both tests completed successfully without packet loss.

## 4. Route Analysis

The `tracert 8.8.8.8` command was used to examine the route to Google's public DNS server.

The destination was reached successfully in 13 hops. Two intermediate hops did not respond to the probes. Since later hops responded and the destination was reached, these timeouts do not indicate complete connectivity failure.

## 5. DNS Testing

The `nslookup google.com` command successfully resolved the domain name into IPv4 and IPv6 addresses.

This confirms that DNS name resolution was functioning during the test.

## 6. Path Performance Analysis

The `pathping` command was used to examine the route and packet-loss statistics. The local gateway showed 0% packet loss. Some intermediate devices did not respond to the probes, so their displayed results should not be interpreted as confirmed end-to-end packet loss.

## 7. Wi-Fi Performance Investigation

The Wi-Fi connection was examined using `netsh wlan show interfaces`.

| Parameter | Observed Value |
|---|---|
| Frequency Band | 5 GHz |
| Channel | 149 |
| Wi-Fi Standard | 802.11ac |
| Signal Strength | 99% |
| Receive Rate | 866.7 Mbps |
| Transmit Rate | 866.7 Mbps |
| Security | WPA2-Personal |

The connection showed strong signal strength and a high negotiated link rate. However, the link rate does not represent actual internet throughput.

## 8. Tools Used

The following tools were used:

- `ipconfig /all` – Network configuration.
- `Get-NetAdapter` – Adapter status and link details.
- `ping` – Connectivity and round-trip time.
- `tracert` – Route discovery.
- `nslookup` – DNS resolution.
- `pathping` – Route and packet-loss diagnostics.

The utility was not installed, so a controlled throughput measurement was not performed.

## 9. Limitations

The tool was not installed on the system. Therefore, a controlled throughput test could not be performed. The Wi-Fi link rate and ping results provide useful network information but cannot replace an actual throughput measurement.

## 10. Conclusion

The computer had a functioning Wi-Fi connection during the tests. The local gateway and external internet destination both responded successfully with 0% packet loss. DNS resolution also worked, and the route to the external destination was completed. These observations indicate stable connectivity during the test period. A separate throughput test would be required to measure actual bandwidth.



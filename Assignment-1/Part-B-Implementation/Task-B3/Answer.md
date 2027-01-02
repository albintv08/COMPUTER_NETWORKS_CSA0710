@'
# Task B3 – Network Performance Investigation

## 1. Objective
To investigate network performance using available Wi-Fi diagnostics and compare wireless access with wired Ethernet.

## 2. System and Wi-Fi Configuration

| Parameter | Observed value |
|---|---|
| Adapter | Realtek 8922AE-VP Wi-Fi 7 PCI-E NIC |
| Frequency band | 5 GHz |
| Channel | 149 |
| Radio type | IEEE 802.11ac |
| Receive rate | 866.7 Mbps |
| Transmit rate | 866.7 Mbps |
| Signal strength | 83% |
| Security | WPA2-Personal |

## 3. Connectivity and Delay Results

| Test | Result |
|---|---|
| Default gateway ping | 10 packets, 0% loss, 2 ms average |
| Internet IP ping (8.8.8.8) | 10 packets, 0% loss, 9 ms average |
| DNS lookup | Successful |
| Traceroute | Destination reached in 13 hops |
| Pathping to gateway | 0% packet loss |

## 4. Wired and Wireless Comparison

| Parameter | Wired Ethernet | Wi-Fi |
|---|---|---|
| Medium | Copper cable | Radio waves |
| Mobility | Limited | High |
| Interference | Generally low | Can be affected by obstacles and other devices |
| Stability | Generally more consistent | Depends on signal and congestion |
| Deployment | Requires cabling | Easier to deploy |
| Security | Physical access and network controls | Wireless authentication and encryption |

A wired Ethernet adapter was not available as an active interface during this investigation. Therefore, wired performance values were not experimentally measured.

## 5. Performance Interpretation

The Wi-Fi connection used the 5 GHz band and showed 83% signal strength. The negotiated receive and transmit rates were 866.7 Mbps. These are link rates and do not represent measured application throughput.

The gateway and internet ping tests showed no packet loss in the recorded samples. The average response times were 2 ms and 9 ms respectively.

## 6. Limitations

- No active wired Ethernet adapter was available.
- iperf3 was unavailable, so controlled throughput measurement could not be performed.
- The tests represent the available network conditions at the time of testing.
- Negotiated Wi-Fi rates must not be treated as actual data throughput.

## 7. Conclusion

The available tests demonstrate successful Wi-Fi connectivity with low recorded latency and no packet loss in the tested samples. Wired Ethernet is generally preferable for fixed campus devices requiring predictable performance, while Wi-Fi provides mobility and convenient access. A controlled wired-versus-wireless throughput experiment remains future work.
'@ | Set-Content -Encoding UTF8 "Assignment-1/Part-B-Implementation/Task-B3/Answer.md"
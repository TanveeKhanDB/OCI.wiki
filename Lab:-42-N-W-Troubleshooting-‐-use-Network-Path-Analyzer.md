# Network Path Analyzer:

**It's an OCI-native diagnostic tool that simulates and validates the network path between a source and a destination — without sending any actual traffic. It checks every hop: routing tables, security lists, NSGs, gateways, and peering connections, and tells you exactly where traffic is allowed, blocked, or misconfigured.**

**A free, simulation-based diagnostic tool inside OCI Console that traces the logical path between a source and destination, inspecting every routing and security policy along the way — without sending any real traffic.**


Think of it as a "virtual traceroute with policy intelligence" — it doesn't just tell you the path, it tells you why traffic fails at each layer.
Key uses: connectivity troubleshooting between subnets, validating firewall rules before deployment, checking DRG/VPN/FastConnect paths, auditing security list gaps.

**Benefits:**

1. No actual traffic needed — purely simulated, zero risk

1. Pinpoints the exact hop and rule causing a block
1. Works across VCNs, peerings, DRG, and on-prem paths
1. Free, native tool — no agent or third-party needed
1. Saves hours vs manual rule-by-rule audit

**Imp point:**
* It is GUI version of Telenet.
* We not need to provide the port from source its manage by OS while its needed at destination side.


***
Where to find it: **OCI Console → Networking → Network Command Center → Network Path Analyzer**

<img width="735" height="301" alt="image" src="https://github.com/user-attachments/assets/1fba3319-9410-4ead-afd0-d48bb0c4b912" />

<img width="1751" height="807" alt="image" src="https://github.com/user-attachments/assets/24adc9b5-e755-4db2-8987-56dcf532352b" />

<img width="1499" height="637" alt="image" src="https://github.com/user-attachments/assets/9f0abe09-2269-46ff-8238-bf6a86943894" />

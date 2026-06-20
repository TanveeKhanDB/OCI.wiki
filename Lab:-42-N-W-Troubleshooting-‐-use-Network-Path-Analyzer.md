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

<img width="735" height="301" alt="image" src="https://github.com/user-attachments/assets/1fba3319-9410-4ead-afd0-d48bb0c4b912" />


***
# Steps to create Network Path Analyzer  in OCI 

 **OCI Console → Networking → Network Command Center → Network Path Analyzer**


**Server Details:**


<img width="502" height="142" alt="image" src="https://github.com/user-attachments/assets/df2dc6c9-2aa6-46cb-8b42-04705fc924fc" />

<img width="1003" height="437" alt="image" src="https://github.com/user-attachments/assets/5019d95c-e199-45fe-a71d-f5d2823ce234" />


`Note: We can see telnet is working fine between Jump Server from Public subnet and App Server from Private Subnet.`



<img width="1751" height="807" alt="image" src="https://github.com/user-attachments/assets/24adc9b5-e755-4db2-8987-56dcf532352b" />

<img width="1499" height="637" alt="image" src="https://github.com/user-attachments/assets/9f0abe09-2269-46ff-8238-bf6a86943894" />

<img width="1162" height="747" alt="image" src="https://github.com/user-attachments/assets/f1b1bfaf-d22d-46eb-8a96-f307204db6ef" />
<img width="1303" height="615" alt="image" src="https://github.com/user-attachments/assets/57499f45-d43b-451b-a170-4eb2693a7d3d" />
<img width="1826" height="740" alt="image" src="https://github.com/user-attachments/assets/152d9d08-6ce1-48ee-b510-15c18d9148fa" />
<img width="1816" height="807" alt="image" src="https://github.com/user-attachments/assets/2bd9bc45-6ecc-4fc2-98fe-8cf64cc847b0" />

**Getting Error:**
<img width="1082" height="300" alt="image" src="https://github.com/user-attachments/assets/fefb3b99-291c-4da3-9107-35da5d3b5c9a" />


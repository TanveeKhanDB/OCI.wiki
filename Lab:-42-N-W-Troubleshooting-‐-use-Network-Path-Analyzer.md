# Network Path Analyzer:

**It's an OCI-native diagnostic tool that simulates and validates the network path between a source and a destination — without sending any actual traffic. It checks every hop: routing tables, security lists, NSGs, gateways, and peering connections, and tells you exactly where traffic is allowed, blocked, or misconfigured.**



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


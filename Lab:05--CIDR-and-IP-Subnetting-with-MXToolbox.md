# CIDR 
**CIDR (Classless Inter-Domain Routing) is a modern way of assigning IP addresses using flexible network prefixes instead of fixed classes.
CIDR allows any size of network, not restricted to fixed blocks.**

**Formate**:IP_Address / Prefix

**Example**: 192.168.1.0/24
/24 → first 24 bits = network ID
Remaining bits → hosts ID


**Calculation:**

`Block=Net ID + Host ID`

Hosts  = 2^(32 - prefix/Net )

For 192.168.1.0/24 → Hosts  = 2^(32−24) = 256 IPs

For 10.0.0.0/26 → Hosts = 2^(32−26) = 64 IPs

**Additional Info:**

Smaller number after / → bigger network
Bigger number after / → smaller network

👉 Example:

/16 → large network

/24 → medium

/30 → very small

<img width="797" height="518" alt="image" src="https://github.com/user-attachments/assets/e049ef8d-e19c-4da2-8bdd-b2a80e2ee9ee" />

***
# IP Subnetting

***



***


**🧾 Final One-Line Summary**

👉 `CIDR defines IP range`

` Subnetting splits that range into smaller networks`

` MXToolbox helps you check and validate them`
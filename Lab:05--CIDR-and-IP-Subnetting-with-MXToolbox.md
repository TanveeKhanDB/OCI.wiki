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


***
# IP Subnetting

**IP Subnetting is the process of dividing a large network into smaller, manageable networks (subnets).**

Below are the benifits:

*  Improve security
*  Better performance
*  Easy management
*  Efficient IP usage

**Step 1: Start with a Network**

192.168.1.0/24
Total IPs = 256
Usable IPs = 254

**Step 2: Need 2 Subnets**

We borrow 1 bit from host part:

192.168.1.0/25
192.168.1.128/25

**Step 3: Result**


<img width="807" height="192" alt="image" src="https://github.com/user-attachments/assets/ab709f20-58cb-4591-ac5e-ed8de4c97b85" />


**Example: 02**

<img width="1118" height="460" alt="image" src="https://github.com/user-attachments/assets/266667e4-2eac-46cf-9147-5dcd6d6de3cb" />

**Example: 03**

<img width="797" height="518" alt="image" src="https://github.com/user-attachments/assets/e049ef8d-e19c-4da2-8bdd-b2a80e2ee9ee" />


***



***


**🧾 Final One-Line Summary**

👉 `CIDR defines IP range`

` Subnetting splits that range into smaller networks`

` MXToolbox helps you check and validate them`
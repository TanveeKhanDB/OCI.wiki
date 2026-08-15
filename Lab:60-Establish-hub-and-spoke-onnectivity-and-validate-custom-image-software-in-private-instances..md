# What is Hub and Spoke Architecture:


## Dynamic Routing Gateway (DRG): 
It is OCI's central router that connects your cloud network to the outside world — on-premises data centers, other VCNs, or other cloud regions — and dynamically learns and exchanges routes between them (that's the "dynamic" part, using BGP under the hood, instead of you hand-maintaining static routes).

## Attachment:

It is simply the act of linking a VCN (or on-premises connection) to the DRG so traffic can flow through it. Think of the DRG as an airport hub, and each attachment as a gate connecting one terminal (VCN) to that hub.

<img width="912" height="467" alt="image" src="https://github.com/user-attachments/assets/e07a89d2-2a96-49b7-aba9-c3e6e5ceba78" />


## Working flow:

* You create a DRG as a standalone object — it doesn't belong to any single VCN.

* You attach VCN(s) to it — this creates a "DRG attachment," which is what actually lets traffic move between the VCN and the DRG.

* You attach the outside connection — either an IPSec VPN or FastConnect (dedicated private connectivity) for on-premises, or another VCN for hub-and-spoke routing.

* You update route tables in each attached VCN's subnet, pointing relevant traffic (e.g., your on-prem CIDR range) toward the DRG.

* Once attached and routed, the DRG handles moving packets between all connected networks — on-prem ↔ VCN, or VCN ↔ VCN — without you manually managing every path.
<img width="266" height="550" alt="image" src="https://github.com/user-attachments/assets/3a369ac0-930e-4a28-966e-256dbd1fb143" />

**Using custom image while creating Spoke instance.**
<img width="1847" height="707" alt="image" src="https://github.com/user-attachments/assets/6fcb4936-aa90-4855-9a6e-869779d98d91" />


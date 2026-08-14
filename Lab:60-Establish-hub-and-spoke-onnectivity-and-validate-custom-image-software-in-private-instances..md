# What is Hub and Spoke Architecture:


## Dynamic Routing Gateway (DRG): 
It is OCI's central router that connects your cloud network to the outside world — on-premises data centers, other VCNs, or other cloud regions — and dynamically learns and exchanges routes between them (that's the "dynamic" part, using BGP under the hood, instead of you hand-maintaining static routes).

## Attachment:

It is simply the act of linking a VCN (or on-premises connection) to the DRG so traffic can flow through it. Think of the DRG as an airport hub, and each attachment as a gate connecting one terminal (VCN) to that hub.
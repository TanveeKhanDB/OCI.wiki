# Requirement:

**In this lab, we will create one Bastion Server in the public subnet of the Hub VCN and establish secure connectivity to an Application Server in the private subnet of the Spoke VCN using a Dynamic Routing Gateway (DRG).**

# Planning and execution:
<img width="1536" height="1024" alt="Hub N Spoke by DRG" src="https://github.com/user-attachments/assets/88b3e4ad-8268-4fb8-a840-e0c1740f8902" />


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





## Validation:
 

<img width="1837" height="622" alt="image" src="https://github.com/user-attachments/assets/0b7343bd-7f66-493b-a0fd-7c16d29b4fd8" />

### Step:1 Login to Bastioan_Instance.
<img width="727" height="170" alt="image" src="https://github.com/user-attachments/assets/0e329cc8-b1d4-4e69-b57d-a33c597077d4" />

### Step:2 Ping to Meesho_spoke_instance via Bastioan_Instance
<img width="632" height="227" alt="image" src="https://github.com/user-attachments/assets/7cd8ee99-a584-47fc-8767-8746d67b2242" />


### Step:3 Adding .ppk key under key section in Bastioan_Instance


<img width="502" height="22" alt="image" src="https://github.com/user-attachments/assets/526e175f-2a99-4d3c-b1b5-86060c8bdf33" />
`

<img width="682" height="546" alt="image" src="https://github.com/user-attachments/assets/6662530c-ddc7-4a3b-bb24-9807bd42c389" />


### Step:4 Providing read and write access to the key
<img width="535" height="20" alt="image" src="https://github.com/user-attachments/assets/80fd0ffb-97e3-4cb8-b29a-d326ed4ae5b0" />


### Step:5 Login to Meesho_spoke_instance via Bastioan_Instance followed by ssh key.
<img width="645" height="40" alt="image" src="https://github.com/user-attachments/assets/062fd8e7-9898-4da6-a235-332456360d18" />


### Step:6 Checking the hardening software which is used to create Meesho_spoke_instance.
<img width="1847" height="707" alt="image" src="https://github.com/user-attachments/assets/6fcb4936-aa90-4855-9a6e-869779d98d91" />
<img width="847" height="127" alt="image" src="https://github.com/user-attachments/assets/bf0436ed-b555-4d3d-bce1-7d61841dbc0e" />









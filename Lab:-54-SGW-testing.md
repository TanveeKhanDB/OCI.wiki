# SGW testing

## Definition

**A Service Gateway is a virtual router in a VCN that gives private access to supported Oracle services, such as Object Storage and Oracle Services Network, without going over the internet. Traffic stays on the Oracle network fabric, so resources don’t need a public IP, an Internet Gateway, or a NAT Gateway.**

<img width="697" height="257" alt="image" src="https://github.com/user-attachments/assets/9ced65bf-7e64-432e-9663-f7a305b67b5a" />


## How it’s used

1. Create a Service Gateway in the VCN and choose a service CIDR label (either “All <region> Services in Oracle Services Network” or “OCI <region> Object Storage”).
1. Add a route rule in the subnet’s route table: destination = the service CIDR label, target = the Service Gateway.
1. Make sure security lists or NSGs allow the traffic (egress rule to the service CIDR).

## Benefits

1. Private, secure connectivity to Oracle services, with no internet exposure
1. No public IPs needed on instances, which reduces the attack surface
1. No charge for the Service Gateway itself
1. Works from on-premises too, via FastConnect or Site-to-Site VPN with a DRG, using private peering
1. Simple setup with a single route rule

## Limitations

* Only reaches Oracle services in the same region as the VCN
* One Service Gateway per VCN per service CIDR label; you can’t create multiple gateways for the same label in a VCN
* Doesn’t provide access to non-Oracle or general internet destinations
* Only supports specific Oracle services, not every OCI service
* A route rule can use only one service CIDR label as its destination
* Traffic from on-premises to the Service Gateway must come through a DRG and requires the right route tables

* Limits and supported services can change, so check the OCI documentation for current details.



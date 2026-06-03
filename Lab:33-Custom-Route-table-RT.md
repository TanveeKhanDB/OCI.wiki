# What is Route table (RT)

**Route table is a collection of routing rules that determines where network traffic should be directed in a cloud or network environment. Mainly It decides the path for incoming/outgoing traffic.**

**Usage of Route Table**

* Connect internet
*  Connect private networks
* Send traffic to firewall/NAT gateway
*  Control network path

**Real-World Example** — Home Delivery

`Your house = Server`

`Roads = Network`

`Google Maps = Route Table`


When delivery boy wants to reach your home:

**Route table tells:**

`“Take Highway → Main Road → Street”`

**Without route table:**

`❌ Traffic gets lost`


Subnet → Route Table → Gateway → Internet


# Type of Routing table:

**In OCI, there are mainly two types:**

`Default Route Table`

`Custom Route Table`



# 1. Default Route Table

**When you create a VCN (Virtual Cloud Network), OCI automatically creates a default route table.**

It contains basic routing rules.

Features

* Automatically created by OCI
* Common/shared routing
* Easy for beginners
* Used by default subnets

**Example**

`0.0.0.0/0 → Internet Gateway`


# 2. Custom Route Table

**A route table manually created by the user for specific routing needs.**

Features

* User-defined routes
* Better traffic control
* More secure
* Different rules for different subnets

Example

10.0.0.0/16 → DRG
0.0.0.0/0 → NAT Gateway


**Overall Comparison:**

<img width="962" height="547" alt="image" src="https://github.com/user-attachments/assets/30447907-9e99-4643-8585-6428e1d06eac" />

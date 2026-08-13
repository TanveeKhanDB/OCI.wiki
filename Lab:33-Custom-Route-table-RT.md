# What is Route table (RT)

**A Route Table is a collection of routing rules that determines where network traffic should be forwarded based on its destination. It mainly controls the path for outgoing traffic from a subnet to destinations such as other VCNs, the Internet, on-premises networks, or OCI services..**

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



***

# Steps to create custom route table RT in OCI:

<img width="1281" height="467" alt="image" src="https://github.com/user-attachments/assets/38a7bd2e-1dd9-4908-b384-125f6e942ea3" />


<img width="1881" height="407" alt="image" src="https://github.com/user-attachments/assets/6dae62bd-0765-4abc-a9ac-308b052342fc" />
<img width="1889" height="835" alt="image" src="https://github.com/user-attachments/assets/471a885a-f616-4ed7-bcdc-af5d8d5743b8" />
<img width="1861" height="540" alt="image" src="https://github.com/user-attachments/assets/a60ec5b8-b914-434b-a302-ce91557d4a73" />

<img width="1387" height="588" alt="image" src="https://github.com/user-attachments/assets/e584b262-ee9f-43da-b454-aad8b26666ec" />
<img width="1892" height="817" alt="image" src="https://github.com/user-attachments/assets/cbefb5db-9152-49a5-b520-b4da5817431e" />
<img width="1343" height="523" alt="image" src="https://github.com/user-attachments/assets/b62c8044-6ac5-45f3-b252-f8eef2e7958f" />



`Assinging:`


<img width="1871" height="685" alt="image" src="https://github.com/user-attachments/assets/f105c95e-18c5-40bf-8b2d-35c72e9adcb1" />
<img width="1657" height="810" alt="image" src="https://github.com/user-attachments/assets/f8901653-8107-4e87-bc61-57d93b2df3c6" />
<img width="1193" height="641" alt="image" src="https://github.com/user-attachments/assets/d9a400cc-2c21-4780-88a7-fe7c77d8eb24" />
<img width="1396" height="846" alt="image" src="https://github.com/user-attachments/assets/2f5ca515-1236-405d-ae29-47e2a413992e" />


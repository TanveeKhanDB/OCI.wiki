# Step by step procedure to troubleshoot the Point to point connectivity

**Scenario where client want is unable to send anything from his Instace.**


In that case will check below mentioned steps one by one and troubleshoot if any issue exits.

1. Will check is there any planned outage from Oracle side or not if yes will ask client to wait for sometime.
1. Will check RT
1. Will check SL
1. Will check Firewall

***

**What is a Route Table?**

A Route Table is a set of rules (routes) that determine where network traffic should be directed based on the destination IP address.

`Key Characteristics`

* Operates at: Subnet level
* Based on: Destination IP CIDR and priority
* Routes to: Internet Gateway, NAT Gateway, VPN, DRG, etc.
* Longest prefix match: Most specific route is used
* Default route: 0.0.0.0/0 (catch-all)


<img width="741" height="445" alt="image" src="https://github.com/user-attachments/assets/b3110b48-0881-470a-a8f2-2a8d3dc203f2" />

<img width="505" height="267" alt="image" src="https://github.com/user-attachments/assets/83c59d43-6c5f-45e7-aa56-eb705604d7a3" />



**What is a Security List?**
A Security List is a stateful firewall at the subnet/instance level that controls inbound (INGRESS) and outbound (EGRESS) traffic using rules.

**Key Characteristics**
* Stateful: If you allow outbound traffic, response inbound traffic is automatically allowed
* Operates at: Subnet or instance level
* Rules based on: Protocol, port, source/destination IP/CIDR
* Default behavior: Deny all (unless rule allows)


<img width="720" height="417" alt="image" src="https://github.com/user-attachments/assets/ceba2e98-b867-40f0-8c3c-274c69f12e93" />



<img width="467" height="235" alt="image" src="https://github.com/user-attachments/assets/249164b1-89a4-47b8-8b16-f47a14e51b85" />

***





***


**What is a Firewall?**
A host-level firewall is software-based traffic control running on the instance OS (separate from Security Lists). It provides an additional layer of security beyond Security Lists.

`Key Characteristics`

* Operates at: Operating System/Host level
* Tools: iptables (Linux), Windows Firewall (Windows)
* Operates after: Security Lists and Route Tables
* Can be: More granular than Security Lists
* Performance: Slightly higher latency than Security List

**Step-by-Step Firewall Configuration (Linux)**

**# Check if firewall is running**

`sudo systemctl status firewalld`

OR

`sudo systemctl status ufw`


**# Check iptables rules**

`sudo iptables -L -n`

**# Check ufw status**

`sudo ufw status`

***
<img width="950" height="617" alt="image" src="https://github.com/user-attachments/assets/dae9dc41-876e-45ec-91db-eb30080da5d4" />



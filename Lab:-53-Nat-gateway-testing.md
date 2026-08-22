# Requierment:
**In this lab will show how the private instance under spoke will be able to dowanload requiered softwares from internet without exposing his identity public**

# Planning:
<img width="1536" height="1024" alt="ChatGPT Image Aug 20, 2026, 12_52_55 PM" src="https://github.com/user-attachments/assets/3e488d71-66a8-403b-9580-95112e35da66" />

# What is NAT Gateway:

* In OCI, a NAT (Network Address Translation) Gateway allows resources in a private subnet to initiate connections to the Internet while keeping their private IP addresses hidden from the Internet.

* “A NAT Gateway in OCI provides outbound Internet connectivity to resources in private subnets without assigning public IP addresses to those resources. The private subnet route table sends 0.0.0.0/0 traffic to the NAT Gateway, which performs source NAT using its public IP before sending traffic to the Internet.

<img width="392" height="821" alt="image" src="https://github.com/user-attachments/assets/faa2d229-2445-41e1-a6db-bd1795a51949" />

## The most important part: Route Table

**`Destination CIDR: 0.0.0.0/0`**

**`Target: NAT Gateway`**


***
# Steps by step process to Create NAT gateways and downaload the telenet and http in private instance inside Meesho_pvt_instance in Spoke by OCI Console:

### Private instance:
<img width="757" height="197" alt="image" src="https://github.com/user-attachments/assets/fb165b46-2265-4c0f-a4d8-f323213c998e" />

### Public instance:
<img width="726" height="202" alt="image" src="https://github.com/user-attachments/assets/858fca4b-6974-46c5-a09f-f3c265862cc0" />

###  1. Step : Login vai putty to public instance Hub_public_instance:

### 2. Step : Ping Meesho_pvt_instance to validate DRG connectivity:
<img width="966" height="272" alt="image" src="https://github.com/user-attachments/assets/47b9e175-fd28-4f7f-80f2-af2faa418df1" />

### 3. Step: Assinging the private key(.ppk) to Hub_public_instance followed by read write permission:
```
vi ~/.ssh/key.pem
```

```
chmod 600 ~/.ssh/key.pem
```


<img width="756" height="26" alt="image" src="https://github.com/user-attachments/assets/04689c20-728e-498a-b30a-5667484770a5" />
<img width="875" height="37" alt="image" src="https://github.com/user-attachments/assets/2495d5c9-b6c2-4394-9878-85caaf04d50f" />

### 4.Step: Login to Meesho_pvt_instance with the help of ssh key.

```
ssh -i ~/.ssh/key.pem opc@10.0.1.21
```

<img width="1427" height="234" alt="image" src="https://github.com/user-attachments/assets/d1d69ae1-619f-4f39-843e-418c93dc3911" />

### 5. Step: Configuring the NAT gatways as Meesho_NAT in spoke VCN
<img width="1487" height="357" alt="image" src="https://github.com/user-attachments/assets/469519e9-256a-46d1-88a5-c816a3b3104e" />


### 6. Step: Downloading the telent and http in Meesho_pvt_instance by NAT post switching to root level.

```
Sudo su - root
```

```
yum install telnet
````

```
yum install httpd
```



<img width="777" height="67" alt="image" src="https://github.com/user-attachments/assets/32564061-a0ed-4f15-9728-f1dae980fd71" />

<img width="770" height="32" alt="image" src="https://github.com/user-attachments/assets/e147e97c-5c21-45aa-9b6b-a2746cacdee2" />

### 7. Step: Validating the downloded softwares:

```
 rpm -q telnet
```

```
rpm -q httpd
```

<img width="757" height="127" alt="image" src="https://github.com/user-attachments/assets/e63eb622-2fe7-4503-9d14-ec40586226f7" />
 
### 8. Stpe: Validation of overall network and flow includes NAT and DRG by  Network path Visulizer:
<img width="945" height="695" alt="image" src="https://github.com/user-attachments/assets/d61ffd72-6bfb-4834-8bb8-994eb40b6cb5" />

### 9. Validating the flow from Hub to spoke by in bulid service of OCI which is Network path Analyzer: 

<img width="1267" height="597" alt="image" src="https://github.com/user-attachments/assets/56c6359c-df5a-45f0-8155-ef598d9db3ec" />
<img width="1031" height="612" alt="image" src="https://github.com/user-attachments/assets/5ba5c40b-c2ce-41a8-825d-9ddb0d5e23d9" />
<img width="1010" height="337" alt="image" src="https://github.com/user-attachments/assets/953a0f0d-a4bb-4e1a-91d5-dd7ae27f7b84" />
<img width="1082" height="650" alt="image" src="https://github.com/user-attachments/assets/fc13c47d-510b-4519-ad44-6d048aba696e" />
<img width="1027" height="532" alt="image" src="https://github.com/user-attachments/assets/52589939-782b-401e-9928-f4c062ce2b7f" />
<img width="1051" height="615" alt="image" src="https://github.com/user-attachments/assets/19095bd2-c0fe-4cae-b30e-a9c7ebeb60de" />


 
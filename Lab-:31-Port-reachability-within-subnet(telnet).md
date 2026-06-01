# ping

Ping is a network utility command used to check whether a system/server/device is reachable over a network.

`ping <hostname/IP>`


# Steps to test ping command in OCI.


<img width="1887" height="827" alt="image" src="https://github.com/user-attachments/assets/0ff7afa5-c136-474e-b58a-8b6537a92512" />
<img width="1872" height="672" alt="image" src="https://github.com/user-attachments/assets/06590e02-5d41-4aea-b652-1dac775433ef" />
<img width="1877" height="797" alt="image" src="https://github.com/user-attachments/assets/fbb56a1e-3966-4a30-b0d4-bc6fefa13c7c" />
<img width="1615" height="625" alt="image" src="https://github.com/user-attachments/assets/369e3318-e3b9-48bc-b580-39f243666b20" />

**Will remove the default security list **



**Newly created custome list has been attahced**

<img width="1836" height="575" alt="image" src="https://github.com/user-attachments/assets/c551b4c1-82fd-46a3-9523-267aa84ec4a6" />

**Trying to connect with this public Ip from putty**

<img width="1871" height="398" alt="image" src="https://github.com/user-attachments/assets/63774ce7-c67e-4e5f-a31d-6f07f195ab2e" />

**Its not going to connect as we have not define the Ingres rule**
<img width="1472" height="717" alt="image" src="https://github.com/user-attachments/assets/68abe57b-c8c1-432f-8087-6f1775f80d3c" />

**Adding Ingress rule for Ping**

`Will get the IP of our laptop by using below link and add the derived IP to the ingress rule`


https://whatismyipaddress.com/

<img width="1463" height="791" alt="image" src="https://github.com/user-attachments/assets/d4e63964-cf12-4586-9225-b9f9652121d9" />

<img width="1295" height="357" alt="image" src="https://github.com/user-attachments/assets/d992846f-48f2-4929-9c71-bdc523192754" />


**Unable to ping as Egress rule is blank**

<img width="1135" height="262" alt="image" src="https://github.com/user-attachments/assets/e6a9e42c-bda1-4852-ae6a-02eabb6e6cc0" />

**Try after adding Egress rule:**

<img width="1832" height="788" alt="image" src="https://github.com/user-attachments/assets/97d59133-3ad7-4d19-9228-80467cc367fb" />

**Packets are transmitted sucessfully:**

<img width="1099" height="866" alt="image" src="https://github.com/user-attachments/assets/5a5b4570-8702-4c1f-aee8-c883b2aef2ac" />



***


# telnet 

Telnet is a network utility/tool used to test connectivity between systems over a network using the TCP protocol additionally it helps to check whether a specific port/service on a server is reachable and open.

`telnet <hostname/IP> <port>`

**Checking google.com with telnet command:**

`Not working as Egress is not updated:`
<img width="1141" height="216" alt="image" src="https://github.com/user-attachments/assets/f7054859-d19d-400a-aabb-54fb4b24e25e" />

**Will install the telnet as command is not found**

`yum install telnet`

<img width="1657" height="685" alt="image" src="https://github.com/user-attachments/assets/053a3e34-0b0b-4bb9-8f0d-93ee35fd23d5" />
<img width="1675" height="562" alt="image" src="https://github.com/user-attachments/assets/4181fe7c-d4f9-4c60-a193-2491b01cf1ca" />

**Trying after updateing Egress rule for Telnet for all port**
<img width="1776" height="767" alt="image" src="https://github.com/user-attachments/assets/b89d81e7-ca27-4af6-93a4-0d7ca5a4d954" />


**Connect to google.com succesfully:**
<img width="1136" height="117" alt="image" src="https://github.com/user-attachments/assets/582d1a1f-f1e5-4d85-978d-ac10eda6327e" />


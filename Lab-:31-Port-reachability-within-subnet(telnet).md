# ping

Ping is a network utility command used to check whether a system/server/device is reachable over a network.

`ping <hostname/IP>`


# Steps to test ping command in OCI.


<img width="1887" height="827" alt="image" src="https://github.com/user-attachments/assets/0ff7afa5-c136-474e-b58a-8b6537a92512" />
<img width="1872" height="672" alt="image" src="https://github.com/user-attachments/assets/06590e02-5d41-4aea-b652-1dac775433ef" />
<img width="1877" height="797" alt="image" src="https://github.com/user-attachments/assets/fbb56a1e-3966-4a30-b0d4-bc6fefa13c7c" />
<img width="1615" height="625" alt="image" src="https://github.com/user-attachments/assets/369e3318-e3b9-48bc-b580-39f243666b20" />

**Newly created custome list has been attahced**

<img width="1836" height="575" alt="image" src="https://github.com/user-attachments/assets/c551b4c1-82fd-46a3-9523-267aa84ec4a6" />

**Trying to connect with this public Ip from putty**

<img width="1871" height="398" alt="image" src="https://github.com/user-attachments/assets/63774ce7-c67e-4e5f-a31d-6f07f195ab2e" />

**Its not going to connect as we have not define the Ingres rule**
<img width="1472" height="717" alt="image" src="https://github.com/user-attachments/assets/68abe57b-c8c1-432f-8087-6f1775f80d3c" />

**Adding Ingress rule for Ping**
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

<img width="1028" height="161" alt="image" src="https://github.com/user-attachments/assets/8acd07d3-394c-4d3f-a7fd-1bf5d1125f8b" />

# PING 

A network diagnostic tool that sends a signal to check 


* if a server/device is online and responding.
* Tests network connectivity.
* Measures response time (latency).
* Uses ICMP protocol.
* Does not check specific application ports.

Purpose: `Check ALIVE/DEAD status only`


**VISUAL FLOW:**

<img width="415" height="202" alt="image" src="https://github.com/user-attachments/assets/0a8a5702-34ed-416b-b031-6817b768df04" />

**Reply received**  → Server/network reachable.

**No reply** → Network issue or ping blocked.


`ping google.com`

***
# TELNET 

A network tool that attempts to open a connection 
to a specific server on a specific PORT to verify if the port 
is open and the service is running.

Purpose: Check if specific PORT is OPEN and ACCESSIBLE

**VISUAL FLOW:**

<img width="570" height="452" alt="image" src="https://github.com/user-attachments/assets/dc5466af-2ea3-4ba3-a53d-05b340a5303f" />


`telnet google.com 80`

**Overall Comparison:**
<img width="883" height="337" alt="image" src="https://github.com/user-attachments/assets/52823a05-1a51-45fb-9f93-460b0d6e26dc" />

# N/W Troubleshooting - Two Server in the same subnet

**Problem statment:**


There are two server Source_server & Destination_server in same subnet using the same SL now we want to perform telnet from Source_server to Destiantion_Server via their private ip.

***

**Source Server:**


<img width="552" height="48" alt="image" src="https://github.com/user-attachments/assets/78ef5b48-61dc-438e-9398-ddbdfbdd4e91" />


***

**Destination Server:**

<img width="533" height="45" alt="image" src="https://github.com/user-attachments/assets/8e3f2dee-c5f3-4d36-82b9-5dd2d589990d" />


***

**Step by step process to resolve this issue**

1.login via putty to the Source _Server from our machine.

2. Verify basic connectivity of these two server via PING Command

`ping <Destination_Server_Private_IP>`



<img width="1486" height="502" alt="image" src="https://github.com/user-attachments/assets/6529f709-9445-49f6-b2b1-114351677a57" />


3.Checking port connectivity from Source_Server to Destiantion_Server


```telnet <Destiantion_Server_Private_IP> <Port_Number>```

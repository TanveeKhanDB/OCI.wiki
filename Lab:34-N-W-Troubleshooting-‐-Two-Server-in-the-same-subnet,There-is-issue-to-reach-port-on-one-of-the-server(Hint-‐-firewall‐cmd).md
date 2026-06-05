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

1.**login via putty to the Source _Server from our machine.**

2. **Verify basic connectivity of these two server via PING Command**

`ping <Destination_Server_Private_IP>`



<img width="1486" height="502" alt="image" src="https://github.com/user-attachments/assets/6529f709-9445-49f6-b2b1-114351677a57" />


3.**Checking port connectivity from Source_Server to Destiantion_Server**


```telnet <Destiantion_Server_Private_IP> <Port_Number>```

Unable to connect
<img width="1228" height="156" alt="image" src="https://github.com/user-attachments/assets/90982f8a-fb88-4b58-bdd3-2923c22961c3" />

4.**Will check firewall at server level.**

```systemctl status firewalld```

<img width="1900" height="498" alt="image" src="https://github.com/user-attachments/assets/d9bcc54a-5d33-4e0c-9727-9bc7c8b65462" />
`Firewall is active and running.`


5. **Will check the eligible port list at server side.**

``firewall-cmd --list-ports``

`Note: This command should run on root level`

<img width="1051" height="197" alt="image" src="https://github.com/user-attachments/assets/0f212180-f882-4cba-8720-a0eda7e8313f" />

No such port is availble hence will add our req port at firewall list.

6.**Adding port 80**

```firewall-cmd --permanent --zone=public --add-port=80/tcp```

<img width="1643" height="138" alt="image" src="https://github.com/user-attachments/assets/ed4016d2-4cb1-40ca-9ba2-2a7274f1a72a" />

Its added successfully.


7. **Now will reload cross check the port list:**

```firewall-cmd --reload```


````firewall-cmd --list-ports````

<img width="1112" height="238" alt="image" src="https://github.com/user-attachments/assets/5cf98aeb-841a-4ddd-b6fc-67c289d73ec0" />

8.**Perform telnet again to validate port 80 reachabilty to server.**

```telnet<Destination_Server_Private_IP>```

<img width="1605" height="768" alt="image" src="https://github.com/user-attachments/assets/8c3303ba-f33c-4afd-9228-e24439ab2315" />


<img width="1232" height="238" alt="image" src="https://github.com/user-attachments/assets/dff5cfff-4ebd-4ae3-8a06-a843a70f3414" />

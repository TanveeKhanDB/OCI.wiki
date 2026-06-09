# N/W Troubleshooting - Two Server in the same subnet

**Problem statment:**


There are two server Source_server & Destination_server in same subnet using the same SL now we want to perform telnet from Source_server to Destiantion_Server via their private ip.

***

**Instance details:**

<img width="538" height="152" alt="image" src="https://github.com/user-attachments/assets/e3ac6b86-8e7d-4581-a5ea-8d760c7cc835" />


***

**Step by step process to resolve this issue**

1.**login via putty to the Source _Server from our machine.**

2. **Verify basic connectivity of these two server via PING Command**

`ping <Destination_Server_Private_IP>`

<img width="1046" height="952" alt="image" src="https://github.com/user-attachments/assets/b241b415-1533-4564-83e6-94351f158651" />




3.**Checking port connectivity from Source_Server to Destiantion_Server**


```telnet <Destiantion_Server_Private_IP> <Port_Number>```

Unable to connect

<img width="905" height="196" alt="image" src="https://github.com/user-attachments/assets/5efb1585-bfab-4862-bf79-cc69d4a8b071" />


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

<img width="1571" height="822" alt="image" src="https://github.com/user-attachments/assets/3f1174f8-3de3-41bf-a22f-6cfb1d74ce3e" />


<img width="1870" height="840" alt="image" src="https://github.com/user-attachments/assets/470c8528-5d8c-4a8d-b5b3-4ebe35f0d9cc" />

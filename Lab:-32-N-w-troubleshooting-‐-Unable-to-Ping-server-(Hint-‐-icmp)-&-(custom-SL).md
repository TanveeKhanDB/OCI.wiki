# Custom Security List:

Its a User-defined firewall rules for better security and network control in OCI, mainly its a security list created manually by you with only the rules you need.


**Real-Life Analogy**

**Default security list** = `One common lock for whole building`

**Custom security list** = `Separate locks for each room`


# Steps to create custom SL in OCI:

<img width="1136" height="565" alt="image" src="https://github.com/user-attachments/assets/f15d39de-bf45-4af2-a674-bb11491842cd" />
<img width="1595" height="502" alt="image" src="https://github.com/user-attachments/assets/720b32ce-e155-41ed-94a3-1abab2b044ae" />

<img width="1887" height="827" alt="image" src="https://github.com/user-attachments/assets/0ff7afa5-c136-474e-b58a-8b6537a92512" />
<img width="1872" height="672" alt="image" src="https://github.com/user-attachments/assets/06590e02-5d41-4aea-b652-1dac775433ef" />
<img width="1877" height="797" alt="image" src="https://github.com/user-attachments/assets/fbb56a1e-3966-4a30-b0d4-bc6fefa13c7c" />
<img width="1615" height="625" alt="image" src="https://github.com/user-attachments/assets/369e3318-e3b9-48bc-b580-39f243666b20" />

**Will remove the default security list**
<img width="1006" height="660" alt="image" src="https://github.com/user-attachments/assets/e4d98fe2-c0e9-479a-a880-e4a7dae98c15" />




**Newly created custome list has been attahced**

<img width="1836" height="575" alt="image" src="https://github.com/user-attachments/assets/c551b4c1-82fd-46a3-9523-267aa84ec4a6" />





***
# N w troubleshooting ‐ Unable to Ping server 


## If there are two instance created within same subnet they can communicate via private ip instead the public on as they will not need internet.

In this lab will see how two instance withnin same subnet will communicate.
 
## Conceptual view of this lab:
<img width="882" height="470" alt="image" src="https://github.com/user-attachments/assets/90d9e507-59e0-4ca3-ae45-58f380975b92" />




***

**Source instance:** 




<img width="601" height="38" alt="image" src="https://github.com/user-attachments/assets/cd9844d3-7438-450d-9c46-9ed1998d8df2" />



***

**Destination instance:**


<img width="618" height="197" alt="image" src="https://github.com/user-attachments/assets/80ec87d7-d464-446e-8555-2627447977a7" />



***


**Step in OCI**

**login to the Bastioan_source_server from my laptop via putty:**


<img width="818" height="521" alt="image" src="https://github.com/user-attachments/assets/61ed2f6f-6179-4c49-9949-a125b65ad1da" />

`As security list does not have any ingress rule for my laptop hence login fail will try to login after adding my machine IP into the SL of Bastioan_source_server.`





<img width="1878" height="785" alt="image" src="https://github.com/user-attachments/assets/67097512-3239-4d51-8b55-ece4a183a6cf" />

**Sucessfully login:**

<img width="672" height="197" alt="image" src="https://github.com/user-attachments/assets/4e5c4ade-f8c1-4576-9b0e-70dae4a16130" />


**Try to ping google.com however its not working hence will udpate the egress rule in our custom SL.**

<img width="1288" height="387" alt="image" src="https://github.com/user-attachments/assets/a876c98f-982a-4e17-959b-55cd4c9f75bf" />


<img width="1865" height="828" alt="image" src="https://github.com/user-attachments/assets/c930e83f-017c-49fc-b7b0-2c4358d2a4bb" />

<img width="1618" height="321" alt="image" src="https://github.com/user-attachments/assets/c8e6f5ea-c869-4854-bd72-77eeaa4adb52" />



<img width="1292" height="347" alt="image" src="https://github.com/user-attachments/assets/15efb277-02b2-4b41-8b0b-1dad212b994b" />


**Now will ping from Bastioan_source_server to Bastioan_Destination_Server via there private IP as both the instance is in same VCN however it will not work as private ip has not been assinged in custom SL**

`Unable to ping`

<img width="1051" height="277" alt="image" src="https://github.com/user-attachments/assets/2fa0aa76-e8d6-4418-8bcc-69290293b4fb" />


<img width="1510" height="815" alt="image" src="https://github.com/user-attachments/assets/67d11e18-bea2-426d-8a16-bce9daddc5f9" />


<img width="1347" height="1013" alt="image" src="https://github.com/user-attachments/assets/e453b6c9-c3db-42b5-92df-5db861cab593" />


**Now will try to perform telenet from Bastioan_source_server to Bastioan_destination_server**

<img width="1922" height="946" alt="image" src="https://github.com/user-attachments/assets/1a01d041-0afa-42b5-9155-c36e761d03c2" />

<img width="740" height="72" alt="image" src="https://github.com/user-attachments/assets/9f1f0e12-ca4e-4510-a183-532825238d3e" />



***


# Scenario:

**There in one Jump_Server which is available in public location and we have one App Server with private IP is also avaible in same VCN now we are trying to create connection from Jump to App server:**

<img width="731" height="427" alt="image" src="https://github.com/user-attachments/assets/7570ebaa-e7fd-466b-833c-2d9a9c0ca5e6" />

***

# **Servers detail:**

<img width="503" height="158" alt="image" src="https://github.com/user-attachments/assets/c310ed6b-103a-479f-8506-3de9deefdb41" />

<img width="1402" height="547" alt="image" src="https://github.com/user-attachments/assets/4bccea3a-58de-4866-8535-47b78e2a28ef" />

Step:1 Login to Jump Server via putty.


Step:2 Ping App Server from Jump Server to check connectivity.

` ping 10.0.1.35`

Step3: Perform telent to App server from Jump Server at port 22 to check the port availbiliyt and connectivity

`telnet 10.0.1.35 22`

`Connected to 10.0.1.35.`

All three steps working properly
<img width="1052" height="562" alt="image" src="https://github.com/user-attachments/assets/078a1797-e1eb-4db8-abb6-3d9efa2f1498" />

Step:4 Create one folder KEY in Jump server and store the dowloanded raw (.pem) key inside it.

`mkdir KEY`

Step:5 Get inside the KEY folder and Paste raw private key that is dowanloaded while creating instance and it should in .pem extention.

<img width="902" height="725" alt="image" src="https://github.com/user-attachments/assets/1fa69915-0aec-4228-85ef-d805dbffaee0" />

Step:06 Give the READ, WRITE permission to the KEY folder.

`chmod <Req permission code> <Complete path of private key>`

`chmod 600 /root/KEY/privatekey.pem`

<img width="847" height="116" alt="image" src="https://github.com/user-attachments/assets/89c32188-0f5e-47b3-878b-3bd5294770fe" />


Step :07 Now login from JUMP Server to App Server follow by below command:

`ssh -i <Complete path of private key> opc@<Public IP add of Private Instance>`

`ssh -i /root/KEY/privatekey.pem opc@10.0.1.35`

<img width="1110" height="231" alt="image" src="https://github.com/user-attachments/assets/98a480fe-0913-4762-8f5a-27f46f83f1ef" />

**Finally we have succesfully connect from JUMP Server to App Server.**

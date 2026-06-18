# Scenario:

# There in one Jump_Server which is available in public location and we have one App Server with private IP is also avaible in same VCN now we are trying to create connection from Jump to App server:

**Servers detail:**

<img width="503" height="158" alt="image" src="https://github.com/user-attachments/assets/c310ed6b-103a-479f-8506-3de9deefdb41" />

<img width="1402" height="547" alt="image" src="https://github.com/user-attachments/assets/4bccea3a-58de-4866-8535-47b78e2a28ef" />

Step:1 Login to Jump Server via putty.
`[opc@jump-server ~]$ hostname -i`
`10.0.0.176`

Step:2 Ping App Server to check connectivity
`[opc@jump-server ~]$ ping 10.0.1.35`

Step3: Perform telent to App server from Jump Server at port 22 to check the port availbiliyt and connectivity

`[opc@jump-server ~]$ telnet 10.0.1.35 22`
`Trying 10.0.1.35...`
`Connected to 10.0.1.35.`

All three steps working properly
<img width="1052" height="562" alt="image" src="https://github.com/user-attachments/assets/078a1797-e1eb-4db8-abb6-3d9efa2f1498" />

Step:4 Create one folder KEY in Jump server and store the dowloanded raw (.pem) key



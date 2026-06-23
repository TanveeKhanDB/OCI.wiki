# What is netstat command:

It is a command-line tool that generates displays showing network status and protocol statistics. You can display the status of TCP, SCTP, and UDP endpoints in table format, routing table information, and interface information. The name stands for Network Statistics.

It reads data directly from the operating system's kernel — so it shows you exactly what's happening inside your machine's network layer in real time.

<img width="866" height="377" alt="image" src="https://github.com/user-attachments/assets/5e19de13-a940-497f-a5f5-005dd17d8836" />

<img width="716" height="550" alt="image" src="https://github.com/user-attachments/assets/1037adc5-e97a-456d-9de3-24944ef876c1" />

***
**Imp points:** `httpd =>apache webserver`

**Scenario**

There are two server Source_Server and Destination_server where we are trying to send packed from sourec to destination and everytying is fine in terms of netwrok and source level firewall still unbale to send packet:

**Resolution**:
Will check the source side firewall will troubleshoot and do as per the ask.

<img width="437" height="150" alt="image" src="https://github.com/user-attachments/assets/0c7a7cad-02c0-457d-b5c0-352e76a85191" />

-----------------------
# Steps to implement in OCI

1.Login into both the server via putty form my laptop:

<img width="1577" height="212" alt="image" src="https://github.com/user-attachments/assets/30cd6f6a-8368-4808-9c8d-d3266bab804a" />


2. Checking all the port which is active and listening (allowing for upcoming traffic)
<img width="800" height="930" alt="image" src="https://github.com/user-attachments/assets/e326b6e2-30fa-437c-ad81-1cd9eafef59b" />

3.Check httpd and its not there so will download n will check the status for port 80 n its active and listenting:
<img width="1042" height="898" alt="image" src="https://github.com/user-attachments/assets/a16921fc-1264-497a-96f3-73c16a105164" />
<img width="1095" height="942" alt="image" src="https://github.com/user-attachments/assets/bf0d8850-e95f-4849-b5ae-276a52c8b134" />

4. Try to telnet Destination_Server however its not working:
<img width="847" height="255" alt="image" src="https://github.com/user-attachments/assets/638b07f6-faf2-445d-a658-da87c44b2777" />

5. Will check the port status form Soure_Server 

Checking active port form source.

`firewall-cmd --list-ports`

<img width="830" height="205" alt="image" src="https://github.com/user-attachments/assets/89cabe40-49fd-4e03-ab87-58aaf5f4806d" />


As no port is showing hence added port 80

`firewall-cmd --permanent --zone=public --add-port=80/tcp`
<img width="885" height="221" alt="image" src="https://github.com/user-attachments/assets/2a6f8150-b635-47f1-8a8e-42698702fc84" />



`systemctl reload firewalld`

Now port 80 is showing
``firewall-cmd --list-ports``
<img width="852" height="188" alt="image" src="https://github.com/user-attachments/assets/1bde7c87-69e8-46e7-b05f-e8e29b71044c" />

6. Finally will try to perform telent from Source_Server to Destination_Server

``telnet 10.0.0.153 80``


<img width="731" height="968" alt="image" src="https://github.com/user-attachments/assets/0fa764ba-832c-4c9b-a588-6aed68d18e0e" />

**Finally Its working**



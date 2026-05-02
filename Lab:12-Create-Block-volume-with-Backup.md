# 1) What is Block Volume?

OCI Block Volume is network-based storage for compute instances.
It works like an extra hard disk attached to a VM/Bare Metal server.

In simple workd we can say Block Storage in Oracle Cloud Infrastructure (OCI) is persistent storage for your compute instances. A Block Volume is like a virtual hard drive that you can attach to instances and store data. Backups protect your data by creating copies.

Simple 3-Step Process:

You can:
Create volume
Attach / detach
Move to another server
Resize
Change performance
Data stays safe even if instance is stopped or deleted.
👉 Simple: Block Volume = detachable cloud hard disk


<img width="922" height="458" alt="image" src="https://github.com/user-attachments/assets/9e351c53-f710-4087-8090-9278d213c153" />



**Main Components**

To use Block Volume, you need:

**a) Instance**

`A VM or Bare Metal server in OCI`

`This is where volume gets attached`

**b) Volume**

Two types:

**Block Volume** → `extra storage disk`

**Boot Volume** →` OS disk used to boot server`


**c) Volume Attachment**
How volume connects to server:

**iSCSI** → network-based connection

**Paravirtualized** → VM optimized virtual connection



**3) Why Use Block Volume?**

Block Volume is mainly used for:

Add extra storage to server

Store application / DB data

Keep data safe even after instance termination

Move storage between servers

Improve performance

Scale server storage anytime

**👉 Simple: Use Block Volume when server needs flexible extra storage**


**4) Common Real Scenarios**

Scenario A: Expand Storage

👉 Like adding a new hard drive to laptop

Scenario B: Persistent Storage

👉 Like unplugging hard disk from one PC and using in another

Scenario C: Instance Scaling

👉 Same OS + same data, bigger machine


**5) Volume Attachment Types**

**a) iSCSI**

`Uses TCP/IP network`

`Manual setup required`

`Better IOPS / performance`

`Best for high-performance workloads`

`Used for: Bare Metal`

`Older Linux / Windows images`

`Not work with windos OS`


**👉 Best performance, more setup**

**b) Paravirtualized**

`Easier and faster`

`No manual iSCSI commands`

`Ready after attach`

`Lower IOPS than iSCSI`

`Used for:Modern VM instances`

`Only work with Oracle Linux`



**👉 Easy to use, slightly lower performance**


**8) Region & Availability Domain Rules**

`Volume works only in same Availability Domain (AD)`

`Cannot directly move volume to another AD / Region`

**To move:**

`Take backup`

`Restore in new AD / Region`

**👉 Volume is local, backup is portable**

***

**Flow dig of how to create Block volume in OCI**


<img width="403" height="790" alt="image" src="https://github.com/user-attachments/assets/8c64b14d-1532-433d-a037-58186f9dc2ec" />

***


**Steps to create Block volume with backup in OCI**

<img width="1160" height="692" alt="image" src="https://github.com/user-attachments/assets/92001663-8400-4928-8379-80cfceb85e6d" />
<img width="967" height="632" alt="image" src="https://github.com/user-attachments/assets/43d59748-9406-438d-a18d-827d2babad19" />
<img width="982" height="786" alt="image" src="https://github.com/user-attachments/assets/03bb7999-1ff8-414b-b1d6-5f9f20abc9f9" />
<img width="1263" height="587" alt="image" src="https://github.com/user-attachments/assets/2045e8f5-714c-4537-a02a-4dafdf78c697" />
<img width="1177" height="715" alt="image" src="https://github.com/user-attachments/assets/6b5d56fe-e786-4a37-9232-8f1bddfe84c4" />
<img width="1518" height="833" alt="image" src="https://github.com/user-attachments/assets/fca68898-3e16-4b0a-869e-da2936970c6b" />
<img width="1917" height="832" alt="image" src="https://github.com/user-attachments/assets/d5f1ce85-979d-4cd1-9dba-5b4e595f3b48" />



Run below command to verify existing volume in server

`lsblk`


<img width="765" height="447" alt="image" src="https://github.com/user-attachments/assets/46506969-9ca4-4d0c-a37a-15c060404598" />



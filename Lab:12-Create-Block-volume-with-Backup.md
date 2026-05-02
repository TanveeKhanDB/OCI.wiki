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


**👉 Best performance, more setup**

**b) Paravirtualized**

`Easier and faster`

`No manual iSCSI commands`

`Ready after attach`

`Lower IOPS than iSCSI`

`Used for:Modern VM instances`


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


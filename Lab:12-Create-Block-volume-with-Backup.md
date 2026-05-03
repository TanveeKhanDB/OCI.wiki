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


`OCI provide option to switch your BV to another compartment hence I have moved it to Hub_storage_and_compute_comarptment`

<img width="1918" height="853" alt="image" src="https://github.com/user-attachments/assets/de9215b1-335d-4452-b36f-6be837caf910" />

Run below command to verify existing volume in server

`lsblk`


<img width="765" height="447" alt="image" src="https://github.com/user-attachments/assets/46506969-9ca4-4d0c-a37a-15c060404598" />


Atthing instance wiht out Block Volume:

<img width="1906" height="870" alt="image" src="https://github.com/user-attachments/assets/2c6fd86f-111f-4449-8f1d-452b7f552acf" />

<img width="1387" height="698" alt="image" src="https://github.com/user-attachments/assets/15139d43-02db-489a-957e-ebec3ec141ca" />

Copy and paste attached command in linux CUI to create new volume

<img width="976" height="817" alt="image" src="https://github.com/user-attachments/assets/1f37ee9e-aac3-4a2c-9d67-fe94485f223d" />


<img width="1049" height="728" alt="image" src="https://github.com/user-attachments/assets/1b65b042-7ff8-49de-b03d-44f7266066c7" />

Formating the disk

<img width="1361" height="1015" alt="image" src="https://github.com/user-attachments/assets/705482e8-37d8-47c2-90df-c3650dd8de71" />


**To Create and see the Physical Volume:**

`pvcreate /dev/sdb1`

`pvdisplay /dev/sd1`

<img width="1214" height="977" alt="image" src="https://github.com/user-attachments/assets/4861f369-dc64-428f-b381-61ba4cc05b49" />


**To create and see the Volume Group:**

`vgcreate vg_u01 /dev/sdb1`

`vgdisplay vg_u01 `

<img width="1142" height="899" alt="image" src="https://github.com/user-attachments/assets/b5b5bf65-5ba7-47c4-8ff5-043acd4d8896" />
**Here PE**-> Memory Block of 25599 bits
**PE size** ->Stored in sixze of 04 Mb

**Create logical volume and map it to our VG:**

`lvcreate -l 25599 -n lv_u01 vg_u01`

<img width="1010" height="62" alt="image" src="https://github.com/user-attachments/assets/8073594d-3b64-4412-82b9-5c1d01c60a97" />


`ls -l /dev/mapper/vg_u01-lv_u01`

<img width="1291" height="101" alt="image" src="https://github.com/user-attachments/assets/28acd7b8-07c6-4fa5-a249-83a520982c62" />
<img width="1005" height="342" alt="image" src="https://github.com/user-attachments/assets/8f4d2d3e-67c9-4027-a023-26c79024d747" />


**Formatting the logical Volume:**

`mkfs.ext4 /dev/mapper/vg_u01-lv_u01 `
<img width="821" height="347" alt="image" src="https://github.com/user-attachments/assets/c736322c-3fb1-4ada-b2ba-abb891e78b9f" />


**Creating directory**

`mkdir /u01`

<img width="411" height="23" alt="image" src="https://github.com/user-attachments/assets/823c0363-dcfe-4b44-9cfd-39a3281451a5" />
<img width="676" height="486" alt="image" src="https://github.com/user-attachments/assets/7df1f86d-a31e-4656-a1dd-5bf7025f5de7" />


**Mounting the logical volume using ext4 file system**

`mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01`

<img width="832" height="316" alt="image" src="https://github.com/user-attachments/assets/4f7c3eb2-12a1-402b-93c5-e4e035ecba63" />
<img width="666" height="226" alt="image" src="https://github.com/user-attachments/assets/5088815d-30c2-40a5-91cd-3463488ba917" />


**Mount volume permanently**
 
We will mount this volume permanantly in /etc/fstab or else after server reboot this volume will be removed.

`vi /etc/fstab`

add in last line of fstab file used to mount is permantly to linux OS hence after reboot it will be there.

`/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2`



**Mounted sucessfully:**


<img width="1300" height="725" alt="image" src="https://github.com/user-attachments/assets/2e05347f-e603-4954-b196-34470026f4be" />

***

# Steps to Reboot Instance in OCI

<img width="926" height="642" alt="image" src="https://github.com/user-attachments/assets/6dcaab46-5d79-4f12-a4b5-cc218e40babb" />

<img width="1172" height="452" alt="image" src="https://github.com/user-attachments/assets/eb10a5f2-6bac-40af-b847-aa7cb39b6728" />

<img width="1892" height="830" alt="image" src="https://github.com/user-attachments/assets/6194dbd0-79bd-44bb-8440-183b47c06a2d" />

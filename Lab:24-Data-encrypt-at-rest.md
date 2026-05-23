
**In Oracle Oracle Cloud Infrastructure (OCI), data encryption protects data in two situations:**

# 1. Encryption at Rest

`Data is encrypted when it is stored in:`

* Databases
* Block volumes
* Object storage
* File systems

**Even if someone steals the storage disk, they cannot read the data without the encryption key.**

**Example**

Normal data → readable
Encrypted data → unreadable coded format

OCI automatically decrypts it only for authorized users/services.

**OCI Services Using Encryption at Rest**

Block Volume
Object Storage
Autonomous Database
File Storage
Boot Volumes


**Encryption at Rest Examples in OCI**

<img width="595" height="707" alt="image" src="https://github.com/user-attachments/assets/4a63dbb5-1e24-4cd8-a3de-c4c64a3c41ab" />



***
# 2. Encryption in Transit
Meaning

Data is encrypted while moving between:

User ↔ OCI
Application ↔ Database
Server ↔ Server

This prevents hackers from reading intercepted network traffic.





# What is Vault in OCI

**OCI Vault is a secure OCI service used to centrally manage encryption keys and secrets for protecting cloud resources and sensitive data.**

<img width="1267" height="641" alt="image" src="https://github.com/user-attachments/assets/68678cb8-8e05-4a5a-97a8-21ef16a6e6ff" />

**Most Important Points About OCI Vault**

**1. Security (Main Purpose)**

OCI Vault helps protect important data from unauthorized access.

Example:

Database encryption keys
Application passwords
SSL certificates

Without Vault, storing these directly in code or servers is risky.




**2. Key Management**

Vault is mainly used for Key Management.

What is a Key?

An encryption key is a secret code used to:

Encrypt data → convert into unreadable form
Decrypt data → convert back into readable form

OCI services use these keys to secure:

Block volumes
Databases
Object storage
Kubernetes secrets



**3. Centralized Control**

Vault gives one central place to:

Create keys
Rotate keys
Disable/Delete keys
Track usage

This makes security management easier.



**4. Types of Keys in OCI Vault**
Oracle-managed keys

OCI manages everything automatically.

Customer-managed keys

You create and control the keys yourself.

This is important for:

Compliance
Enterprise security
Full ownership of encryption




**5. Automatic Key Rotation**

Vault can automatically change encryption keys periodically.

Why important?

Reduces hacking risk
Improves security standards




**6. Hardware Security Module (HSM)**

OCI Vault can store keys inside special secure hardware called HSM.

HSM means:

A tamper-resistant device designed specifically for protecting cryptographic keys.

This gives very high security.


<img width="522" height="532" alt="image" src="https://github.com/user-attachments/assets/9eacebfa-650d-4516-8c55-189d22aa2f30" />

***



**Lifecycle of Key**


<img width="511" height="760" alt="image" src="https://github.com/user-attachments/assets/7f163122-220c-4c46-b282-56fafaa67c40" />


***
# Steps to create Vault in OCI

<img width="1765" height="823" alt="image" src="https://github.com/user-attachments/assets/f86538b8-6a27-488b-aef1-9de2cb56ea11" />

<img width="1775" height="507" alt="image" src="https://github.com/user-attachments/assets/676dd794-afca-419e-bf46-fc64915b0f20" />

<img width="1878" height="767" alt="image" src="https://github.com/user-attachments/assets/d1116fe6-d878-4407-85a1-9835cc2b20dc" />

<img width="1845" height="616" alt="image" src="https://github.com/user-attachments/assets/24e5e3d0-9cbc-4c1f-b034-9628803bccb9" />


# Steps to create Key in OCI
<img width="1811" height="692" alt="image" src="https://github.com/user-attachments/assets/d012d42e-e248-4aff-a4f9-5f1c31adb5b5" />


**Protection mode:**


<img width="917" height="205" alt="image" src="https://github.com/user-attachments/assets/9f6499a3-f73c-4738-9ef1-34d6e50e048b" />


`HSM MODE = Hardware Security Module (Physical device protects keys)`

`SOFTWARE MODE = Software-based protection (Server software protects keys)`


**Note:Both encrypt your data, but different security levels.**





## **Key Shape type**

`KEY SHAPE = Blueprint of encryption key`

<img width="1445" height="351" alt="image" src="https://github.com/user-attachments/assets/2f514f97-b207-48f0-a55f-be31a1029456" />
<img width="473" height="537" alt="image" src="https://github.com/user-attachments/assets/88992705-f67f-4d34-92bb-a77bee529ecb" />


<img width="1890" height="858" alt="image" src="https://github.com/user-attachments/assets/5543e94d-0920-42e3-9a02-360de29c650b" />

<img width="1530" height="545" alt="image" src="https://github.com/user-attachments/assets/0b2f4ea8-fd20-4b1d-9c44-6ba9c6c0f265" />

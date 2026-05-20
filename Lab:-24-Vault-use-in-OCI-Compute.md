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
# Steps to create Vault and Key in OCI

<img width="1765" height="823" alt="image" src="https://github.com/user-attachments/assets/f86538b8-6a27-488b-aef1-9de2cb56ea11" />

<img width="1775" height="507" alt="image" src="https://github.com/user-attachments/assets/676dd794-afca-419e-bf46-fc64915b0f20" />
<img width="1861" height="782" alt="image" src="https://github.com/user-attachments/assets/45aaaad2-1d1a-48ed-b9b8-a200b60bee90" />
<img width="1776" height="697" alt="image" src="https://github.com/user-attachments/assets/a78f85b1-f94d-4b02-87ed-083eb9494a4a" />
<img width="1875" height="562" alt="image" src="https://github.com/user-attachments/assets/a9d5ed33-29c8-4709-8f21-3f91d878d30f" />



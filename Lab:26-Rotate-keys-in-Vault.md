# Key Rotation in Vault under OCI

**Key Rotation in OCI Vault means periodically replacing encryption keys with new versions to improve security while still allowing access to previously encrypted data**.


`Rotate Key = Change Lock Password Regularly for Better Security`

**Requirement:**
If an old key is:`Stolen`,`Exposed`,`Compromised` then attackers may access encrypted data.



**Benifits**

* Improves security
* Supports compliance standards
* Can be automatic or manual
* New data uses new key version
* Old encrypted data remains accessible
* Rotating keys reduces this risk.

# How OCI Vault Rotation Works
<img width="357" height="177" alt="image" src="https://github.com/user-attachments/assets/3e85e825-30fa-4dc4-8d6c-89842e08f72c" />


***
# Step by step process to Rotate key in OCI

<img width="1684" height="753" alt="image" src="https://github.com/user-attachments/assets/ba967450-929d-46c0-b622-c62a531b6fed" />

<img width="1478" height="682" alt="image" src="https://github.com/user-attachments/assets/30f5a053-995c-4c1c-922e-87107cb5dd5c" />

<img width="1642" height="693" alt="image" src="https://github.com/user-attachments/assets/4e9e60d6-6c6c-4570-a246-383c7f66428c" />

<img width="1897" height="741" alt="image" src="https://github.com/user-attachments/assets/17ff6938-b217-4e54-958c-6c907fdab6ac" />
<img width="1522" height="810" alt="image" src="https://github.com/user-attachments/assets/3a3d5683-9d81-4b44-b603-45acd067b907" />
<img width="670" height="268" alt="image" src="https://github.com/user-attachments/assets/967f9854-3433-41d8-96ae-46fd57ca7898" />
<img width="1885" height="738" alt="image" src="https://github.com/user-attachments/assets/ab3ca8dd-cea3-4d1a-8eb3-1642eb2548b4" />

**Note: Key rotation should be in the same Key vault else will lose the data.**

# IAM Policy
**Definition: Identity and Access Managment Policy is a set of rules that define WHAT users/groups can DO with WHICH resources.**
**Ultimately It is the "bridge" that connects the Who (Group) to the What (Verb/Resource) and the Where (Compartment).**

**It connects:**

👤 Users / 👥 Groups
📦 Compartments
⚙️ Actions (read, write, manage)
🧠 Simple Formula

**👉 Policy = WHO + WHAT + WHERE**

`WHO `→ Group (e.g., Developers)

`WHAT` → Action (read, manage, use)

`WHERE` → Compartment

<img width="472" height="402" alt="image" src="https://github.com/user-attachments/assets/f3496939-f8f3-43a7-a3d9-6f0419d5a529" />



**⚡ Real Example (Very Important)**

Policy:

**Allow group Developers to manage instances in compartment Dev**

👉 Meaning:

👥 `Developers `
(WHO)

⚙️ `can manage instances` 
(WHAT)

📦 `in Dev compartment`
 (WHERE)



***
****Conceptual View****

<img width="1911" height="222" alt="image" src="https://github.com/user-attachments/assets/698820a8-942d-4618-9a18-ea86f374ce40" />

***


## **🔑 Common Actions in OCI Policies**

`inspect `
→ view basic info (Auditing purpose)


`read `
→ see full details (Monitoring purpose)

`use `
→ use resource (but not change) (Day to Day admin task i.e CPU +/-)

`manage` 
→ full control (Most powerfull)


***
**Steps to define policy in OCI**


<img width="655" height="670" alt="image" src="https://github.com/user-attachments/assets/dd78526e-ec0a-4c9c-8224-240d0e77122f" />


<img width="666" height="391" alt="image" src="https://github.com/user-attachments/assets/28fcada6-5dc0-4733-9768-15caf06a55e4" />



<img width="956" height="717" alt="image" src="https://github.com/user-attachments/assets/2f6d8aef-2cea-42da-852f-0a298b0f62cc" />

<img width="668" height="23" alt="image" src="https://github.com/user-attachments/assets/da1998d1-6198-43c3-a8a4-841ce91d72e3" />



<img width="1190" height="532" alt="image" src="https://github.com/user-attachments/assets/bc143edc-3747-4d9e-b4cb-8de2b4db8c17" />

`**Note:You can create only 500 policies per compartement.**`

***

****🏢 Real-Life Analogy****

In a company:
HR Department (Group)
Can access employee records (Action)
Only in HR system (Compartment)

👉 That rule = IAM Policy

***




**🎯 Why IAM Policies Matter**
✔️ Control access securely
✔️ Prevent unauthorized actions
✔️ Follow least privilege principle



**🧾 One-Line Summary**

***

👉 IAM Policy = Rule that controls who can access what resources in OCI and how> 
***

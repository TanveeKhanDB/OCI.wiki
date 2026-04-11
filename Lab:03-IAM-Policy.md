# An IAM Policy is a set of rules that define WHAT users/groups can DO with WHICH resources.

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

## **🔑 Common Actions in OCI Policies**

`inspect `
→ view basic info

`read `
→ see full details

`use `
→ use resource (but not change)

`manage` 
→ full control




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
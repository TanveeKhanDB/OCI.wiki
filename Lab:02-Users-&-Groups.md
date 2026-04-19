# Users & Groups are Identity & Access Management (IAM) components:

**👤 User**

A User is an individual person or identity who can log in and use cloud resources.

**👉 Example:**

**Ram (Developer)**
**Priya (Admin)**

Individual accounts that access OCI resources
Have credentials (password, API keys)
Assigned to groups for permission management

**Steps to Create User in OCI:**

**`Step:1. `**



<img width="1929" height="776" alt="image" src="https://github.com/user-attachments/assets/c9a81c70-c4db-4a19-a694-e53e69d64795" />



**`Step.2.`**



<img width="825" height="427" alt="image" src="https://github.com/user-attachments/assets/353b1981-bc55-4d9a-bfb7-d32b153f996a" />


**`Step.3.`**


<img width="633" height="438" alt="image" src="https://github.com/user-attachments/assets/b57b0716-2337-4b49-bf6c-1cc266fb37c5" />


**`Step.4.`**


<img width="1905" height="793" alt="image" src="https://github.com/user-attachments/assets/7e16f2a8-456b-4d34-a523-0c4c3f4bda06" />


**`Step.5.`**


<img width="1830" height="533" alt="image" src="https://github.com/user-attachments/assets/142c8bd8-2f0e-43cb-bda5-f23e84740abe" />

***








**👥 Group**

A Group is a collection of users with similar roles.

👉 Instead of giving permissions to each user, you assign them to a group.
Collections of users with similar responsibilities
Make permission management easier
Example: "DatabaseAdmins", "Developers", "Finance"



**🧠 Simple Real-Life Analogy**

Think of a company:

Employees = Users 👤
Departments (HR, IT, Finance) = Groups 👥

👉 You don’t give access individually—you give it to the department.

**Graphical Representation:**

<img width="813" height="276" alt="image" src="https://github.com/user-attachments/assets/fb2f5821-1245-421a-9bda-34288107a987" />

<img width="953" height="636" alt="image" src="https://github.com/user-attachments/assets/7ff131f8-3a9c-4275-9178-c838034becc3" />

**How They Work Together**

**Create Users (Ram, Priya)**
**Create Groups (Developers, Admins)**
Add users to groups
Assign permissions to groups (not users)
🔐 Why Use Groups?

`✔️ Easier management`

`✔️ Better security`

`✔️ Scalable (add/remove users easily)`

**👉 Example:**

Add Ram to "Developers" → he automatically gets all developer access
⚡ Quick Example
Group: Developers
Users: Ram, John


**Steps to Create Group in OCI:**


**`Step:1. `**



<img width="1929" height="776" alt="image" src="https://github.com/user-attachments/assets/c9a81c70-c4db-4a19-a694-e53e69d64795" />



**`Step.2.`**



<img width="825" height="427" alt="image" src="https://github.com/user-attachments/assets/353b1981-bc55-4d9a-bfb7-d32b153f996a" />


**`Step.3.`**

<img width="657" height="280" alt="image" src="https://github.com/user-attachments/assets/8ef58918-9b9e-4f1f-bdf3-2b335e7c0536" />


**`Step.4.`**

<img width="1899" height="860" alt="image" src="https://github.com/user-attachments/assets/0808c17d-f94b-4684-bb17-35b4830a5999" />



**`Step.5.`**

<img width="588" height="456" alt="image" src="https://github.com/user-attachments/assets/12c12797-a56a-4bf3-a654-4e249a4cc50e" />


***




**Policy**:

**Assign user to group:**

**`Step:1. `**


<img width="1087" height="441" alt="image" src="https://github.com/user-attachments/assets/b64c02f9-e88b-4bee-b6ce-da0cbc1cfdf3" />


**`Step.2.`**
<img width="1895" height="845" alt="image" src="https://github.com/user-attachments/assets/c3569801-f56d-419a-bfd4-abfaa718128b" />



**`Step.3.`**

<img width="1877" height="602" alt="image" src="https://github.com/user-attachments/assets/c32441c1-5083-404d-82e2-f5e296a5f75e" />


***


Developers can access Dev Compartment

👉 Both users now get access without separate rules.

**🧾 One-Line Summary**

👉 User = person, Group = collection of users with shared permissions in OCI


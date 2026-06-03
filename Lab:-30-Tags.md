# Tags in OCI:

Tagging in OCI is a metadata system that allows you to organize, categorize, and manage cloud resources through key-value pairs. Think of it as labeling your infrastructure for better governance, cost tracking, and operational management.

**Concept of Tagging in OCI**

`A tag = key + value pair`

`Environment`: Production

`Owner`: DevOpsTeam

`Project`: BankingApp

**Relation of Namespace, Keys and values:**

<img width="581" height="147" alt="image" src="https://github.com/user-attachments/assets/13817be8-a459-4333-925a-cfc40e36d836" />

## Usage

`Tagging serves several critical purposes:`

* Cost Allocation: Track spending by department, project, or environment
* Resource Organization: Logically group related resources across regions
* Access Control: Enforce policies based on tags (tag-based policies)
* Automation: Trigger automated workflows based on tag values
* Lifecycle Management: Identify and manage resource retention policies
* Compliance & Audit: Maintain governance and audit trails

## Type of Tag

**There are mainly three types of tag**

`Defined Tag →` Company standard label

`Free-form Tag →` Easy custom label



`System Tag →` OCI automatic label


**1. Defined Tags**

* Created and managed by administrators.
* Structured and standardized.
* More secure and recommended for enterprises.

**Example**

`Operations.CostCenter = Finance`


**Best For**
Governance
Billing
Enterprise standards


**2. Free-form Tags**

* Simple custom key-value tags.
* No predefined structure.
* Easy and flexible.

Example

`Project = HRApp`


**Best For**
* Small teams
* Temporary usage
* Quick tagging


**3. System Tags**

* Automatically created by OCI.
* Used internally by OCI services.

Example

`CreatedBy = user@company.com`

**Best For**

* Auditing
* Tracking resource creator

<img width="902" height="267" alt="image" src="https://github.com/user-attachments/assets/2dd81657-019d-4ac6-8964-34e691a73569" />



# Best Practices

* Establish a tagging strategy before deploying resources
* Use defined tags for mandatory enterprise requirements
* Combine both types - use freeform for flexibility, defined for compliance
* Apply tags at resource creation to avoid gaps
* Review tags regularly to maintain consistency
* This dual-tag approach gives you the flexibility and control needed in large-scale cloud operations.


<img width="957" height="577" alt="image" src="https://github.com/user-attachments/assets/fe977254-c86b-4617-8483-ec575073baef" />

***

# Steps to create Tag in OCI.

<img width="1783" height="785" alt="image" src="https://github.com/user-attachments/assets/b82c8259-5a3b-49b2-9001-85ee62162d6e" />

**Always create Tag to the upper level (Root) so that its child can also use this.**


<img width="1613" height="673" alt="image" src="https://github.com/user-attachments/assets/ded7201b-6099-40b6-b3fa-d0397f596d46" />

**Namespace should be same or matching to Oragnization not application level.**

<img width="1882" height="796" alt="image" src="https://github.com/user-attachments/assets/c5d94538-89e8-4668-8115-5a9de3079bf2" />

<img width="1846" height="436" alt="image" src="https://github.com/user-attachments/assets/a1477bd5-6fb6-4123-8afe-09861e69b352" />

**Assigning Keys and values to specific tag namespace.**

<img width="1917" height="753" alt="image" src="https://github.com/user-attachments/assets/c7782759-15a8-4a7f-8be4-204776a9fdec" />


***



<img width="1862" height="777" alt="image" src="https://github.com/user-attachments/assets/cf5ba885-fb4d-4eaf-bebc-39b697277870" />

<img width="1902" height="782" alt="image" src="https://github.com/user-attachments/assets/f6ab69dd-095e-4c94-b304-810b3c9cc177" />


***

<img width="1883" height="788" alt="image" src="https://github.com/user-attachments/assets/6337b224-600c-4a46-8f5a-2a714edb5a50" />






**Assinging tag while creating Block volume in OCI.**

***
**Demo of tag attachment under custom RT:**


<img width="1262" height="751" alt="image" src="https://github.com/user-attachments/assets/3aa8f572-2fc6-49e9-8de7-6ea3e3037a6c" />


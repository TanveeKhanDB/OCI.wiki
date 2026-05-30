# Tags in OCI:

Tagging in OCI is a metadata system that allows you to organize, categorize, and manage cloud resources through key-value pairs. Think of it as labeling your infrastructure for better governance, cost tracking, and operational management.

**Concept of Tagging in OCI**

`A tag = key + value pair`

**Tag** `Environment`: Production

**Key** `Owner`: DevOpsTeam

**Value** `Project`: BankingApp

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




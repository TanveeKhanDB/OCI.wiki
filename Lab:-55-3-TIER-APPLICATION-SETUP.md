# What is 3 TIER APPLICATION:

**A tier application setup divides an application into separate layers. Each layer performs a specific task, improving security, performance, and scalability.**

**`Common 3-Tier Architecture`**
**Web Tier – Receives user requests**
**Example: OCI Load Balancer or web server.**
**Application Tier – Processes business logic**
**Example: Compute instances running the application.**
**Database Tier – Stores and retrieves data**
**Example: Oracle Database or Autonomous Database.**

<img width="337" height="315" alt="image" src="https://github.com/user-attachments/assets/95011bb0-1c58-4e6d-9c96-db7b5778d630" />



**Simple Example**

When a customer places an order:

`Customer → Load Balancer → Application Server processes order → Database stores order → Confirmation returns to customer`

Security Design
Load Balancer: Usually in a public subnet
Application servers: Private subnet
Database: Private subnet
NSGs/Security Lists allow traffic only between the required tiers

Key benefit: The application and database remain protected from direct Internet access.

***
Step by step confiquration:
1. Step
VCN:
<img width="1825" height="427" alt="image" src="https://github.com/user-attachments/assets/1633be93-c6c5-4bd8-84bc-049b03e0b97a" />

<img width="1230" height="632" alt="image" src="https://github.com/user-attachments/assets/bcfa914d-8950-4561-a74a-003d86c69282" />


<img width="1492" height="527" alt="image" src="https://github.com/user-attachments/assets/51b48b8a-53ab-4a24-8ad6-d70fbd048da0" />

Rout table details:
<img width="1277" height="621" alt="image" src="https://github.com/user-attachments/assets/cc901ea5-821d-489e-b073-034a0de584fb" />

Web Layer:
<img width="1412" height="515" alt="image" src="https://github.com/user-attachments/assets/cf3c816e-7c5d-4307-970a-d5d776f238fd" />

App Layer:
<img width="1366" height="515" alt="image" src="https://github.com/user-attachments/assets/ff8bffa2-94b3-49fa-a163-7c8043b5dab6" />


DB Layer:
<img width="1387" height="507" alt="image" src="https://github.com/user-attachments/assets/1deaff03-9ff7-41d7-aa45-06338a05842a" />


Security List details:
<img width="1232" height="637" alt="image" src="https://github.com/user-attachments/assets/d7af5d75-34aa-45f5-984e-f0964dd64354" />

<img width="1575" height="457" alt="image" src="https://github.com/user-attachments/assets/249fbc99-75bc-4d4a-be71-3f878deb3244" />
<img width="1555" height="272" alt="image" src="https://github.com/user-attachments/assets/56dbb6b7-d993-41f1-9944-e6017908810c" />

Web layer Security list:
<img width="1572" height="617" alt="image" src="https://github.com/user-attachments/assets/8e1a9f4d-c676-4b1d-a895-768372470533" />
<img width="1581" height="282" alt="image" src="https://github.com/user-attachments/assets/89e994be-b075-4fc5-938c-95eab8f7e647" />

App layer security list:
<img width="1567" height="672" alt="image" src="https://github.com/user-attachments/assets/28fc2f91-85ea-457c-b052-3a68e0c942f6" />
<img width="1577" height="276" alt="image" src="https://github.com/user-attachments/assets/86a1b42a-7565-470a-8f69-cb9ca39b044c" />



 2.Step:
ALB:
<img width="1665" height="441" alt="image" src="https://github.com/user-attachments/assets/18c14b4a-4fcf-4fa7-990a-bd754e200624" />

<img width="1572" height="786" alt="image" src="https://github.com/user-attachments/assets/4b4d3205-8f46-40e3-b04e-da397f82c4ed" />

<img width="1537" height="482" alt="image" src="https://github.com/user-attachments/assets/3d59331e-bd01-4e49-992b-f8698ab3c6bf" />
<img width="1552" height="471" alt="image" src="https://github.com/user-attachments/assets/db610f3a-81c5-41c3-93ab-27e345b878d7" />
<img width="1350" height="615" alt="image" src="https://github.com/user-attachments/assets/56243e8b-b2ec-43a8-978e-4c11d68d66bb" />
<img width="1407" height="542" alt="image" src="https://github.com/user-attachments/assets/3b316c63-6277-42a4-b676-8a539b31495d" />


Final output:
<img width="1802" height="861" alt="image" src="https://github.com/user-attachments/assets/e73b40dc-7cb6-4ffc-92b3-33a5ee18be74" />

**Scenario: We have to create one compartment and two sub compartment in OCI with the help of Terracode by using modular approach.**
****A modular Terraform approach is the recommended way to provision resources in Oracle Cloud Infrastructure (OCI) because it makes your code reusable, scalable, and easier to maintain.****
<img width="625" height="686" alt="image" src="https://github.com/user-attachments/assets/8a4d2552-a8fa-4dc8-a33b-ebe11833af88" />


# Steps to create compartment by terraform code with Modular approch

**S1. I have created on tamplate as terra_compartment_tamplate**

<img width="322" height="470" alt="image" src="https://github.com/user-attachments/assets/324f2538-e217-418e-936d-6af8fbef4f4d" />

**S2. Providing OCID of our teanancy where going to create compartment.**
<img width="1820" height="786" alt="image" src="https://github.com/user-attachments/assets/6c214cad-394e-49ae-a3ab-b0fa55c49a51" />
<img width="1430" height="417" alt="image" src="https://github.com/user-attachments/assets/76cb390e-634b-4620-9f96-fb21860d1aa7" />


**S3. Terraform plan is working fine**
```
terraform plan
```
<img width="1396" height="232" alt="image" src="https://github.com/user-attachments/assets/94fe296a-d807-4436-ba3a-289f2ec03250" />
<img width="462" height="220" alt="image" src="https://github.com/user-attachments/assets/e81206b8-0271-4718-bd92-2ab7c5936759" />


**S4. Succesfully creation of parent compartment which is Blinkit:**

````
terraform apply
````
<img width="1127" height="278" alt="image" src="https://github.com/user-attachments/assets/48b60926-2cf0-4f00-b6e1-991d6e1708da" />

<img width="1432" height="290" alt="image" src="https://github.com/user-attachments/assets/2754b3fb-ddc9-48e0-8273-a87c3db53c6e" />


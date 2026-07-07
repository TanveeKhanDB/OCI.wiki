# 1. Issue:
**Unable to download telnet:**

<img width="1862" height="371" alt="image" src="https://github.com/user-attachments/assets/bc366648-dd61-43b3-8192-a6bbfaf68918" />

# Solution:

**I have added below in my egress rule of custom SL**





<img width="1602" height="267" alt="image" src="https://github.com/user-attachments/assets/05c28880-0565-4623-b91e-abe714a40480" />

# 2. Problem:
**Unable to download telent command for instance**

<img width="1918" height="510" alt="image" src="https://github.com/user-attachments/assets/c0ab4b48-017a-4fc4-871e-7b78b53564b9" />


# 3. Issue while creating parent and child compartment via terraform code:
````
terraform apply
````
<img width="1127" height="278" alt="image" src="https://github.com/user-attachments/assets/48b60926-2cf0-4f00-b6e1-991d6e1708da" />

<img width="1432" height="290" alt="image" src="https://github.com/user-attachments/assets/2754b3fb-ddc9-48e0-8273-a87c3db53c6e" />

Solution:I was providing the root tanancy instead of my tanancy:
** Providing OCID of our teanancy where going to create compartment.**
<img width="1820" height="786" alt="image" src="https://github.com/user-attachments/assets/6c214cad-394e-49ae-a3ab-b0fa55c49a51" />
<img width="1430" height="417" alt="image" src="https://github.com/user-attachments/assets/76cb390e-634b-4620-9f96-fb21860d1aa7" />


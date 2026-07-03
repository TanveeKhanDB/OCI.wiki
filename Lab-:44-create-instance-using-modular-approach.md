# Non modular approach
<img width="692" height="378" alt="image" src="https://github.com/user-attachments/assets/ff6aedbc-fa4e-4633-a549-e48b82f3adae" />




# modular approach:
<img width="737" height="587" alt="image" src="https://github.com/user-attachments/assets/3b4ed669-5ef7-4a30-a1e1-c4be371cf5b2" />

<img width="736" height="346" alt="image" src="https://github.com/user-attachments/assets/be1dac68-aba6-42ef-867b-d1d527aac9bd" />

## Requierment:

**We needs to prepare a tamplate which can be used by different teams such as Dev,Test, Prod,UAT to create comupte instance as per their need just passing their requirement to the tamplate**

Steps to perform modular approch in OCI:

S1: Open code editor in OCI.

S2: Create one tamplate which can be used by all the dept `terra_compute_template` which has four files

<img width="363" height="267" alt="image" src="https://github.com/user-attachments/assets/5f7100ff-f423-4e78-8940-e1512d5646aa" />

**provider.tf**
It contains all the OCI related information.

* provider "oci" 
* auth            
* tenancy_ocid    
* user_ocid       
* fingerprint     
* private_key_path 
* region           

<img width="1325" height="596" alt="image" src="https://github.com/user-attachments/assets/b598ea76-d558-4ca4-8a39-dbd641106962" />



**main.tf**
It has all the definition for instance creation.

<img width="946" height="613" alt="image" src="https://github.com/user-attachments/assets/8788da19-bc9a-4db9-933a-3f5fefffe86b" />

**priavate_key.pem**
It has key details for securily connecting with OCI.
<img width="1012" height="653" alt="image" src="https://github.com/user-attachments/assets/00e4bd87-de9c-470d-93a4-93e8fe0c5d58" />


**variable.tf**
It contains all the variable definition which passed the req details to tamplate received by differernt dept such as dev,uat

<img width="1152" height="537" alt="image" src="https://github.com/user-attachments/assets/51d23676-7ced-4efa-969a-7b56cb9eca63" />

Created one folder TK under which 04 more dircory has been created.
<img width="1028" height="662" alt="image" src="https://github.com/user-attachments/assets/12433b0f-3f7a-4771-af03-12e46f09fd06" />


Finallay insatnce has been created:
<img width="1552" height="421" alt="image" src="https://github.com/user-attachments/assets/61565fa4-d412-4ec4-9863-5912f6fcd56d" />


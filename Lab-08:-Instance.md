
***
# What is instance

**Instance is a virtual server in the cloud that provides compute power, offering scalability, flexibility, and cost efficiency compared to traditional physical servers.**

It behaves like a computer/server where you can:

* Install applications
* Run software
* Host websites
* Store and process data

**An instance is created using:**

* 🧠 CPU (OCPU) → processing power ` 1 OCPU=2 Virtual CPU`

* 🧮 Memory (RAM)
* 💾 Storage (Block Volume / Boot Volume)
* 🌐 Network (VCN, Subnet, IP)
* 🖥️ Operating System (Linux/Windows)

<img width="690" height="676" alt="image" src="https://github.com/user-attachments/assets/9d7005be-26b7-422d-ab0f-6b82fdfa328c" />
***


# **Instanse creation in OCI**

`**Step:01**`

Login to the burger menu and select below option 

<img width="872" height="651" alt="image" src="https://github.com/user-attachments/assets/aec2162a-2e2e-4f0e-8ad5-33b6adb536d6" />



`**Step:02**`

Choose the right compartment here I m using Hub_storage_and_compute_compartment and select Create instance option.

<img width="868" height="590" alt="image" src="https://github.com/user-attachments/assets/091d6902-d3d3-4c19-8ce0-1e3239ae57f5" />


`**Step:03**`

 Creating the server(Compute) with following steps:

1. ** * Basic Information**

<img width="187" height="280" alt="image" src="https://github.com/user-attachments/assets/56bc4c47-e7ea-482e-bf61-951fcadadf0e" />

`**Select the Name of Server**`

`**Select the Availability Domain:AD1**`


<img width="1325" height="587" alt="image" src="https://github.com/user-attachments/assets/c559ce78-f602-4bda-b65b-a8dc8e91e650" />

`Capacity type:On-demand capacity`

`FD:OCI select the FD for our instance`

<img width="817" height="672" alt="image" src="https://github.com/user-attachments/assets/20dd228d-1942-48a6-9cb8-e5e4b51f2be3" />

`**Select Img: OS**`
<img width="1135" height="667" alt="image" src="https://github.com/user-attachments/assets/8e344711-4702-4c79-b712-7c99ec02e0b4" />

In the Image section, click Change Image. Select Oracle Linux as the image (it is free in OCI, you can select the image as per your requirement).
We should choose always N-1 version (here 9)(OCI support N-4 level of support)

<img width="900" height="810" alt="image" src="https://github.com/user-attachments/assets/8face7cd-cb9b-44e8-aff7-ed4abd478185" />



Select shape:RAM

<img width="1292" height="730" alt="image" src="https://github.com/user-attachments/assets/d70f23ce-8ec1-4069-a569-b33e225d1cbb" />
<img width="1083" height="567" alt="image" src="https://github.com/user-attachments/assets/42e3b404-d884-451f-97a0-3c2a1b209991" />


2. ** * Security**: Leave as it is.

<img width="1180" height="402" alt="image" src="https://github.com/user-attachments/assets/2b1bb543-ecd8-47c6-8157-d1b1e7002733" />


3. ** *Networking**
<img width="1127" height="770" alt="image" src="https://github.com/user-attachments/assets/ab2cbb29-218c-45b5-8302-be4464aa2f0b" />
<img width="722" height="272" alt="image" src="https://github.com/user-attachments/assets/c22fa18d-0a2a-4b7e-ab95-cfd7d378b6cc" />


4. ** *Storage**:Its a place where image(OS) of Server is going to store like C drive in our laptop:

<img width="1442" height="660" alt="image" src="https://github.com/user-attachments/assets/57499d25-d827-431b-99b9-a261a4dbac6f" />

**Finally our MATANA server is created:**
<img width="1872" height="632" alt="image" src="https://github.com/user-attachments/assets/90a4103c-b9ef-44db-80ab-34ec421b95f1" />


<img width="774" height="816" alt="image" src="https://github.com/user-attachments/assets/86d79ddd-b84f-4687-8ef7-77c9ccd9a13d" />

<img width="1868" height="502" alt="image" src="https://github.com/user-attachments/assets/770be53d-ef86-43f0-a35c-6bf1ad105d73" />

<img width="1718" height="845" alt="image" src="https://github.com/user-attachments/assets/3b6dec29-3edd-4f8d-ad81-8befaceda92d" />

<img width="1782" height="853" alt="image" src="https://github.com/user-attachments/assets/5afd63eb-a917-4854-830f-95c920ea994d" />

<img width="1852" height="628" alt="image" src="https://github.com/user-attachments/assets/6aee2ae4-76ef-445b-b348-27b38853c1d5" />

`**Termination:**`
<img width="1897" height="885" alt="image" src="https://github.com/user-attachments/assets/02fde49a-384c-4e52-849f-a02547fb6864" />

Always choose this option else will be charge for this even the deletion of our instance.

<img width="612" height="218" alt="image" src="https://github.com/user-attachments/assets/022bc2d9-6153-4c36-b861-275c6a99542d" />
<img width="1896" height="812" alt="image" src="https://github.com/user-attachments/assets/802aa9d4-02f9-40ee-9c57-300704e356c1" />
<img width="1580" height="370" alt="image" src="https://github.com/user-attachments/assets/b9aba830-f86f-4999-836c-915f88cf663f" />


***

Download Puttygen as per your laptop configuartion:

Upload pvt key
Now save pvt key (Encrypted formate)
<img width="802" height="572" alt="image" src="https://github.com/user-attachments/assets/caef8538-0cca-4071-8159-083af693446e" />

Go the Instance and choose Public IP to login via Putty

<img width="1172" height="432" alt="image" src="https://github.com/user-attachments/assets/8b2cea47-393f-4f62-900c-2f0a44ee47c6" />

Paste the same in Putty:
<img width="597" height="543" alt="image" src="https://github.com/user-attachments/assets/78209050-dae0-46dd-ac60-4b638140f6f2" />

After uploading the Private key in SSH->Aut option

<img width="807" height="567" alt="image" src="https://github.com/user-attachments/assets/e2868169-d298-408e-8044-943a5d3e6136" />


<img width="797" height="595" alt="image" src="https://github.com/user-attachments/assets/c82a4ee0-d767-44ae-8d81-fccd5e4728b4" />

Will use IP and user name as per our Instance details:
<img width="1057" height="726" alt="image" src="https://github.com/user-attachments/assets/7d4d2902-e6bd-47af-82e3-66b452041e59" />


<img width="760" height="232" alt="image" src="https://github.com/user-attachments/assets/1a081403-9d28-4662-bde3-d77b1135422a" />

Switch to root user:
<img width="507" height="110" alt="image" src="https://github.com/user-attachments/assets/5cd35b17-74ed-462b-b8e7-ec9c841ae4f3" />

TO know the OS version:
<img width="653" height="178" alt="image" src="https://github.com/user-attachments/assets/08d5382f-48dd-4018-9798-a660b65f1042" />







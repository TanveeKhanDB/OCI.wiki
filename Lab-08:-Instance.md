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







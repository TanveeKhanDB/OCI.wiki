# What is API Connectivity & Compute for Object Storage: 

This is the way where we can send the files to OCI bucket via Linux machine. It privilage to work as user by providing user details such as OCID, tanancy details.

<img width="432" height="552" alt="image" src="https://github.com/user-attachments/assets/ecfdb20e-71ac-4d10-84f4-a7d9c26eeac0" />


***

# Steps to perfom API connectivity and storage of file in OCI bucket


 Loing to server via putty

Create a folder and file which is going to save in OCI bucket.

 Downalond all the necessary package to create communication between OCI VM and Linux machine.

Create Confiq file under OCI (as VM is not awar about bucket because its not attacted to VM unlike block volume)

Proive right to Linux machine to behave like user (you) by provide below details
 User OCID
 Tanancy OCID
 Default password: N/A
 Provide server location
 Allow to generate Key

 Map the generated key to the user by choosing the add API Key option under OCI

Connection stablished now we can share the file.


***

**Create a Scritp dir under which .tar file which will save to object bucket.

 `tar -cvf scripts05052026.tar scripts`

<img width="522" height="252" alt="image" src="https://github.com/user-attachments/assets/5b849d27-19e9-4672-9db3-dbed7663471f" />


**Already installed all the required python library:**

`sudo dnf install python3`

`sudo dnf install python3-pip`

`python3 -m pip install oci-cli --upgrade`



<img width="1890" height="467" alt="image" src="https://github.com/user-attachments/assets/16c9ff0c-0b91-4ba1-8542-4596c44daa3e" />

<img width="1915" height="668" alt="image" src="https://github.com/user-attachments/assets/0a4f69ce-e27b-4673-aff5-393eadc52fc6" />
<img width="1909" height="980" alt="image" src="https://github.com/user-attachments/assets/ed97cb3f-8ae9-417d-a80c-9ad3f6385760" />




Add API key to user in console:
<img width="941" height="725" alt="image" src="https://github.com/user-attachments/assets/4cc3d2c5-c093-4867-8f1f-2b5ae0bd2e22" />
<img width="1248" height="310" alt="image" src="https://github.com/user-attachments/assets/ac9eb010-273b-472c-8918-d2e9bf8758aa" />
<img width="1113" height="563" alt="image" src="https://github.com/user-attachments/assets/779a30a0-f495-4c2a-9163-396e41c02750" />




Confiq file inside OCI:
<img width="1633" height="226" alt="image" src="https://github.com/user-attachments/assets/c2556005-ea4e-41f9-81e9-9d1602ca8b65" />

<img width="1247" height="403" alt="image" src="https://github.com/user-attachments/assets/145ecbed-ceee-4537-b644-7acc2c018a14" />












Getting Error while sending .tar file to Object bucket (TK_Bucket1)

`oci os object put -bn TK_bucket1 --file scripts06052026.tar`
<img width="1891" height="197" alt="image" src="https://github.com/user-attachments/assets/27abf34b-5834-4265-a9c6-0ae9a03837df" />




Copy location where Config file will store

User OCI details:
<img width="1919" height="813" alt="image" src="https://github.com/user-attachments/assets/17e735c1-7617-49ce-b5dc-6dfa7b305c28" />

<img width="1091" height="783" alt="image" src="https://github.com/user-attachments/assets/fcd87eb4-1e62-4421-a366-d146284cc33e" />


Tanet OCID
<img width="503" height="53" alt="image" src="https://github.com/user-attachments/assets/7e40c53b-11c4-4026-9db5-74f8e724547b" />

<img width="1918" height="436" alt="image" src="https://github.com/user-attachments/assets/456e05b9-c8da-4c0e-b21a-50845547706b" />

<img width="1567" height="339" alt="image" src="https://github.com/user-attachments/assets/055d6897-176f-4541-abc1-37a0aa88da08" />







Adding Key to user console in OCI:
<img width="1745" height="597" alt="image" src="https://github.com/user-attachments/assets/99157622-7064-4a66-b575-77aafdb6c6c4" />
<img width="1078" height="652" alt="image" src="https://github.com/user-attachments/assets/fea30469-2a44-49d9-b017-d450f12f24cc" />
<img width="1385" height="635" alt="image" src="https://github.com/user-attachments/assets/a9ebd292-597c-45ec-8e96-c8425eb496b5" />


Config file that has been created by Linux terminal:
<img width="1892" height="792" alt="image" src="https://github.com/user-attachments/assets/4c10265e-f59f-4b4a-8e83-f5e4b85e21cc" />


Bucket is connect to Linux terminal, now will share one file to bucket by CLI:



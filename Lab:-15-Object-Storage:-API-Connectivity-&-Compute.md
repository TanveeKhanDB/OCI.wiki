# What is API Connectivity & Compute for Object Storage: 

This is the way where we can send the files to OCI bucket via Linux machine. It privilage to work as user by providing user details such as OCID, tanancy details.

<img width="432" height="552" alt="image" src="https://github.com/user-attachments/assets/ecfdb20e-71ac-4d10-84f4-a7d9c26eeac0" />


***

# Steps to perfom API connectivity and storage of file in OCI bucket


*  Loing to server via putty

* Create a folder and file which is going to save in OCI bucket.

*  Downalond all the necessary package to create communication between OCI VM and Linux machine.

* Create Confiq file under OCI (as VM is not awar about bucket because its not attacted to VM unlike block volume)

* Proive right to Linux machine to behave like user (you) by provide below details
*  User OCID
*  Tanancy OCID
*  Default password: N/A
*  Provide server location
*  Allow to generate Key

*  Map the generated key to the user by choosing the add API Key option under OCI

* Connection stablished now we can share the file.


***

**Create a Scritp dir under which .tar file which will save to object bucket.**

``` 
tar -cvf scripts05052026.tar scripts
```


<img width="522" height="252" alt="image" src="https://github.com/user-attachments/assets/5b849d27-19e9-4672-9db3-dbed7663471f" />


**Already installed all the required python library:**

```
sudo dnf install python3
```

````
sudo dnf install python3-pip
````

````
python3 -m pip install oci-cli --upgrade
````

````
/usr/local/bin/oci setup config
````

<img width="1890" height="467" alt="image" src="https://github.com/user-attachments/assets/16c9ff0c-0b91-4ba1-8542-4596c44daa3e" />

<img width="1915" height="668" alt="image" src="https://github.com/user-attachments/assets/0a4f69ce-e27b-4673-aff5-393eadc52fc6" />
<img width="1909" height="980" alt="image" src="https://github.com/user-attachments/assets/ed97cb3f-8ae9-417d-a80c-9ad3f6385760" />







<img width="503" height="53" alt="image" src="https://github.com/user-attachments/assets/7e40c53b-11c4-4026-9db5-74f8e724547b" />

**User OCI details:**

<img width="1919" height="813" alt="image" src="https://github.com/user-attachments/assets/17e735c1-7617-49ce-b5dc-6dfa7b305c28" />

<img width="1091" height="783" alt="image" src="https://github.com/user-attachments/assets/fcd87eb4-1e62-4421-a366-d146284cc33e" />



<img width="1918" height="436" alt="image" src="https://github.com/user-attachments/assets/456e05b9-c8da-4c0e-b21a-50845547706b" />

<img width="1567" height="339" alt="image" src="https://github.com/user-attachments/assets/055d6897-176f-4541-abc1-37a0aa88da08" />

**Add API key to user in console:**

<img width="1745" height="597" alt="image" src="https://github.com/user-attachments/assets/99157622-7064-4a66-b575-77aafdb6c6c4" />

<img width="941" height="725" alt="image" src="https://github.com/user-attachments/assets/4cc3d2c5-c093-4867-8f1f-2b5ae0bd2e22" />
<img width="1575" height="683" alt="image" src="https://github.com/user-attachments/assets/84922849-ffe1-4d64-95e1-9773fce96b1d" />

<img width="1398" height="372" alt="image" src="https://github.com/user-attachments/assets/de137d39-c4f3-43e8-a30a-96bd71d8d9bd" />



**Confiq file inside OCI Vs CLI:**

<img width="1057" height="397" alt="image" src="https://github.com/user-attachments/assets/25d8e47f-d922-4204-8017-9d41d90482df" />
<img width="1756" height="247" alt="image" src="https://github.com/user-attachments/assets/4ceb5b67-1a52-457a-b7bb-dc560959926a" />













**Send file to object store via CLI**

```
oci os object put -bn TK_bucket1 --file scripts01012024.tar
```


<img width="1493" height="650" alt="image" src="https://github.com/user-attachments/assets/beed369e-9eec-4eed-8286-60409d3a52c3" />






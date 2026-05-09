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

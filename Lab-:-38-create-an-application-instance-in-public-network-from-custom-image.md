# What is custom img in OCI

**In Oracle Cloud Infrastructure (OCI), a Custom Image is a snapshot of a configured virtual machine (Compute Instance) that you save and reuse to create new instances.**


Example

Suppose you have a server with:

* Oracle Linux installed
* Apache web server configured
* Application code deployed
* Security settings and patches applied

Instead of configuring every new server from scratch, you create a Custom Image of that server and launch new instances from it.

**Benefits of Custom Images**

`Faster Deployment`
New servers are created with all software and settings already installed.

`Consistency`
Every server has the same configuration, reducing setup errors.

`Time Savings`
No need to repeatedly install packages or configure applications.

`Disaster Recovery`
Quickly recreate a server if the original instance fails.

`Scalability`
Easily launch multiple identical servers for load balancing or high availability.


**Workflow**


<img width="268" height="143" alt="image" src="https://github.com/user-attachments/assets/caa6b65c-7cea-400a-be89-b08582df61a8" />


# What is hardened server in OCI

A hardened server is a server that has been securely configured and optimized to reduce vulnerabilities and protect against unauthorized access or attacks. In OCI, hardening is commonly performed before creating a custom image so that all future instances inherit the same secure configuration.
# **Step to create custom img for resuce in OCI:**


`Step:01`

Prior to creating a custom image, ensure that all necessary applications, software packages, and system configurations are installed and properly set up on the source instance. This guarantees that any new instance launched from the custom image will have the same pre-configured environment, minimizing manual configuration efforts and ensuring consistency across all deployments.


````
sudo yum install -y curl zip telnet httpd
````

**It will install the req software in our existing instance (Master_Server)**

<img width="1447" height="1015" alt="image" src="https://github.com/user-attachments/assets/9b35cc06-7c0d-490f-ae3f-22265da989ba" />
<img width="1305" height="1017" alt="image" src="https://github.com/user-attachments/assets/b2a7ffc8-684c-4ab9-9bc6-f4a620d398cb" />


**Verfiy the installed application:**

```
yum list installed httpd curl telnet unzip firewalld
```

**It will show all the insatalled packed in our existing instance.**

<img width="1900" height="227" alt="image" src="https://github.com/user-attachments/assets/2dca82dc-5b28-4903-8914-04ffb5099c87" />

`Step:02`

Creating custome img from the existing instance via OCI Console:
<img width="1866" height="502" alt="image" src="https://github.com/user-attachments/assets/bc6651d0-63b2-4bbf-a153-893e546a10a5" />

<img width="1857" height="857" alt="image" src="https://github.com/user-attachments/assets/88e3525d-c649-48d0-b59b-6692baf8ab0c" />

<img width="1882" height="790" alt="image" src="https://github.com/user-attachments/assets/00f2a7a2-cc9d-4774-b0f5-e906b4e0f058" />
<img width="1432" height="477" alt="image" src="https://github.com/user-attachments/assets/39ccdb4a-de81-4879-ac17-da489b6db6cd" />

Note: While creating img insance will not be available for that moment later on it will back to online

`Step:03` 
Creating a new instance Derived_Server using the custom img:
<img width="1891" height="806" alt="image" src="https://github.com/user-attachments/assets/bae3f9b0-beb4-4aa9-9cc9-9db29ecbf6c3" />

<img width="1372" height="842" alt="image" src="https://github.com/user-attachments/assets/9599d8d8-e259-4e6e-b70f-27e3eabcb329" />
<img width="712" height="497" alt="image" src="https://github.com/user-attachments/assets/ad88282e-8694-4335-aa44-bbc6ffcb8898" />


`Step:04` 
Checing if all the pre install software packeg is availble in new (Derived_Server) 

Login into Derived_Server via putty and run below command

```yum list installed httpd curl telnet unzip firewalld```


<img width="1746" height="608" alt="image" src="https://github.com/user-attachments/assets/f9e281e2-3460-4b91-98e3-c3f044d8af04" />
Result: Both Master_Server and Derived_Server have same softeware package.
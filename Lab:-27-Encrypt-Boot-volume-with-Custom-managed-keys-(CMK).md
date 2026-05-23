# Encrypt Boot volume with Custom managed keys

“Encrypt boot volume with customer-managed keys” means the operating system disk (boot volume) of a virtual machine or server is encrypted using encryption keys that we can control, instead of keys fully managed by the cloud provider.

**Usage:**

* Better security control
* Meet compliance requirements
* Ability to revoke access by disabling keys
* Audit key usage

**Encryption of boot volume can be done in two way.**

`At the creation of boot volume`

`After creation of boot volume`


***
# Steps to perform Boot volume with CMK in OCI.

<img width="1840" height="701" alt="image" src="https://github.com/user-attachments/assets/6b2f91fd-5893-468d-823f-3f59b0044b5c" />

<img width="1267" height="828" alt="image" src="https://github.com/user-attachments/assets/d520d159-3109-461e-b7bb-5ae1e0b7a23a" />

<img width="1515" height="782" alt="image" src="https://github.com/user-attachments/assets/3f9c8182-8831-48f8-98df-fb2f47e5a1b5" />


<img width="1537" height="737" alt="image" src="https://github.com/user-attachments/assets/653636a9-39b1-48a3-81c9-fb2f536ba8bc" />

`Getting error`: As two service also needs permission to communicate with each other hence below mentioned policy need to assing.

`allow service blockstorage to use keys in compartment Hub_storage_and_compute_compartment`

<img width="1526" height="707" alt="image" src="https://github.com/user-attachments/assets/2f942cff-f715-4fc7-a4ad-3117031ecf88" />

<img width="1601" height="622" alt="image" src="https://github.com/user-attachments/assets/293c13c1-3236-48cc-a652-cb453cb6c944" />


<img width="1796" height="750" alt="image" src="https://github.com/user-attachments/assets/0d7b8476-04ed-4c6e-9df5-4ffbd5f4703d" />

<img width="1127" height="852" alt="image" src="https://github.com/user-attachments/assets/e94ec7cb-7f48-4de4-a991-1a885b1baaa2" />


`Its changed to oracle manage key to Custome manage key`



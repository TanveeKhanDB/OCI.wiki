# Definition:

**Encrypt Object Storage with customer-managed keys” means files stored in object storage (like images, videos, backups, documents) are encrypted using encryption keys that you control, instead of keys fully managed by the cloud provider.**

**Encryption of object storage can be done in two way.**


1. `At the creation of object storage (bucket)`


1. `After creation of  object storage (bucket)`

***

# 1. Steps to perform Encrypt of Object storage with Custom managed Keys while creation:

<img width="1810" height="706" alt="image" src="https://github.com/user-attachments/assets/310915e2-76c0-4e40-8ded-8722141add92" />

<img width="1367" height="568" alt="image" src="https://github.com/user-attachments/assets/c479375d-ae41-4326-a0f1-130aee3b0d1c" />

<img width="1142" height="737" alt="image" src="https://github.com/user-attachments/assets/734d7df1-b57e-44e8-a0d2-e0f60af2f129" />

<img width="1842" height="692" alt="image" src="https://github.com/user-attachments/assets/5e7e1e9a-0c92-481d-8871-f86356ef9e0d" />

<img width="837" height="95" alt="image" src="https://github.com/user-attachments/assets/919d5b46-546c-4eda-a416-7d3b83c62dac" />

`Getting error:` **As two service also needs permission to communicate with each other hence below mentioned policy need to assing.**

```
Allow service objectstorage-eu-frankfurt-1 to use keys in compartment Hub_storage_and_compute_compartment
```

<img width="1891" height="805" alt="image" src="https://github.com/user-attachments/assets/be1ae05d-e2e5-4681-aa18-0e4df132e7be" />

<img width="1910" height="551" alt="image" src="https://github.com/user-attachments/assets/593f1a79-ae5e-4009-92e3-c6c8a31fe1a8" />
<img width="1597" height="778" alt="image" src="https://github.com/user-attachments/assets/ec7ff823-4772-4d0b-85e3-5cdf361e84a8" />


# 2.Steps to perform Encrypt of Object storage with Custom managed Keys after creation:


<img width="1907" height="885" alt="image" src="https://github.com/user-attachments/assets/55038e91-1ef4-4681-94d0-4a9a6bb48311" />
<img width="1508" height="795" alt="image" src="https://github.com/user-attachments/assets/d56946da-1a1a-4904-99f5-a61c80f4a12a" />

<img width="1607" height="850" alt="image" src="https://github.com/user-attachments/assets/ae8de050-58cc-461c-b1dd-355e6eb6131e" />


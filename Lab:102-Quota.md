# What is Quota in OCI:

**Compartment Quota is a cap that tenancy administrators set to control how much of a supported resource type a compartment can use.**
**It allows administrators to define a maximum limit for supported resources such as:**

* Compute OCPUs
* Memory
* Storage
* Other supported OCI resources

**Usage**

* `Governance`: you decide how much each compartment can consume.
* `Cost control`: capping billable resources keeps spend predictable.
* `Runaway protection`: one team or script can’t use up the whole tenancy’s capacity.
* `Environment control`: dev, test and prod compartments can have different caps.

<img width="895" height="355" alt="image" src="https://github.com/user-attachments/assets/60548379-0364-4461-acad-d84d02f2dbeb" />

<img width="1202" height="556" alt="image" src="https://github.com/user-attachments/assets/003edc3d-8978-452c-ba2c-8e815cc6c749" />
<img width="1110" height="626" alt="image" src="https://github.com/user-attachments/assets/50f0d9ec-d128-4942-98c3-0456c4f298ac" />


## Step by step process to set quota for a specific compartment:

**Step:1**
<img width="1275" height="751" alt="image" src="https://github.com/user-attachments/assets/38b2d130-2284-4052-8e6b-62a8d65ab7a1" />

**Step:2**

<img width="922" height="387" alt="image" src="https://github.com/user-attachments/assets/fc715871-6629-4b9e-a470-49f643fe0e51" />

```
set compute-core quota standard-e5-core-count to3 in compartment Test-Compartment
```


**Step:03**

<img width="942" height="577" alt="image" src="https://github.com/user-attachments/assets/84aa048f-81ef-4c76-a995-4fe839201e7a" />


**Step:04**

<img width="1502" height="562" alt="image" src="https://github.com/user-attachments/assets/c8f77325-474c-4173-a5f4-6ebc1d4897ad" />


**Step:05 Validation**
<img width="1877" height="572" alt="image" src="https://github.com/user-attachments/assets/f8797145-08a7-4683-ab5d-6cc3d19808fd" />

## Observation:
**1. If any VM with same configuration is active but in stop stage will also consider under limitaion. That is why it thorwing error while creating new on when exting VMs is not active.**

<img width="1472" height="147" alt="image" src="https://github.com/user-attachments/assets/c5b33009-aab6-4343-a9ff-66bb43cf4891" />


**2.Quota policy does not consider to the existing resource so if you have same configuration already later you create this policy will not consider old one.**

**So I have create quota policy post creation of below mentioned VMs.**


[HUB_PUB_VM](https://cloud.oracle.com/compute/instances/ocid1.instance.oc1.iad.anuwcljtc5s3ivicwzdet24mh2nmgbddumvmweeiixvvkmzx475ineh4k2pq)


[Bastion_instance](https://cloud.oracle.com/compute/instances/ocid1.instance.oc1.iad.anuwcljsc5s3iviccdpfaxvzbxru4xzijd53cji7a7kxwrkeud4v2a2pedaa)

**Still it allowed to create two more VMs Dev_Instance and Production_VM**
<img width="1557" height="347" alt="image" src="https://github.com/user-attachments/assets/bd45bd99-1e16-4115-9336-d9e62679839f" />



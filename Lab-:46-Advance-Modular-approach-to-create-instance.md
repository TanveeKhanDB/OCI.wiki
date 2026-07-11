# Advance Modular approach to create instance

**In this approch instead of writing all your Terraform code in one big file, you break it into reusable, independent modules — just like building with LEGO blocks. Each module does one job, does it well, and can be reused across Dev, UAT, and Prod environments without rewriting code.**

**Advanced Modular Approach is simply breaking your Terraform code into specialist teams (modules) — just like a construction project where separate contractors handle foundation, electrical, and plumbing — and the root module is the project manager who provides direction to all the team and  coordinates with them all.**

<img width="821" height="186" alt="image" src="https://github.com/user-attachments/assets/655b820b-2271-4193-8a42-40b542bba70f" />

**Folder structure — this is what it looks like on disk:**

<img width="742" height="612" alt="image" src="https://github.com/user-attachments/assets/9326bc30-5a07-4f95-8d2a-ed71e5a6f0c6" />

# Step 1 — create network first
```
module "network" {
source         = "./modules/network"
  vcn_cidr       = "10.0.0.0/16"
compartment_id = var.compartment_id
  region         = var.region
}
```

# Step 2 — create security using network output

```
module "security" {
  source         = "./modules/security"
  vcn_id         = module.network.vcn_id
  compartment_id = var.compartment_id
}
```
# Step 3 — create compute using both outputs
```
module "compute" {
  source            = "./modules/compute"
  subnet_id         = module.network.subnet_id
  security_list_id  = module.security.security_list_id
  compartment_id    = var.compartment_id
  instance_shape    = "VM.Standard.E4.Flex"
  display_name      = "my-oci-instance"
}
```

<img width="658" height="631" alt="image" src="https://github.com/user-attachments/assets/047a512b-52e0-4c5f-82ef-b21293bc6913" />

# What is map in terraform:
****In Terraform, a map is a core structural unordered collection type that stores data as key-value pairs, where each key is a unique string and maps to a value.****
# Terraform:

* **Terraform is an open-source Infrastructure as Code (IaC) tool by HashiCorp that lets you define, provision, and manage cloud infrastructure using simple configuration files (.tf files) instead of manually clicking through a console.**

* **Terraform turns your OCI infrastructure into version-controlled, repeatable, automated code — eliminating manual effort, human error, and configuration drift permanently.**

* **Terraform is a constructive and distructive language it can create and terminate Infrastructure however resource management is not possible by this language.**

##  Example — create an OCI VCN with Terraform
<img width="575" height="198" alt="image" src="https://github.com/user-attachments/assets/83f7aee8-4ce9-410a-a0e2-c37a1cf1baeb" />

## Terraform core workflow
<img width="613" height="567" alt="image" src="https://github.com/user-attachments/assets/c6da26bd-85a0-4ac1-8a83-a61d430a9d64" />


## Terraform in OCI

OCI has an official Terraform provider, meaning you can write code to create and manage any OCI resource — VCNs, subnets, compute instances, databases, load balancers, policies — automatically and repeatedly.

Key Benefits in OCI specifically:

* Provision entire OCI environments — network, compute, storage — in minutes
* Manage OCI Resource Manager (Oracle's native Terraform service) directly from the Console
* Reuse modules across projects — write once, deploy anywhere
* Enforce governance — infrastructure reviewed like code before it goes live


<img width="742" height="417" alt="image" src="https://github.com/user-attachments/assets/38cb11e7-81a2-48ab-b1cc-0b961ccb8080" />


# Stack

**In OCI (and Terraform generally), a Stack is a collection of Terraform configuration files (.tf) bundled together as a deployable unit. Think of it as a "package" of infrastructure code that OCI's Resource Manager can run, track, and manage — including its state. One Stack = one environment's complete infrastructure definition.**

**A Stack is your infrastructure in a zip file — OCI Resource Manager unpacks it, runs it, tracks its state, and lets you update or destroy it cleanly at any time.**

**The real power of a Stack over raw Terraform is that OCI Resource Manager handles the state file for you — no S3 bucket, no manual backend config, no team conflicts. It just works, natively, inside the console.**

## Key Points:
<img width="631" height="276" alt="image" src="https://github.com/user-attachments/assets/b759d404-e140-466c-bca1-276faf5b1232" />

## What is a Terraform Stack in OCI
<img width="606" height="407" alt="image" src="https://github.com/user-attachments/assets/7db81a95-9e1f-4659-a05e-81774d0940ee" />

## Terraform Stack lifecycle in OCI
**Here is the lifecycle — how you go from writing a Stack to a fully running OCI environment, step by step**

<img width="627" height="337" alt="image" src="https://github.com/user-attachments/assets/b1caa965-bfd6-4245-9f8b-33c27501ebc5" />


# Introduction:

In Oracle Cloud Infrastructure, these concepts are mainly used in:

* Database migration
* Data Guard
* Replication
* Connectivity between systems
<img width="480" height="522" alt="image" src="https://github.com/user-attachments/assets/9017cb87-5a21-48b3-86d0-47b689474b7b" />

The idea is based on whether both systems are the same type or different types.

# Heterogeneous keys pair
Both source and target systems use:

Same database type
Same technology/environment

Example:

`Oracle DB → Oracle DB`

<img width="257" height="221" alt="image" src="https://github.com/user-attachments/assets/f55cf1e4-8ebc-482e-bb47-d4cf8ee7c98d" />

**Real OCI Example**
Oracle DB on-premises → Oracle Autonomous Database in OCI
Oracle Linux VM → Oracle Linux VM

***

# Homogeneous key pair

Source and target systems are:

* Different database types
* Different technologies/platforms

**Example**:

`MySQL → Oracle DB`

`SQL Server → Oracle DB`

**Features**
* Requires data transformation
* More complex
* Compatibility handling needed
* Used during cross-platform migration

<img width="302" height="206" alt="image" src="https://github.com/user-attachments/assets/cf3fba9e-5a1f-4af1-8405-243567b601f9" />

***


#  Heterogeneous keys pair vs homogeneous key pair

<img width="680" height="602" alt="image" src="https://github.com/user-attachments/assets/81462906-1c52-46ec-82d1-0d84cde60ebd" />
<img width="670" height="491" alt="image" src="https://github.com/user-attachments/assets/79d5f606-c58c-4297-a4af-42b51b5fb88b" />


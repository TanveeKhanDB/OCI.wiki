# Disaster Recovery (DR)

It is the plan for restoring an application and its data after a serious outage. The recovery location might be another OCI region or, in a multi-cloud design, another cloud provider.

Its the plan and infrastructure that lets your systems survive and recover from a major failure (region outage, ransomware, hardware loss) with minimal downtime and data loss.

Before choosing a design, decide two targets:

•	**RTO — Recovery Time Objective**: How long can the application be unavailable? If the target is one hour, the team aims to restore service within one hour. 

•	**RPO — Recovery Point Objective**: How much recent data can the business afford to lose? If the target is five minutes, the recovered data should ideally be no more than five minutes behind. 



In OCI context: this maps directly to Data Guard (database DR), cross-region Object Storage replication, Traffic Management Steering Policies (DNS failover), and the Warm Standby / Pilot Light / Active-Active patterns we discussed earlier for hub-and-spoke architectures.

<img width="786" height="370" alt="image" src="https://github.com/user-attachments/assets/dc1c3cbb-940a-49f7-b343-882114262647" />

# Type of DR.

**DR strategies fall into two groups**: the cloud-native cost/speed spectrum (4 types), and deployment models describing where DR lives.

<img width="871" height="480" alt="image" src="https://github.com/user-attachments/assets/90481dfc-2eb9-40a5-b488-67036e5993db" />

<img width="627" height="716" alt="image" src="https://github.com/user-attachments/assets/9740ebe4-a9ee-4f6c-aa3b-7a572309d5b6" />

**How to actually choose — 3-question rule:**

**How long can the business survive being down?** → sets your RTO target
**How much data can you afford to lose?** → sets your RPO target
**What's the budget vs criticality trade-off?** → picks your point on the spectrum

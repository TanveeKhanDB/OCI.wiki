# Disaster Recovery (DR)

It is the plan for restoring an application and its data after a serious outage. The recovery location might be another OCI region or, in a multi-cloud design, another cloud provider.
Before choosing a design, decide two targets:
•	**RTO — Recovery Time Objective**: How long can the application be unavailable? If the target is one hour, the team aims to restore service within one hour. 
•	**RPO — Recovery Point Objective**: How much recent data can the business afford to lose? If the target is five minutes, the recovered data should ideally be no more than five minutes behind. 



# Datadog with OCI


**Datadog is a third-party (not OCI-native) observability and monitoring platform that unifies metrics, logs, and traces from OCI alongside AWS, Azure, on-prem, and 750+ other technologies — all in one dashboard. It's available on Oracle Cloud Marketplace as an official Oracle-partnered integration.**

Important distinction: Datadog isn't built into OCI — it's an external SaaS platform you connect to your OCI tenancy via Service Connector Hub, which forwards your OCI metrics and logs out to Datadog.

<img width="892" height="87" alt="image" src="https://github.com/user-attachments/assets/abc8fc5c-81c7-4ffe-adf5-940dfd12fa26" />


## Usage / What it does

**Unified multi-cloud view** — monitor OCI Compute, load balancers, databases, and more alongside AWS/Azure/on-prem in a single pane of glass

**Auto-discovery** — automatically detects new OCI resources and compartments, no manual reconfiguration as infrastructure grows

<img width="1915" height="821" alt="Datadog and OCI integration workflow" src="https://github.com/user-attachments/assets/953948e1-5a41-429a-8b53-827572469bcc" />


**Deep agent-based metrics** — installing the Datadog Agent on Compute instances unlocks sub-second CPU/memory/disk metrics, process-level visibility, and distributed tracing

**Specialized dashboards** — GPU monitoring (for AI/ML workloads), Database Monitoring, Cloud Cost Management, Cloud SIEM

## The problem it solves (why not just use OCI's native monitoring?)

If you only use OCI Monitoring/Logging Analytics, it works great — but only within OCI. The moment your company runs a hybrid or multi-cloud setup (which most enterprises do), you end up with separate dashboards for OCI, AWS, Azure, and on-prem, making root-cause correlation across services slow and manual during an incident. Datadog exists specifically to close that gap.

# Steps to connect OCI with DATADOG:

**Step:1 Login to Datadog site and create free account which will be applicable for 15 days.**

```
https://www.datadoghq.com/
```

<img width="1702" height="562" alt="image" src="https://github.com/user-attachments/assets/41cb6b54-eaa3-477b-8407-ddf277440bb9" />
<img width="647" height="847" alt="image" src="https://github.com/user-attachments/assets/731d011c-f27b-404b-8ad0-69424a781781" />
<img width="810" height="402" alt="image" src="https://github.com/user-attachments/assets/06220fcb-59ea-4838-9528-b7af2a48a2ec" />
<img width="1682" height="891" alt="image" src="https://github.com/user-attachments/assets/71c43530-5a81-46c5-bc3c-cde34427bb1e" />
<img width="1567" height="652" alt="image" src="https://github.com/user-attachments/assets/54c09c43-e8f1-4197-aaea-941e67a6db52" />
<img width="1710" height="497" alt="image" src="https://github.com/user-attachments/assets/57ded091-b9c4-4e66-b5f5-5d92509517c1" />

Fill all these below mentioned details and save the Keys it will not appear again:
<img width="1276" height="756" alt="image" src="https://github.com/user-attachments/assets/0d7e8778-c25a-4245-9134-a497528318ec" />

**Step:02 It will create Job stack in OCI:**
<img width="1886" height="572" alt="image" src="https://github.com/user-attachments/assets/6ae0cb45-eb54-4065-9dc6-435ced640011" />
<img width="1237" height="735" alt="image" src="https://github.com/user-attachments/assets/6da9f738-192b-4fe3-844f-e1fbcf8c489f" />
<img width="1046" height="772" alt="image" src="https://github.com/user-attachments/assets/10251ca6-1d85-4c01-be7c-c185ef8f63ea" />
Once done with these will get confirmation email form Oracle:
<img width="1127" height="677" alt="image" src="https://github.com/user-attachments/assets/5cc0d18e-9fe4-43fb-8191-4aa830f02993" />


**Step:03 Once job request done and logs created go back and check in Datadog its showing connect with my tanancy:**
<img width="1297" height="792" alt="image" src="https://github.com/user-attachments/assets/be48e0b0-8a04-43a7-b54f-81f410662233" />

<img width="1876" height="875" alt="image" src="https://github.com/user-attachments/assets/2e1c343d-c202-473e-8020-c45173d79430" />



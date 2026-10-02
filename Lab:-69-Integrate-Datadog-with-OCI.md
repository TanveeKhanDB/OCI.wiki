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


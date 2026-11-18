```mermaid
flowchart LR
  subgraph AZ["☁️ Microsoft Azure - East US"]
    direction LR
    VM["🖥️ To-OCI-VM<br/>Azure_Subnet<br/>172.16.0.0/24"]
    HUB["🌐 Azure_Hub_Network<br/>VNet 172.16.0.0/16"]
    VNG["🧱 To-OCI-VNG<br/>Virtual Network Gateway<br/>GatewaySubnet<br/>172.16.1.0/24"]
    ER["📍 To-OCI-ExRT<br/>ExpressRoute Circuit<br/>1 Gbps - Local SKU"]
    VM --> HUB --> VNG --> ER
  end

  IC{{"🤝 Oracle - Microsoft Interconnect<br/>Washington DC / Ashburn<br/>BGP Primary + Secondary"}}

  subgraph OCI["🔴 Oracle Cloud - US East Ashburn"]
    direction LR
    FC["⚡ To-Azure-FC<br/>FastConnect Virtual Circuit<br/>Private - 1 Gbps"]
    DRG["🔀 Dynamic_Routing_Gateway<br/>DRG"]
    SUB["🌐 Subnet<br/>VCN 10.0.0.0/16"]
    INST["🖥️ Instance<br/>OCI VM"]
    FC --> DRG --> SUB --> INST
  end

  ER <--> IC <--> FC

  classDef node fill:#ECECFF,stroke:#9370DB,color:#1F2933;
  class VM,HUB,VNG,ER,FC,DRG,SUB,INST,IC node;
```
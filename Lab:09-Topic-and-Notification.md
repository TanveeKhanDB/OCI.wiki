# Topic 
**A Topic is like a communication channel or message hub.**

Topic = place where messages are sent

You publish messages to a Topic

Topic distributes messages to all subscribers

# Notification 

**A Notification is an alert message sent to users when something happens.**

**Simple Analogy**
Think of WhatsApp Broadcast Group:

`Group = Topic`

`Members= Subscriptions`

`Message sent = Notification`


**👉 You send once → everyone receives**

`Event/Alarm → Topic → Subscriptions → Notification delivered`

<img width="1318" height="670" alt="image" src="https://github.com/user-attachments/assets/06ab356e-f1d5-4244-8fe6-996420165c35" />

**⚙️ Real OCI Example**

`Scenario: Server Monitoring`

`Create Topic → Server-Alerts`


Add subscriptions:

Dev team email

Admin phone

Create Alarm:

CPU > 80%


👉 When CPU crosses threshold:

Alarm triggers

Message goes to Topic

Topic sends alerts to all subscribers

***

**Summary**
**Topic is a message channel, and Notifications are messages delivered to subscribers when events or alarms publish to that topic.**


***

# **Step by step process to create Topic and Noticiation in OCI**

`S1 `


<img width="1062" height="675" alt="image" src="https://github.com/user-attachments/assets/8fb51f75-b257-474f-a720-a8aedca71744" />

`S2`

<img width="1255" height="460" alt="image" src="https://github.com/user-attachments/assets/c4008497-5232-4271-bec7-bd3ca3a3961e" />


`S3`

**.Give name to the Topic-> proivde discription,->Chooes root compartment always**

<img width="927" height="366" alt="image" src="https://github.com/user-attachments/assets/3a65126b-b6c8-442d-9b2d-2e046b1c475d" />

`S4`

<img width="1565" height="826" alt="image" src="https://github.com/user-attachments/assets/86b66bab-5aa1-47b4-b80f-48d0a3c0b8eb" />

`S5`

<img width="1025" height="341" alt="image" src="https://github.com/user-attachments/assets/bd10b54d-873a-4855-8f90-2c116ba3a4e8" />

<img width="1862" height="568" alt="image" src="https://github.com/user-attachments/assets/5fad85e1-8f1d-4d53-a9b6-cd6fd0e783bb" />


`S6`

<img width="772" height="657" alt="image" src="https://github.com/user-attachments/assets/fa9380a4-4f20-4d06-ba61-b40c0c15b87f" />

<img width="713" height="865" alt="image" src="https://github.com/user-attachments/assets/727bebd1-662f-4826-95b3-85b3ab7d146f" />

`Final step`

<img width="1893" height="705" alt="image" src="https://github.com/user-attachments/assets/7b6c8c15-4cde-468d-abbf-58fc79785796" />





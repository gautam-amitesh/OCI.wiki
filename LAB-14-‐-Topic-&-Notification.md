# Notifications

In _OCI_ **Notifications service** is a _publish-subscribe_ (pub/sub) messaging service which is designed to broadcast messages (alerts & data) about your cloud resources to all active subscriptions and by using _alarms, event rules, and connectors_ you can get human-readable messages through supported endpoints, including _email and text messages_ (SMS). You can automate tasks through custom **_HTTPS endpoints_** and **_OCI Functions_** also you can directly publish messages. In short we can say it is used to set up communication channels for publishing messages using **_topics_** and **_subscriptions_**.

## Navigate to Notifications service in OCI

```
Navigation menu > Developer Services > Notifications (under Application Integration)
```

## Topics

A **_topic_** is a communication channel for sending **_messages_** to its **_subscriptions_**. A topic can have zero, one, or multiple subscriptions that are notified whenever a message is published to a topic.

### Creating Topic

1. On the **_Notifications_** page navigate to **_Topics_** section and click `Create topic`

   <img width="1917" height="577" alt="image" src="https://github.com/user-attachments/assets/9b54abd0-3ca7-4c91-8de6-099d1b5c5143" />

2. On the **_Create topic_** page enter **_Topic Name_** & **_Description_**

   <img width="1108" height="300" alt="image" src="https://github.com/user-attachments/assets/a8b1d33d-a387-4770-a717-9af6c73ac8a9" />

3. Select the compartment where the people who need to manage it already have access

   <img width="1012" height="243" alt="image" src="https://github.com/user-attachments/assets/47e4bdd9-163d-47b6-bf58-e1ee83dd7042" />
   
4. Click `Create` at the bottom right corner

   <img width="417" height="91" alt="image" src="https://github.com/user-attachments/assets/db4b1a77-c74c-4656-902a-0045ee82eba6" />

## Subscriptions

A subscription is an endpoint for a topic. Published messages are sent to each subscription for a topic.

### Creating Subscription

1. On the **_Notifications_** page navigate to **_Subscriptions_** section and click `Create subscription`

   <img width="1917" height="547" alt="image" src="https://github.com/user-attachments/assets/b00be501-4585-4a59-a29b-79e21541842b" />

2. On the **_Create subscription_** page select **_Subscription topic_**

   <img width="1107" height="292" alt="image" src="https://github.com/user-attachments/assets/b3b29372-bf22-498b-92b1-b4327e5bb4ed" />

3. Select **_Protocol_** and fill the details accordingly

   <img width="1111" height="227" alt="image" src="https://github.com/user-attachments/assets/31451e37-48eb-4bc2-88fa-160136fb3f19" />

4. Click `Create` at the bottom right corner

   <img width="421" height="83" alt="image" src="https://github.com/user-attachments/assets/a504eedc-5c6b-4f93-ad61-24139d87febb" />

5. After creating you will be redirected back to **_Subscriptions_** page here you will see the subscription is created but **_State_** will be shown _Pending_ so you need to confirm the subscription by the email you received from Oracle and after confirming **_State_** will be shown `Active`

   <img width="1902" height="570" alt="image" src="https://github.com/user-attachments/assets/d944a81e-67eb-4d95-a79e-307cb52a45dd" />

   <img width="600" height="657" alt="image" src="https://github.com/user-attachments/assets/eed101ef-b292-4712-9391-e31aedb0d2a4" />

   <img width="712" height="872" alt="image" src="https://github.com/user-attachments/assets/16347967-de9f-4822-9eca-8d097b85af10" />

   <img width="1917" height="581" alt="image" src="https://github.com/user-attachments/assets/bd1204c7-1795-4cdb-a7db-60ec1b9da1f2" />

# Performance Monitoring of Instance and Alerting for CPU & Memory High Utilization

* Navigate to **_Alarm Creation_** via **_Observability & Management_** menu

```
Navigation menu > Observability & Management > Alarm Definitions (under Monitoring) > Create alarm
```

<img width="1917" height="561" alt="image" src="https://github.com/user-attachments/assets/5e70bfc6-a34c-4d13-9bbb-61e8855429a7" />

***

* Navigate to **_Alarm Creation_** via **_Compute_** menu

```
Navigation menu > Compute > Instances > instance details (eg. bastion-server1) > Monitoring > CPU/Memory Utilization > Actions
```

<img width="1547" height="912" alt="image" src="https://github.com/user-attachments/assets/1b190d1d-6381-420c-80ef-d3814c9c74cb" />

## Creating Alarm for CPU Utilization (A typical alarm threshold is 90 percent.)

1. Write **_Alarm name_** and **_Alarm summary_**

   <img width="1206" height="297" alt="image" src="https://github.com/user-attachments/assets/4adba531-373e-4cb1-854d-af7d2d7edb5e" />

2. Select preferred **_Creation mode_** currently I go with `Basic mode`

   <img width="1608" height="201" alt="image" src="https://github.com/user-attachments/assets/e8100714-3850-4c21-99f5-3e1c613140c9" />

3. In **_Metric description_** select `Compute compartment` & `Interval`

   <img width="1055" height="692" alt="image" src="https://github.com/user-attachments/assets/b87013b2-bcdb-4d8c-846d-f087d66b81bb" />

4. In **_Trigger rule_** select `Operator`, `Value`, `Trigger delay minutes`, `Alarm severity`, and `Alarm body`

   <img width="1520" height="710" alt="image" src="https://github.com/user-attachments/assets/09c6b4d7-4b6f-4a3f-90bd-c9e187e866b0" />

5. To add additional **_Trigger rule_** click on `Add aditional trigger rule` and when done click `Next`

   <img width="383" height="120" alt="image" src="https://github.com/user-attachments/assets/94580048-2c23-4674-a2ce-5cf66bc05356" />

   <img width="1890" height="90" alt="image" src="https://github.com/user-attachments/assets/610e2a90-fcc1-4a78-b334-f18eb444a9f9" />

6. On the **_Define alarm notifications_** page in the **_Destination_** section select `Destination service`, `Compartment` (where topic is present), and write `Notification subject`

   <img width="1153" height="750" alt="image" src="https://github.com/user-attachments/assets/fda35f1c-61a8-412a-9d1c-c9343b5a6d26" />

7. In the **_Message grouping_** section if you select `Group notifications across metric streams` (alarm-level notifications) you will receive only one notification, no matter how many metric streams are firing at a particular time

   <img width="551" height="266" alt="image" src="https://github.com/user-attachments/assets/61b0b4f5-5d36-422d-bc37-44dca3d0ec8a" />

8. Enable alarm and click `Next`

   <img width="668" height="130" alt="image" src="https://github.com/user-attachments/assets/0ce68fcf-487b-4a4d-8a5f-8765baca5f8e" />

   <img width="1883" height="82" alt="image" src="https://github.com/user-attachments/assets/9dd5f547-a953-4cc4-8af8-7c32b62ab6af" />

9. Review the details and click `Create`

   <img width="1890" height="66" alt="image" src="https://github.com/user-attachments/assets/23de26f2-6c1f-4b47-bad7-de1024e053cb" />

## Creating Alarm for Memory Utilization (A typical alarm threshold is 85 percent.)

1. Write **_Alarm name_** and **_Alarm summary_**

   <img width="1087" height="300" alt="image" src="https://github.com/user-attachments/assets/6a906660-5d9a-4856-a0b7-4dd7e5723820" />

2. Select preferred **_Creation mode_** currently I go with `Basic mode`

   <img width="1632" height="193" alt="image" src="https://github.com/user-attachments/assets/d5dc8435-7a4f-49b6-892d-4b8fb5275f1a" />

3. In **_Metric description_** select `Compute compartment` & `Interval`

   <img width="1126" height="712" alt="image" src="https://github.com/user-attachments/assets/5d8568cb-673b-4d20-b13d-ddfa8c852d3e" />

4. In **_Trigger rule_** select `Operator`, `Value`, `Trigger delay minutes`, `Alarm severity`, and `Alarm body`

   <img width="1526" height="717" alt="image" src="https://github.com/user-attachments/assets/802c28f5-5223-4037-98b3-d7624be2f254" />

5. To add additional **_Trigger rule_** click on `Add aditional trigger rule` and when done click `Next`

   <img width="383" height="120" alt="image" src="https://github.com/user-attachments/assets/94580048-2c23-4674-a2ce-5cf66bc05356" />

   <img width="1890" height="90" alt="image" src="https://github.com/user-attachments/assets/610e2a90-fcc1-4a78-b334-f18eb444a9f9" />

6. On the **_Define alarm notifications_** page in the **_Destination_** section select `Destination service`, `Compartment` (where topic is present), and write `Notification subject`

   <img width="1122" height="786" alt="image" src="https://github.com/user-attachments/assets/1efdc37a-bdbf-4996-8287-c7ea1807a6bc" />

7. In the **_Message grouping_** section if you select `Group notifications across metric streams` (alarm-level notifications) you will receive only one notification, no matter how many metric streams are firing at a particular time

   <img width="551" height="266" alt="image" src="https://github.com/user-attachments/assets/61b0b4f5-5d36-422d-bc37-44dca3d0ec8a" />

8. Enable alarm and click `Next`

   <img width="668" height="130" alt="image" src="https://github.com/user-attachments/assets/0ce68fcf-487b-4a4d-8a5f-8765baca5f8e" />

   <img width="1883" height="82" alt="image" src="https://github.com/user-attachments/assets/9dd5f547-a953-4cc4-8af8-7c32b62ab6af" />

9. Review the details and click `Create`

   <img width="1890" height="66" alt="image" src="https://github.com/user-attachments/assets/23de26f2-6c1f-4b47-bad7-de1024e053cb" />

## What to do when you receive notication regarding high utilization?

First of all we monitor the metrics and if every thing appears normal then it's okay but if the issue still persists we immediately increase the configuration (Number of OCPUs/Amount of Memory) of instance.

- Navigation
```
Navigation menu > Compute > Instances > instance details (eg. bastion-server1) > Actions > More actions > Edit
```

- Scroll down on the **_Edit instance_** page where you will find **_Shape name_** click `Expand` button 

  <img width="1470" height="292" alt="image" src="https://github.com/user-attachments/assets/5904795e-c92b-4ee0-909b-a7f6174ef9ec" />

- Increase **_Number of OCPUs_** or **_Amount of memory_** as required

  <img width="1425" height="582" alt="image" src="https://github.com/user-attachments/assets/373c8f5d-78a2-402b-b249-69a8da7a284b" />

  <img width="1045" height="196" alt="image" src="https://github.com/user-attachments/assets/3cabc69f-0764-4b53-9a64-818c0b597879" />

- Click `Save changes` and it will ask you to **_Reboot instance_** click on `Reboot instance`

  <img width="402" height="83" alt="image" src="https://github.com/user-attachments/assets/117ab056-25b3-423b-bdff-c6b1dbb92783" />

  <img width="1477" height="898" alt="image" src="https://github.com/user-attachments/assets/9fb797a3-00df-483b-a2e4-ebda45440ef3" />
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
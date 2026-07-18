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

   <img width="1097" height="302" alt="image" src="https://github.com/user-attachments/assets/64505b66-b5d1-4c9c-861d-c140a4d38341" />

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

   <img width="1071" height="286" alt="image" src="https://github.com/user-attachments/assets/6e3c926c-88ef-4429-be33-e0165dc0d40d" />

3. Select **_Protocol_** and fill the details accordingly

   
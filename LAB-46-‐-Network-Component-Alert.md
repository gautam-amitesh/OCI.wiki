**I have personally experienced frequent outages with my internet service provider. In many cases, the provider was not even aware of the outage. It was only after I reported the issue that they became informed and began working on a fix. As a result, I had to wait until the issue was resolved, which often took much longer than it would have if the outage had been detected and addressed as soon as it occurred.**

**This problem is not limited to my internet provider. I have encountered similar situations with several companies whose websites remained inaccessible due to an outage for an extended period. In many cases, the company only became aware of the issue after I raised a support ticket, and only then did they begin troubleshooting and resolving the problem.**

**This highlights one of the limitations of traditional monitoring systems. Despite decades of investment in monitoring and observability tools, many organizations still depend on customers to notice and report outages. While most companies have adopted cloud computing, industry analysis shows that many still operate in a hybrid environment, combining on-premises infrastructure with cloud services based on their business and technical requirements.**

**If existing monitoring and observability solutions struggle to provide complete visibility in a traditional on-premises environment, managing a more complex hybrid environment becomes even more challenging. This is where OCI Observability and Management services come into play, providing centralized monitoring, visibility, analytics, and operational insights across both cloud and on-premises resources.**

**Let's create and test an `Events rule` for `Security List` and `DRG` related activities in OCI Networking.**

1. **Navigate to `Observability & Management` -> `Events Service` -> `Rules`.**

   <img width="1315" alt="image" src="https://github.com/user-attachments/assets/818fdbc1-6b38-4798-8755-bde81404209f" />

2. **Change `Applied filters` to the `root` compartment and click `Create rule`.**

   <img width="1315" alt="image" src="https://github.com/user-attachments/assets/dc78d260-61e6-4a5f-84db-fc6f84632f9e" />

3. **Provide a `Display name` and `Description`**

   <img width="1315" alt="image" src="https://github.com/user-attachments/assets/ffb87e1b-2e7d-4e05-bcb1-4a2c1664b29b" />

4. **Select `Event Type` as `Condition`, choose `Networking` as the `Service name`, and select the S`ecurity List` and `DRG` related events that you want to monitor.**

   <img width="1315" alt="image" src="https://github.com/user-attachments/assets/f77a1158-76a5-42e0-bc26-d04eddb6d23e" />

   <img width="1315" alt="image" src="https://github.com/user-attachments/assets/9adad319-80ee-46b9-ab11-31c9b0a74ec3" />

   <img width="1315" alt="image" src="https://github.com/user-attachments/assets/5f636523-a33f-497b-89be-c027cbcc8698" />

5. **Select `Notifications` as the `Action type`, choose the `compartment` where the Notification Topic was created, and then select the appropriate `Topic`.**

   <img width="1315" alt="image" src="https://github.com/user-attachments/assets/2e31aa27-33e9-436f-b482-a2dd7060a612" />

   <img width="1315" alt="image" src="https://github.com/user-attachments/assets/6822d2f0-2f2d-446b-be71-fd7b782af27e" />

6. **Add a new Ingress rule to generate an event and trigger a notification alert.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/0db731b0-7dab-4cb0-9de2-6b5783778f00" />

   <img width="1315" alt="image" src="https://github.com/user-attachments/assets/68040184-6c5a-489d-9f9b-ff7e2f7d169e" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/e7ea8d2f-2446-47a2-accc-f9971e97a9eb" />

7. **Below is a screenshot of the email notification I received at my subscribed email address after the Events rule was triggerred.**

   <img width="1594" alt="image" src="https://github.com/user-attachments/assets/16cca7ab-5c14-416d-9113-60f3bb20af21" />
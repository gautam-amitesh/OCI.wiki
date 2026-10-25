**OCI Cloud Advisor provides recommendations to help you maximize cost savings and improve security in your tenancy. It finds inefficiencies in your tenancy and provides guided solutions explaining how to fix them. In addition, built-in Cloud Guard recommendations help you see and address security vulnerabilities.**

**OCI Cloud Advisor runs automatically and continuously analyzes tenancy resources to generate recommendations. Currently, there is no option to manually trigger a Cloud Advisor scan or force an immediate refresh of recommendations. Any configuration changes made to recommendation profiles or settings are applied the next time Cloud Advisor runs for the tenancy.**

1. **Navigation**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/21275be7-6724-42ec-b64f-eebe96abae9b" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/8dc9b348-2b48-4612-8400-a5d25a150191" />

2. **To use OCI, an administrator must be a member of a group that has been granted the required access through an IAM policy by a tenancy administrator. This access is required whether you use the OCI Console, REST API, SDK, CLI, or any other tool. If you receive a permission denied or unauthorized error, or encounter an error similar to the one shown below while using Cloud Advisor, verify with your tenancy administrator what level of access you have and which compartment(s) your access applies to.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/e999f42b-ac3c-4d8f-b082-c3e0a19405e5" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/d788b52c-bc1c-41c7-9511-3a2bc5677ff1" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/d9b45e24-844f-4b46-919c-89d202653840" />

3. **The `optimizer-api-family` resource in OCI IAM policies covers all Cloud Advisor resource types. To access specific resources such as `optimizer-category`, `optimizer-enrollment`, `optimizer-history`, `optimizer-profile`, `optimizer-profile-level`, `optimizer-recommendation`, `optimizer-recommendation-strategy`, `optimizer-resource-action`, `optimizer-resource-metadata`, and `optimizer-workrequest`, ask your OCI tenancy administrator to grant the appropriate permissions. For more details, refer to the _[Cloud Advisor Policy Reference](https://docs.oracle.com/en-us/iaas/Content/CloudAdvisor/Reference/cloudadvisorpolicyreference.htm)_.**

   <img width="885" alt="image" src="https://github.com/user-attachments/assets/0b6a1f10-5c2b-4de3-a6e4-3175ea4b5171" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/6014308c-ea14-441f-b093-e94116bbc5cb" />

   ```
   Allow group <group_name> to manage optimizer-api-family in compartment <compartment_name>
   ```

4. **In the OCI Cloud Advisor `Overview` section, you will see four dedicated information cards: `Cost Management`, `High Availability`, `Performance`, and `Security`. Let's go through each section one by one. First, take a look at `Cost Management`, which provides recommendations to help reduce costs by identifying and optimizing underutilized resources. For example, Cost Management recommendations can help you find underutilized compute instances, over-provisioned Autonomous Data Warehouse instances, unattached block volumes or boot volumes, and Object Storage buckets that do not have lifecycle policy rules configured.**

   <img width="782" alt="image" src="https://github.com/user-attachments/assets/26ff1e87-e696-49cd-9126-66005f68e93d" />

   <img width="328" height="290" alt="image" src="https://github.com/user-attachments/assets/4ecae900-8e8d-4ddc-9a45-51da4adb2ef2" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/2ec1c686-dbbb-4b64-91a6-aa5fd36b9c9a" />

5. **`High Availability` recommendations help improve system resilience. For example, they can help increase the availability of applications running on Oracle Cloud Infrastructure by recommending redundant compute nodes across different Availability Domains to support failover capabilities and proper utilization of Fault Domains.**

   <img width="786" alt="image" src="https://github.com/user-attachments/assets/d5df43e6-b2ba-4797-ab14-f9443b3e036e" />

   <img width="328" height="290" alt="image" src="https://github.com/user-attachments/assets/30eafa71-c2fe-400b-8a5a-4e28f5352b3a" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/46d48f5a-81ed-4980-8b05-3bbef47d717a" />

6. **`Performance` recommendations help improve system performance by identifying and optimizing overutilized resources. For example, these recommendations can help improve performance by resizing overutilized compute instances and load balancers. They also help optimize storage performance by identifying block volumes and boot volumes that are not using the auto-tune feature.**

   <img width="786" height="525" alt="image" src="https://github.com/user-attachments/assets/c72b77b3-39d0-4f80-8ea1-3667842c40eb" />

   <img width="328" height="290" alt="image" src="https://github.com/user-attachments/assets/30eafa71-c2fe-400b-8a5a-4e28f5352b3a" />

   <img width="1920" height="729" alt="image" src="https://github.com/user-attachments/assets/c309d9c2-dc52-4a28-9a22-026bc0f1cc67" />

   <img width="1920" height="636" alt="image" src="https://github.com/user-attachments/assets/0eec9b6f-7796-4221-a8b7-454210724bed" />

   <img width="1920" height="987" alt="image" src="https://github.com/user-attachments/assets/0d7d8475-5a55-4674-8963-136595c0c9b1" />

   <img width="1920" height="695" alt="image" src="https://github.com/user-attachments/assets/d4a903b8-520c-4a10-a4be-edc7a0ba049f" />

7. **`Cloud Guard` helps you monitor, identify, and maintain a strong security posture across Oracle Cloud Infrastructure. Use the service to examine OCI resources for security weaknesses and monitor users and operators for potentially risky activities. Upon detecting issues, Cloud Guard can recommend, assist with, or automatically perform corrective actions based on your configuration.**

   <img width="786" height="525" alt="image" src="https://github.com/user-attachments/assets/69f9b641-f4d9-4047-bfe6-e5f61360e39e" />

   <img width="1920" height="1022" alt="image" src="https://github.com/user-attachments/assets/b0b5434f-d7d6-43c4-8b4a-292329f777db" />

   <img width="1920" height="613" alt="image" src="https://github.com/user-attachments/assets/fc928200-39c4-479f-a3d9-c6bce9391077" />

   <img width="1919" height="310" alt="image" src="https://github.com/user-attachments/assets/fce68014-03eb-4458-92ae-b6eec90bb9e1" />

   <img width="1920" height="381" alt="image" src="https://github.com/user-attachments/assets/f66da45a-f2f4-48b6-b9c8-af5ec9b5e1bc" />

   <img width="1920" height="407" alt="image" src="https://github.com/user-attachments/assets/45ce4e86-c4fe-45bf-bb91-4bc3a51c9084" />

   - **It is important to first understand the details of a problem reported by Cloud Guard before taking corrective action. Cloud Guard is a security monitoring service that evaluates resources based on predefined rules, but as an administrator, you should determine whether the reported issue is genuinely a problem or simply something Cloud Guard considers a potential risk. If you determine that the issue is not a concern in your environment, you can choose either `Mark as Resolved` or `Dismiss` from the `Actions` menu on the `Problem` `Details` page.**

      <img width="1919" height="938" alt="image" src="https://github.com/user-attachments/assets/3e6368ce-f144-4233-b106-13e9a6ea7ea5" />

      <img width="1920" height="638" alt="image" src="https://github.com/user-attachments/assets/3476c56e-3fa9-4ae6-b271-51cef9367893" />

      <img width="1533" height="988" alt="image" src="https://github.com/user-attachments/assets/70d66771-3f60-45b6-92d0-848ad0b42ae3" />

      <img width="1920" height="199" alt="image" src="https://github.com/user-attachments/assets/87a78fa0-102e-478c-8192-33b7f7d3ac5c" />

8. **In addition to the `Overview` section, Cloud Advisor provides several other sections. We have already reviewed `Recommendations`; now let's look at `Work Requests`, which shows both `pending` and `completed` recommendation implementation tasks.**

   <img width="1920" height="416" alt="image" src="https://github.com/user-attachments/assets/2215da16-9c4a-4988-a1b4-01e6b211b72c" />

9. **The `History` section shows recommendations whose status is either `Implemented` or `Pending`, allowing you to track actions taken on Cloud Advisor recommendations over time.**

   <img width="1920" height="876" alt="image" src="https://github.com/user-attachments/assets/794a004c-1e34-4802-8eaf-179c20274a0e" />

10. **The `Settings` section contains three subsections: `General`, `Global Recommendations`, and `Overrides`.**

    - **In the `General` section, you can choose to `disable` Cloud Advisor.**

       <img width="1920" height="378" alt="image" src="https://github.com/user-attachments/assets/55d8d07f-f48e-4465-900c-ad91aa9cd06c" />

    - **In the `Global Recommendations` section, you can modify your recommendation profile to customize how Cloud Advisor generates recommendations. You can adjust recommendation criteria based on your organization's requirements and workload characteristics. Note that any changes made to recommendation settings will take effect the next time Cloud Advisor runs for your tenancy.**

       <img width="1920" height="864" alt="image" src="https://github.com/user-attachments/assets/561564c8-8e00-46e7-9a7b-5135a3c12a29" />

    - **In the `Overrides` section, you can `create overrides` to customize global recommendations for specific resources based on compartments and tags.**

       <img width="1920" height="527" alt="image" src="https://github.com/user-attachments/assets/601e55de-42f3-49a5-9b61-dc801aa2b201" />
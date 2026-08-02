Oracle Cloud Infrastructure Tagging allows us to add metadata (data about data) to resources like instance, database, storage, and VCN, which enables us to define a namespace, key, and value and associate them with resources. We can use the tags to organize and list resources based on our business needs.

- **Tag Namespace**: A logical container for tags which is beneficial for **preventing naming collision, creating a security boundary, enforcing standardization**

  - **Preventing naming collision**: In an organization multiple departments might want to use the same tag key for different purpose. Like the `HR` team and the `Finance` team both want a tag called `Project`, here namespace differenciate them as `HR.Project` and `Finance.Project`.

  - **Creating a security boundary**: Tag namespace integrate with OCI IAM so we don't need to write security rules for individual tags.

  - **Enforcing Standardization**: When we build defined tags inside inside a namespace, we can enforce rules such as restricting a to only accept predefined values (eg. choose from `Dev`, `QA`, or `Prod`) which prevent typos like `Prd` or `Production` from breaking your cost-tracking algorithms.

- **Tag Key**: It represent the name of the attribute or category needed to assign to a resource, like Environment or Project

- **Tag Value**: It represent a specific value associated with the key, such as `Test` or `Dev`

# Types of Tags

- **Free-form Tags**: It is a simple key value pair, useful for Ad-hoc labeling, temporary notes, or personal developer sandboxes.

- **Defined Tags**: It is a pre-defined key value pair within a tag namespace, usefull for production environments, cost allocation, security classification, and automation.

# Usages

- **Cost Tracking and Billing**: filter OCI billing reports to see exactly how much money a specific department, project, or environment (like Production vs. Dev) is spending.
- **Dynamic Access Control (IAM)**: Instead of writing security rules for specific server IDs, you write Identity and Access Management policies based on tags (e.g., "Allow the QA group to manage resources only if they are tagged Environment=Testing").
- **Resource Management and Automation**: group resources across different compartments and regions. You can write scripts targeting these tags to execute bulk actions, such as shutting down all instances tagged Lifecycle=Temporary
- **Security and Compliance**: highlighting which workloads require strict monitoring, making it easier to prove compliance during a security audit.

# Process to create Tags and use it

1. Navigation

   ```
   Navigation menu > Governance & Administration > Tag Namespaces
   ```

2. Click `Create tag namespace`

   <img width="1277" height="502" alt="image" src="https://github.com/user-attachments/assets/deaafbd3-ed13-4cb5-b8b9-54d019e89d0c" />

3. Select `root` compartment for best visibility, type `Namespace definition name`, and provide `Description`. Click `Create`

   <img width="1852" height="867" alt="image" src="https://github.com/user-attachments/assets/27c57744-1f79-41e8-95c0-f5456751c4ef" />

   <img width="1582" height="562" alt="image" src="https://github.com/user-attachments/assets/3e832262-719b-4438-bdc5-6dd572ae5a13" />

4. Click on the `namespace` name

   <img width="1515" height="167" alt="image" src="https://github.com/user-attachments/assets/ff7cd99d-8f55-47da-8d76-799b60bff2f8" />

5. Click `Create tag key definition`

   <img width="1537" height="882" alt="image" src="https://github.com/user-attachments/assets/d785005d-1fad-4e33-8c04-595dddcd478f" />

6. Provide `Tag key` and `Description` and enable `Cost-tracking`

   <img width="1097" height="416" alt="image" src="https://github.com/user-attachments/assets/0849ab20-dd1e-4049-943d-269b43169689" />

7. Choose `Tag value type`:

   - `A list of values` is preffered and enter `Values`. Click `Create`

     <img width="1843" height="472" alt="image" src="https://github.com/user-attachments/assets/7152976c-7f53-4d7b-8ef8-d35b90fc1386" />

   - `Static value` and enter `Values`. Click `Create`

     <img width="1841" height="877" alt="image" src="https://github.com/user-attachments/assets/a0bf5072-34ca-4093-9e9e-c2c7af81b087" />

8. Tagging a resource (eg. block volume)

   - Using a list of valued tag

     1. Navigate to the tags section in a specific block volume and click `Add`

        <img width="1567" height="882" alt="image" src="https://github.com/user-attachments/assets/af1a6152-8990-46cf-a82b-e1d3f101b733" />

     2. Select `Namespace`, `Key`, and `Value`. Click `Add tags`

        <img width="1463" height="876" alt="image" src="https://github.com/user-attachments/assets/4aad0c7f-7898-4c56-908c-fcf0f6e556b6" />

   - Using static valued tag

     1. Select `Namespace` and `Key` and enter a `Value` manually. Click `Add tags`

        <img width="1463" height="873" alt="image" src="https://github.com/user-attachments/assets/da03d76a-c1e6-4620-badb-f742b34d257c" />

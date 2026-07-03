# OCI Cost Estimator
In **_Oracle Cloud Infrastructure_**, compute and storage are essentially infinite, which means our potential bill is also infinite. So for financial predictability we need **_Oracle Cloud Cost Estimator_**.

- In OCI search tab search for _Estimating Monthly Costs_ and click on _Documentation_ link

  <img width="1191" height="542" alt="image" src="https://github.com/user-attachments/assets/eddf6e6b-85dd-4879-9599-743ad181ee94" />

- On the _Documentation_ page click on [Cost Estimator Generation 2](https://www.oracle.com/cloud/cost-estimator.html) which will open _cost estimator_

  <img width="1592" height="1027" alt="image" src="https://github.com/user-attachments/assets/bb7cae2a-baee-47e2-995b-dda45abd8e25" />

  <img width="1896" height="773" alt="image" src="https://github.com/user-attachments/assets/f40b0804-bfb6-4644-b1f8-1eb8b31b7a01" />

## Estimating Cost
Change _**country**_ according to your currency preference

- Click on country flag

  <img width="670" height="71" alt="image" src="https://github.com/user-attachments/assets/f99ea351-add3-4c7e-8782-0edf7e6aba40" />

- choose _country_

  <img width="1100" height="377" alt="image" src="https://github.com/user-attachments/assets/b5c7ad01-b90a-44e8-877e-0065efeec25d" />

- which also change _currency_ format

  <img width="672" height="162" alt="image" src="https://github.com/user-attachments/assets/d15b6e80-92c7-46ab-b2ca-eae9ada6eb66" />

1. Cost Estimation for **Compute Service**

  * Under `Services` in `Select category` dropdown select **Compute**

    <img width="488" height="677" alt="image" src="https://github.com/user-attachments/assets/c5ebd60a-5180-4231-91ab-d0e9d7a2784b" />

  * In **Virtual Machine** tile click on `Load`

    <img width="428" height="357" alt="image" src="https://github.com/user-attachments/assets/4060ed53-1ea3-463f-bc60-c5b09161915c" />

  * On this page configure your **_VM build_**, **_Storage - Block Volumes_**, and **_Utilization Time_** and monitor how price changes

    <img width="1772" height="772" alt="image" src="https://github.com/user-attachments/assets/bbb993e0-ba39-4e96-a440-d111a9400ada" />

    - Processor: **_Ampere_** (Each tenancy gets the first 3,000 OCPU hours and 18,000 GB hours per month for free to create Ampere A1 Compute instances.)

      <img width="1781" height="425" alt="image" src="https://github.com/user-attachments/assets/4cbcf349-792e-4189-b462-3bdb6c7024f5" />

      <img width="1782" height="433" alt="image" src="https://github.com/user-attachments/assets/6a51a7e6-e73a-4841-a3e6-e4d5bfe11c2a" />

    - Processor: **_AMD_** (cheaper)

      <img width="1782" height="425" alt="image" src="https://github.com/user-attachments/assets/5d81a40a-2c62-4595-904b-45d70e1d71ac" />

    - Processor: **_Intel_** (expensive)

      <img width="1781" height="425" alt="image" src="https://github.com/user-attachments/assets/c475ee55-888a-45f4-94fe-c83c3ae75cc4" />

    - Block Volumes: 200GB & Balanced

      <img width="1781" height="357" alt="image" src="https://github.com/user-attachments/assets/80e1dba4-1d41-44e9-a3c3-ecd223cbe21a" />

    - Block Volumes: 400GB & Balanced

      <img width="1782" height="356" alt="image" src="https://github.com/user-attachments/assets/b8f01d44-e361-41c9-b639-4becfa1abeb7" />

    - Block Volumes: 400GB & High performance

      <img width="1781" height="358" alt="image" src="https://github.com/user-attachments/assets/bc82431e-68c3-4140-a6c1-af4fa12d3255" />

    - Block Volumes: 400GB, Ultra high performance & 30 VPU

      <img width="1787" height="357" alt="image" src="https://github.com/user-attachments/assets/a5fe852e-3626-4ac1-b212-e2856b0c321b" />

    - Block Volumes: 400GB, Ultra high performance & 50 VPU

      <img width="1785" height="361" alt="image" src="https://github.com/user-attachments/assets/bfb31f0b-d4b2-40bf-8bc4-d2b24745c64b" />

    - Block Volumes: select **_Apply 200GB Free Tier Discount_** (reduces cost for 200GB once per tenancy)

      <img width="1787" height="358" alt="image" src="https://github.com/user-attachments/assets/d22cc1b7-588e-45b7-ab40-ddc2b74d0a30" />

    - UTILIZATION: eg. for grocery shop which runs 14 hrs/day & 5 days a week (reduces cost a lot)

      <img width="1782" height="210" alt="image" src="https://github.com/user-attachments/assets/f5665628-ac92-4027-bed5-0896e9dec612" />

      <img width="442" height="562" alt="image" src="https://github.com/user-attachments/assets/52aa187a-edee-43c6-9047-2afdeacf4ad2" />

      <img width="1782" height="200" alt="image" src="https://github.com/user-attachments/assets/649b0e8b-9f62-45b0-8023-27866857b2c4" />

2. Cost Estimation for **Networking Service**

  * Under `Services` in `Select category` dropdown select **Networking**

    <img width="463" height="647" alt="image" src="https://github.com/user-attachments/assets/8037278d-ab08-41f3-a40d-c8a32ffd6542" />

  * In **Virtual Cloud Networks** tile click on `Load`

    <img width="401" height="332" alt="image" src="https://github.com/user-attachments/assets/394ef85c-13ff-4eb3-b876-59418d4708ef" />

  * On this page configure your **_Outbound Data Transfer_** and **_Gigabyte Outbound Data Transfer Per Month_** and monitor how price changes

    <img width="1792" height="491" alt="image" src="https://github.com/user-attachments/assets/d994d100-35d8-43f6-bb43-bacf875edf5c" />

    - For **_Outbound Data Transfer - Originating in North America, Europe, and UK_** free till `10240` **_Gigabyte Outbound Data Transfer Per Month_** 
above this limit **_Gigabyte Outbound Data Transfer Per Month Unit price: ₹0.80752125_**

      <img width="1787" height="580" alt="image" src="https://github.com/user-attachments/assets/b121a4e8-5130-451f-9be7-930bb4194dcb" />

    - For **_Outbound Data Transfer - Originating in APAC, Japan, and South America_** free till `10240` **_Gigabyte Outbound Data Transfer Per Month_** 
above this limit **_Gigabyte Outbound Data Transfer Per Month Unit price: ₹2.3750625_**

      <img width="1782" height="577" alt="image" src="https://github.com/user-attachments/assets/878f0cd8-78fe-4789-97c3-629d489fc45a" />

    - For **_Outbound Data Transfer - Originating in Middle East and Africa_** free till `10240` **_Gigabyte Outbound Data Transfer Per Month_** 
above this limit **_Gigabyte Outbound Data Transfer Per Month Unit price: ₹4.750125_**

      <img width="1782" height="577" alt="image" src="https://github.com/user-attachments/assets/57237fdd-07de-4ff8-800e-c5164839a918" />
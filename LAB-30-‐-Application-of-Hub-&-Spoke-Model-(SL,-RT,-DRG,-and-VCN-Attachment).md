# Create Hub VCN & Spoke VCN

I already have a **Hub VCN** named `hub_vcn-manual so I only need to create a **Spoke VCN**

- **Create a VCN manually named** `spoke_vcn-manual` in the network compartment

   <img width="1919" height="475" alt="image" src="https://github.com/user-attachments/assets/1d3b22b3-66f3-4c50-b40c-c4463ea58d8c" />

   <img width="880" height="373" alt="image" src="https://github.com/user-attachments/assets/b26070bc-4d9c-4bab-984e-997ce4c5edfc" />

   <img width="1919" height="973" alt="image" src="https://github.com/user-attachments/assets/2f4710b3-73bb-4928-bb4d-833a188878d3" />

   <img width="1653" height="816" alt="image" src="https://github.com/user-attachments/assets/73be7a01-f90c-4a5d-9fd8-08b2eef8eae1" />

   <img width="1919" height="522" alt="image" src="https://github.com/user-attachments/assets/c0e53391-7c9e-45bd-a5ef-9c2a97f2f10d" />

# Create Subnets

- **I already have a Public Subnet inside** `hub_vcn-manual` **but it also have a Private Subnet which I need to** `Terminate`. **But when I try it throws and error saying there is an instance associated to this subnet which we need to terminate first**.

   <img width="592" height="265" alt="image" src="https://github.com/user-attachments/assets/5802ce31-8997-4763-91a6-4601f5ad9afb" />

- **Terminate** `amazon_server`

   <img width="1919" height="584" alt="image" src="https://github.com/user-attachments/assets/db65ea10-9661-416c-ac1e-847954b966f7" />

   <img width="599" height="225" alt="image" src="https://github.com/user-attachments/assets/1f0aec45-51a7-4385-ae13-1f86c3f34365" />

   <img width="1576" height="95" alt="image" src="https://github.com/user-attachments/assets/e1322338-0960-481b-b7ff-1c07a6aad57f" />

   <img width="1656" height="379" alt="image" src="https://github.com/user-attachments/assets/6486c1fa-e47d-46ac-b0b5-12b589e31941" />

- **Try terminating Private Subnet after the instance terminated successfully**

   <img width="592" height="217" alt="image" src="https://github.com/user-attachments/assets/74829857-5e46-4173-9f02-94c30f441bd0" />

   <img width="1654" height="599" alt="image" src="https://github.com/user-attachments/assets/842953cc-7dfc-4617-bbe3-113aec288bb7" />

- **Now create Private Subnet inside** `spoke_vcn-manual`

   <img width="1919" height="608" alt="image" src="https://github.com/user-attachments/assets/000d0657-af6c-45ab-a543-e8f15fde33d7" />

   <img width="1339" height="682" alt="image" src="https://github.com/user-attachments/assets/93d02f73-738f-4c6b-add3-826ac0244a2a" />

   <img width="1901" height="898" alt="image" src="https://github.com/user-attachments/assets/960cae66-328a-4a2e-980c-474ec885e977" />

   <img width="1653" height="523" alt="image" src="https://github.com/user-attachments/assets/cf01cfec-c739-45d8-aa4e-d23543a55112" />

# Create Dynamic Routing Gateway (DRG)

<img width="1907" height="680" alt="image" src="https://github.com/user-attachments/assets/a15def14-1769-47f7-9789-75ad8e0e5b59" />

<img width="1919" height="419" alt="image" src="https://github.com/user-attachments/assets/2dfaad6a-773d-434b-9749-983ff9821676" />

<img width="1918" height="895" alt="image" src="https://github.com/user-attachments/assets/03215851-c562-40a8-be01-b50fab5657e6" />

<img width="1919" height="377" alt="image" src="https://github.com/user-attachments/assets/75e5d85d-b22c-42f3-a40d-ffdab1777403" />

<img width="1653" height="378" alt="image" src="https://github.com/user-attachments/assets/16f7c68e-d994-406c-80ad-43116716a867" />

# Create VCN Attachments

<img width="1905" height="636" alt="image" src="https://github.com/user-attachments/assets/4a74daac-dcf3-4038-ab6c-f57104426f13" />

- **Create attachment between HUB VCN and DRG**

   <img width="1903" height="901" alt="image" src="https://github.com/user-attachments/assets/66505cd5-d0d2-46f8-989c-e2a5d7bdb46a" />

- **Create attachment between SPOKE VCN and DRG**

   <img width="1894" height="897" alt="image" src="https://github.com/user-attachments/assets/ca779a52-aa05-497d-8dd0-594eabdbf265" />

<img width="1640" height="681" alt="image" src="https://github.com/user-attachments/assets/bf222d9c-3c4b-4fad-a3e2-4ea97b4172f5" />


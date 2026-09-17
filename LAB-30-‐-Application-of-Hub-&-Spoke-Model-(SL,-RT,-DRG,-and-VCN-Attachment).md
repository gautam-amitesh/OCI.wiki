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

# Create & Attach Security Lists

- **Delete Securiry List for Private Subnet of** `hub_vcn-manual` **and update Security List for Public Subnet of** `hub_vcn-manual`

   <img width="596" height="219" alt="image" src="https://github.com/user-attachments/assets/46fb881a-2e59-472e-8f32-a291fb303772" />

   <img width="1637" height="672" alt="image" src="https://github.com/user-attachments/assets/0e5d5464-62aa-44a2-9c4b-210f6b0b8746" />

   <img width="1632" height="985" alt="image" src="https://github.com/user-attachments/assets/2c0e7479-7382-4d7c-be80-22ba5ec2e720" />

- **Create and Add Custom Security List to Private Subnet of** `spoke_vcn-manual` **and then remove the Default Security List**

   <img width="1638" height="632" alt="image" src="https://github.com/user-attachments/assets/13df1177-4ee4-452b-900a-0308481211e1" />

   <img width="1518" height="857" alt="image" src="https://github.com/user-attachments/assets/0b6e3358-99f3-45f2-8956-83cf27eeca8e" />

   <img width="1902" height="898" alt="image" src="https://github.com/user-attachments/assets/f92bb6e1-a0e2-4c84-a065-61b27daca347" />

   <img width="1589" height="651" alt="image" src="https://github.com/user-attachments/assets/9d1606bb-6a94-4ff9-b603-a9f1ce68159e" />

   <img width="1600" height="569" alt="image" src="https://github.com/user-attachments/assets/818047f4-3ce0-4536-8f21-6d4d64cc93c7" />

   <img width="1914" height="897" alt="image" src="https://github.com/user-attachments/assets/86b5a680-034e-42ec-9308-6154de31dffb" />

   <img width="1631" height="626" alt="image" src="https://github.com/user-attachments/assets/d572eec8-b004-4bd2-a9b6-abfc85c66bb6" />

   <img width="596" height="222" alt="image" src="https://github.com/user-attachments/assets/b039af67-7737-4ae2-80ae-6e2a19ec85af" />

   <img width="1632" height="571" alt="image" src="https://github.com/user-attachments/assets/7cf59697-b70f-4e9a-bbf9-4420c0b1d9c7" />

# Create Route Table, add Route Rules, and attach Route Table

- **Add Route Rule for DRG to Public Subnet of** `hub_vcn-manual`

   <img width="1650" height="565" alt="image" src="https://github.com/user-attachments/assets/28bac6d9-7aef-484d-bcaa-1022a511350c" />

   <img width="1249" height="456" alt="image" src="https://github.com/user-attachments/assets/75f51587-b79e-4d24-bdbf-d496cede543c" />

   <img width="1902" height="887" alt="image" src="https://github.com/user-attachments/assets/f7ee4aae-0896-410b-88ec-96eb9c6a2054" />

   <img width="1612" height="612" alt="image" src="https://github.com/user-attachments/assets/5f4a381d-9c09-40be-9d5c-7d504ec5f1ba" />

   <img width="1142" height="944" alt="image" src="https://github.com/user-attachments/assets/8aa73388-8f92-47fb-803c-67f861f82955" />

- **Create Route Table, Add Route Rules for DRG to Private Subnet of** `spoke_vcn-manual` **and attach it to the subnet**

   <img width="888" height="146" alt="image" src="https://github.com/user-attachments/assets/89f6ca50-e767-47fc-8cfd-1f6294dff757" />

   <img width="1185" height="521" alt="image" src="https://github.com/user-attachments/assets/ea294929-2bdc-40f1-8232-f3eb3743ae4a" />

   <img width="1871" height="888" alt="image" src="https://github.com/user-attachments/assets/9f9e38a1-9633-4f30-8ca4-fd2bf648bd33" />

   <img width="1604" height="626" alt="image" src="https://github.com/user-attachments/assets/e62810af-eaa9-4cc3-9f14-83b6363071bd" />

   <img width="1645" height="945" alt="image" src="https://github.com/user-attachments/assets/ffab56d4-8941-4f02-a75d-68b6e7f9f70a" />

   <img width="1501" height="967" alt="image" src="https://github.com/user-attachments/assets/66637ad0-b7be-44df-839f-085ec50fbac2" />

   <img width="1205" height="934" alt="image" src="https://github.com/user-attachments/assets/b4356d03-362b-4917-b889-77f58a1c9cb5" />

# Create Instance

I already have an instance `bastion_server` in my Public Subnet of `hub_vcn-manual`, so I only need to create an instance `amazon_server` in my Private Subnet of `spoke_vcn-manual`.

- **Provision** `amazon_server`

   <img width="1651" height="496" alt="image" src="https://github.com/user-attachments/assets/76449a52-405a-41b4-8f12-218a3fb7a41f" />

   <img width="946" height="298" alt="image" src="https://github.com/user-attachments/assets/0d84d234-54fa-4e3e-98a6-f8d5e0f99e2c" />

   <img width="1298" height="644" alt="image" src="https://github.com/user-attachments/assets/020899e9-867f-471a-a399-7cef71b7eda5" />

   <img width="1043" height="375" alt="image" src="https://github.com/user-attachments/assets/95cd1683-6f22-4d88-9f1e-1735151b8f30" />

   <img width="1632" height="552" alt="image" src="https://github.com/user-attachments/assets/14abe74c-0c92-41ea-9060-bf6f288cab67" />

   <img width="1593" height="189" alt="image" src="https://github.com/user-attachments/assets/1d3c6fc3-7490-4322-abcb-cc983a7243c5" />

# Test Connectivity

- `ping` **test of** `bastion_server` **from local computer**

   <img width="589" height="186" alt="image" src="https://github.com/user-attachments/assets/a58011cf-3ed1-452a-a1af-0c851160e816" />

- `telnet` **test of** `bastion_server` **from local computer**

   <img width="528" height="189" alt="image" src="https://github.com/user-attachments/assets/0664a88b-8915-4b11-b373-916e7c049aa2" />

- **SSH Remote Log In test of** `bastion_server` **from local computer**

   <img width="747" height="195" alt="image" src="https://github.com/user-attachments/assets/e15101c5-e20f-4f2a-96fc-159ce89862b6" />

- `ping` **test of** `amazon_server` **from** `bastion_server`

   <img width="551" height="198" alt="image" src="https://github.com/user-attachments/assets/6b96206e-8f6e-4383-97fe-f8c01593a78c" />

- `telnet` **test of** `amazon_server` **from** `bastion_server`

   <img width="448" height="196" alt="image" src="https://github.com/user-attachments/assets/424bbcb5-5fcb-4e08-b4cc-14c2a539cbab" />

- **SSH Remote Log In test of** `amazon_server` **from** `bastion_server`

   <img width="778" height="287" alt="image" src="https://github.com/user-attachments/assets/96e72212-375e-4ede-8b12-191a09d54fd4" />

# Instance

In terms of **_OCI_** an Instance is a virtual machine running in the cloud powered by the servers of Oracle. Hence it is the server where we deploy and run our applications, websites or databases.

## Navigation

```
Navigation menu > Compute > Instances
```

## Creation

1. On the **_Instances_** page click `Create instance`

    <img width="1917" height="731" alt="image" src="https://github.com/user-attachments/assets/a5c149ac-383f-462c-ad9e-0f16799206dc" />

2. Give the **_name_** for the instance and select the compute service compartment

    <img width="1000" height="337" alt="image" src="https://github.com/user-attachments/assets/ff8a4f56-14a6-45ae-bfb3-3bd24895177e" />

3. In `Placement` section choose any one **_availability domain_**

    <img width="1578" height="417" alt="image" src="https://github.com/user-attachments/assets/0994167c-44d6-470b-989b-f950a9cf3070" />

4. Click on `Advanced options` and select prefered **_capacity type_**
  - Industry preference: `On-demand capacity` we pay only for services we use

    <img width="1582" height="486" alt="image" src="https://github.com/user-attachments/assets/00eb11f3-2152-4ee3-b116-3b5eff616031" />

5. Select `Fault domain` I'm leaving it for the OCI to choose right **_FD_** for the instance

    <img width="997" height="276" alt="image" src="https://github.com/user-attachments/assets/2e9655e9-bd3c-4262-905b-5a0f25e112e1" />

6. Inside `Image and shape`
  - Image: OS of the server
  - Shape: Hardware resources allocated to an instance

  * Click `Change image`

    <img width="1702" height="550" alt="image" src="https://github.com/user-attachments/assets/6be72767-0580-42da-b826-40ef088ab416" />

  * On `Select an image` page select a OS and its version (second latest version is recommended for stability) and click `Select image`
    
    <img width="1481" height="725" alt="image" src="https://github.com/user-attachments/assets/4eb4c3ea-2e59-4025-bcc7-d53a82c2c37f" />

    <img width="1440" height="781" alt="image" src="https://github.com/user-attachments/assets/17260a8d-2c36-450b-8dab-649bfafe5da0" />

  * Click `Change shape`

    <img width="976" height="377" alt="image" src="https://github.com/user-attachments/assets/421388d4-519b-4265-9abc-80982ab90e3d" />

  * On `Browse all shapes` page select **_Instance type_** and **_Shape series_** (AMD recommended)

    <img width="1482" height="797" alt="image" src="https://github.com/user-attachments/assets/673d5578-9af6-4f48-8622-ad1a4383a4c4" />

  * Configure hardware resources

    - Click `Expand` button

      <img width="1427" height="272" alt="image" src="https://github.com/user-attachments/assets/60cb828b-6b0c-4f5c-a7b9-39f75b205771" />

    - Select **_Shape build_** (`Number of OCPUs` and `Amount of memory (GB)`) then click `Select shape`

      <img width="1440" height="726" alt="image" src="https://github.com/user-attachments/assets/14b8aae1-6476-4801-986b-1597761ef86d" />

7. Click **_Next_**

    <img width="1890" height="92" alt="image" src="https://github.com/user-attachments/assets/1d0a3bf2-b9b6-41e5-8eef-a75a8863720d" />

8. Click **_Next_**

    <img width="1871" height="898" alt="image" src="https://github.com/user-attachments/assets/87655bf0-aaa2-40a3-99bb-3b33974742bd" />

9. On `Networking` page under `Primary network` choose `Select existing virtual cloud network` and inside `Virtual cloud network compartment` select `network service compartment` it will automatically select **_VCN_** from that network service compartment

    <img width="1028" height="252" alt="image" src="https://github.com/user-attachments/assets/c28a912d-3063-48d9-baaa-bef87e11bcac" />

10. Do same thing for `Subnet` selection, select **_network service compartment_** for `Subnet compartment` and then in `Subnet` selection dropdown select `public subnet`

  - **_bastion_**: it tells we are using it to connect to the internet

    <img width="1027" height="207" alt="image" src="https://github.com/user-attachments/assets/cae76c83-88ec-4899-b1a7-7b7eeddff936" />

11. Inside `Private IPv4 address assignment` and `Private IPv4 address assignment` select **_Automatically assign_**

    <img width="1610" height="725" alt="image" src="https://github.com/user-attachments/assets/4e477f0d-2276-4508-b81e-aeacde1d3e23" />

12. Add SSH keys
  - to connect to the instance we need both **_SSH key pair_** **_public_ key** and **_private key_** (asymmetric keys: different from each other)
  - first time when we are creating instance we generate key pair and download which is downloaded in .pem (Privacy-Enhanced Mail) format but while trying to login we need .ppk (PuTTY Private Key) format of key

    <img width="1097" height="402" alt="image" src="https://github.com/user-attachments/assets/c2c421e3-2251-44db-a1b1-5d4aa495a091" />

  - next time while creating instance we can use same key pair by choosing second option

    <img width="1080" height="470" alt="image" src="https://github.com/user-attachments/assets/5b0f5e60-7c7c-4dc1-8e68-0626d535a1b6" />

  - click `Next`

13. On **_Storage_** page we usually do nothing click `Next`
  - `Boot volume`: A [boot volume](https://docs.cloud.oracle.com/iaas/Content/Block/Concepts/bootvolumes.htm) is a detachable device that contains the image used to boot the compute instance.

    <img width="1866" height="886" alt="image" src="https://github.com/user-attachments/assets/67f3e0d4-7727-4d54-b97c-ee15cad1ac3f" />

14. Review all the details and click `Create`

    <img width="1860" height="887" alt="image" src="https://github.com/user-attachments/assets/65ddfbd2-bbdb-480b-8f16-27e09a5e226e" />

    <img width="1552" height="692" alt="image" src="https://github.com/user-attachments/assets/d1825c7e-a48b-4a75-99f2-279558f7331f" />

    <img width="1546" height="700" alt="image" src="https://github.com/user-attachments/assets/1c808171-37b6-4703-8739-bebc0208b76d" />

    <img width="1917" height="1026" alt="image" src="https://github.com/user-attachments/assets/c798824f-45e0-47d8-996f-ea1f1c6c3057" />

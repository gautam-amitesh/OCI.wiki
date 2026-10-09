Earlier, our Cloud Shell was running on a public network (Network: Public), which enabled internet access. To enhance security, Cloud Shell can be configured to run within a private VCN that uses a NAT Gateway for internet access.

<img width="1919" height="335" alt="image" src="https://github.com/user-attachments/assets/d9cb0afe-1f08-4df9-bed1-1330823ff760" />

# To create a new private network definition and use it as the active network, follow the step-by-step guide below.:

1. **Click `Private network definition list`**

   <img width="1919" height="432" alt="image" src="https://github.com/user-attachments/assets/e816c9f2-589d-43a5-bf83-5e2a66f645a4" />

2. **Click `Create private network definition`**

   <img width="1919" height="673" alt="image" src="https://github.com/user-attachments/assets/c6d2283e-6c95-4ab6-9d74-6547dcbc2801" />

3. **Provide `Name`, select `network-compartment` for VCN selection, select `SPOKE-VCN`, select `network-compartment` for Subnet selection, and select `private-subnet`**

   <img width="1438" height="411" alt="image" src="https://github.com/user-attachments/assets/55fbaaab-9c1d-4520-97fc-3f55516a0d5d" />

4. **Enable `Use as active network` and finally click `Create`**

   <img width="1437" height="224" alt="image" src="https://github.com/user-attachments/assets/98ec077d-e868-4595-a1fa-47c530d4114f" />

   <img width="1919" height="984" alt="image" src="https://github.com/user-attachments/assets/3d7226a1-aac5-405b-bf29-9252293f6fde" />

# Switching Networks

1. **To switch from private network to public network click `Public network` from the dropdown**

   <img width="694" height="211" alt="image" src="https://github.com/user-attachments/assets/cddb2c16-62ff-4754-af58-d7b56e67f207" />

   <img width="695" height="205" alt="image" src="https://github.com/user-attachments/assets/4becffac-40a6-4f99-abab-94f7178cf380" />

   <img width="692" height="255" alt="image" src="https://github.com/user-attachments/assets/bb710ef0-1524-4c15-b914-352a36e7ec01" />

2. **To switch from public network to private network click `Private network definition list` from the dropdown**

   <img width="693" height="213" alt="image" src="https://github.com/user-attachments/assets/33958451-2479-41b5-86d8-8242cd675dc5" />

3. **CLick `Actions`/`...` button and click `Use as active network`**

   <img width="1385" height="500" alt="image" src="https://github.com/user-attachments/assets/bb2001f0-00ce-42fc-88ef-066c45072652" />

   <img width="596" height="198" alt="image" src="https://github.com/user-attachments/assets/ed236ec6-8498-4b29-b568-806abdde42fa" />

   <img width="1919" height="597" alt="image" src="https://github.com/user-attachments/assets/122af807-c6e8-4f7d-9b30-e2e6b3abb57c" />

   <img width="694" height="217" alt="image" src="https://github.com/user-attachments/assets/47578df5-2c99-4f9f-a715-2d6b095273a3" />

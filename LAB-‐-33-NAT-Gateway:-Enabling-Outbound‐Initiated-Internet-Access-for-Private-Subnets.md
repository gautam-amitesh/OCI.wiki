**Network Address Translation (NAT) Gateway** is a **_virtual, scalable_** Oracle Cloud Infrastructure (OCI) component whose _**throughput &  concurrent capacity**_ are automatically adjusted by the gateway itself. It functions as a **_virtual router_**, residing in the same logical boundary of the VCN as the **Internet Gateway**. The NAT Gateway enables cloud resources in a private subnet to initiate outbound connections  to the internet while blocking inbound connections initiated from the internet. This allows instances in a VCN to concurrently _**download patches, update operating systems**_, or _**connect to external APIs**_ without requiring a public IP.

A VCN can have up to _**one NAT Gateway**_, which still supports multiple instances requiring internet access simultaneously due to its **_auto‑scalability_**.

# NAT Gateway Creation & Routing Setup

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual cloud networks > spoke_vcn (VCN) > Gateways > NAT Gateways
   ```

   <img width="1918" height="1053" alt="image" src="https://github.com/user-attachments/assets/a7651c67-70d9-4c79-9d56-76f949d4d423" />

2. **Click `Create NAT Gateway`**

   <img width="1638" height="405" alt="image" src="https://github.com/user-attachments/assets/66e6b014-b3ad-4ce1-a5e8-c220cac2b2be" />

3. **Fill in all the marked details, and finish by clicking `Create NAT Gateway`**

   <img width="1919" height="987" alt="image" src="https://github.com/user-attachments/assets/b8db87d5-d9d2-45d8-86b5-652def9795a3" />

   <img width="1641" height="416" alt="image" src="https://github.com/user-attachments/assets/a3a6d386-2e28-41da-aade-0e93a02cec81" />

4. **Add Route Rule to the existing Route Table**

   <img width="1654" height="591" alt="image" src="https://github.com/user-attachments/assets/3029af89-85b7-48d2-8f55-41d4c0fae3ef" />

5. **Select `NAT Gateway` from the drop-down menu**

   <img width="1919" height="567" alt="image" src="https://github.com/user-attachments/assets/5fd8f6ec-8fd2-4842-98c3-38412831b938" />

6. **Fill in all the marked details, and finish by clicking `Add Route Rules`.**

   <img width="1919" height="902" alt="image" src="https://github.com/user-attachments/assets/999a5eca-0c95-45dc-b33e-41f23416b4cf" />

   <img width="1653" height="634" alt="image" src="https://github.com/user-attachments/assets/c270344c-dc7c-46eb-b1f8-eb991ccfc677" />

# Testing

**Make sure your egress rule allows the `0.0.0.0/0` destination using `All Protocols`, and then log in to the Application Server to check for available updates from the repositories.**

<img width="1682" height="976" alt="image" src="https://github.com/user-attachments/assets/7b278c07-1027-4ef4-8a9c-f119ff19744d" />

***

```
sudo dnf check-update
```

<img width="1919" height="1069" alt="image" src="https://github.com/user-attachments/assets/4612ff97-c9fa-4d92-8ecf-55368e105d9b" />

### Successful
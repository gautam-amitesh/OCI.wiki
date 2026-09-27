# Budgets

In Oracle Cloud Infrastructure (OCI), **Budget** is a tool under **Cost Management** that helps track and forecast cloud expenditures. It can be configured on either a _compartment_ or a _cost-tracking tag_ by selecting the `budget scope` parameter.

A budget tracks spending within a defined `schedule` (_typically monthly_), where you can set the _day of the month_ to begin budget processing. It also triggers _customized notifications_ to specified `emails` when the `threshold metric` (_typically actual_ or _forecasted spending_) crosses defined limits. These limits are determined by the `threshold type` parameter, which is usually expressed as either a _percentage of the budget_ or an _absolute amount_.

**Navigation**

```
Navigation menu > Billing & Cost Management > Cost Management > Budgets
```

- **Click `Create Budget`**

  <img width="1919" height="467" alt="image" src="https://github.com/user-attachments/assets/8a3c0d65-11de-47a3-994d-9005a6098429" />

- **Provide `Name` and `Description`**

  <img width="1919" height="244" alt="image" src="https://github.com/user-attachments/assets/7c2419ac-9275-41fb-8ac1-94611162ede3" />

- **Choose `Budget Scope`**

  <img width="1918" height="346" alt="image" src="https://github.com/user-attachments/assets/ead88648-c646-4121-9a25-ae79b712b3e9" />

- **Choose `Schedule`, provide `Budget Amount (in SGD)`, and provide `Day of the month to begin budget processing`**

  <img width="1919" height="335" alt="image" src="https://github.com/user-attachments/assets/0eacab44-7869-4316-9c26-79428c4d9d34" />

- **Configure `Budget Alert Rule (optional)`**

  <img width="1919" height="433" alt="image" src="https://github.com/user-attachments/assets/693bc2c3-f0bc-49d7-87b3-c01224d1fba5" />

- **Provide `Email Recipients` and `Email Message`, and click `Create`**

  <img width="1919" height="451" alt="image" src="https://github.com/user-attachments/assets/7a205e8c-4006-4fd5-a848-2ba94c3bd5ab" />

  <img width="1919" height="433" alt="image" src="https://github.com/user-attachments/assets/f9c63361-9238-4cce-964d-b55208ba709d" />

***

# Cost Analysis

In Oracle Cloud Infrastructure (OCI), **Cost Analysis** is an interactive and visual analytics tool under **Cost Management** that helps aggregate billing data and present graphical spending trends over time. It supports multiple filters, including `Start date` and `End date` in **UTC** format, `Granularity` (**Daily/Monthly**), `Show` (**Cost/Usage**), `Show Forecast`, and `Grouping dimensions` (**Service, Service and Product Description, Compartment, Region, AD, or Tenancy**).

**Navigation**

```
Navigation menu > Billing & Cost Management > Cost Management > Cost Analysis
```

- **Start date (UTC)**

  <img width="1919" height="546" alt="image" src="https://github.com/user-attachments/assets/ca09c58d-00b6-4084-92a5-09ac0f229c00" />

- **End date (UTC)**

  <img width="1919" height="550" alt="image" src="https://github.com/user-attachments/assets/be1427a9-98a7-4366-965f-03e38dffdc0e" />

- **Granularity**

  <img width="1919" height="989" alt="image" src="https://github.com/user-attachments/assets/3a8f67bf-bc52-45fc-8e46-682a852f2b18" />

  <img width="1919" height="987" alt="image" src="https://github.com/user-attachments/assets/40807512-a610-4808-b129-69af418a4bb4" />

- **Show**

  <img width="1919" height="989" alt="image" src="https://github.com/user-attachments/assets/8262f6f8-6201-40e2-bd7a-07fd9cbe6c9c" />

  <img width="1919" height="985" alt="image" src="https://github.com/user-attachments/assets/dd041f45-6208-495f-be4b-08101211ec25" />

- **Show Forecast**

  <img width="1919" height="984" alt="image" src="https://github.com/user-attachments/assets/69da2c81-3b7e-4ede-ae4d-7a15f12c2e9b" />

- **Grouping dimensions**

  <img width="1919" height="988" alt="image" src="https://github.com/user-attachments/assets/bc615f98-d457-4c1f-beae-fe9c58baaf28" />

  <img width="1919" height="986" alt="image" src="https://github.com/user-attachments/assets/f371802b-cb46-49e0-8d44-99793366f50c" />

  <img width="1919" height="991" alt="image" src="https://github.com/user-attachments/assets/096e7f98-dddd-42fa-bccb-c02d5842f0e5" />

  <img width="1919" height="982" alt="image" src="https://github.com/user-attachments/assets/4db83292-18dc-492a-87af-e8bc594bc207" />

  <img width="1915" height="979" alt="image" src="https://github.com/user-attachments/assets/88af5ae3-0cbc-472e-a64d-4d4a7e47ed29" />

  <img width="1919" height="990" alt="image" src="https://github.com/user-attachments/assets/496b34f6-e25c-46c6-9c5d-53abf3bd607b" />

  <img width="1917" height="449" alt="image" src="https://github.com/user-attachments/assets/f516bb11-a622-4014-9a92-cc0f863bdfe9" />

  <img width="1919" height="981" alt="image" src="https://github.com/user-attachments/assets/cda02cc6-16cc-4bc0-ac38-88f77036d263" />

  <img width="1919" height="975" alt="image" src="https://github.com/user-attachments/assets/871062ce-ad62-48ca-b1e7-a46bff16ebb0" />

  <img width="1919" height="985" alt="image" src="https://github.com/user-attachments/assets/b5d3da9b-6316-41bc-b089-0c3edc5387ff" />

  <img width="1919" height="981" alt="image" src="https://github.com/user-attachments/assets/9ac88e27-d84f-42c5-a3f2-aae48df9b4e3" />

- **Reset**

  <img width="1919" height="978" alt="image" src="https://github.com/user-attachments/assets/d31136dc-fa79-46c2-95b0-eacc336f8f44" />

***

# Usage Reports

In Oracle Cloud Infrastructure (OCI), **Cost and Usage Reports** are _raw, immutable, compressed, and downloadable_ **CSV** files in `.csv.gz` format. They are generated daily by OCI and stored in an **Oracle-managed Object Storage bucket**.

**Navigation**

```
Navigation menu > Billing & Cost Management > Cost Management > Cost and Usage Reports
```

<img width="1919" height="1024" alt="image" src="https://github.com/user-attachments/assets/b81ef708-5860-474f-8f0c-5780ddf3332d" />

***

**You can view specific report by clicking on `FOCUS Reports`**

<img width="1919" height="832" alt="image" src="https://github.com/user-attachments/assets/af5bec22-4c8f-4ca9-92b1-a3b902273b09" />

<img width="1919" height="632" alt="image" src="https://github.com/user-attachments/assets/5bae352a-1ec1-4e20-aa99-cea4e7a0b2d0" />

<img width="1919" height="503" alt="image" src="https://github.com/user-attachments/assets/7991ea79-ebec-4238-82df-fc478ae7ce08" />

***

# FREE/PAID Services & Resources

**Governance & IAM**:

- **Compartments** - Free

- **Identity Domains & Users/Groups** - Free/Default tiers (Except premium tiers)

- **IAM Policies** - Free

- **Tags** - Free

**Core Networking (VCN)**:

- **VCNs & Subnets** - Free

- **Route Tables & Security Lists** - Free

- **NSGs** - Free

- **Internet Gateway** - Free (Outbount internet egress charges applies)

- **NAT Gateway** - Free

- **Service Gateway** - Free

- **DRG** - Free

- **Local and Remote Peering (LPG/RPC)** - Free (cross-region inter-tenancy/intra-tenancy traffic follows standard data transfer rates)

**Compute**:

- **VM Instances (AMD/Intel/ARM)** - Paid (stopped instances incur zero compute cost only attached boot volumes are charged)

- **OS Licensing (Windows/Red Hat)** - Paid (Oracle Linux and Ubuntu Linux are free)

**Storage**:

- **Boot and Block Volumes** - Paid

- **Block Volume Backups and Clones** - Paid

- **Object Storage** - Paid (Always free allowance: 20GB)

- **File Storage (FFS/NFS)** - Paid

**Security & Secrets**:

- **OCI Vault (Software Keys & Secrets)** - Free (Always free limit apply)

- **OCI Vault (HSM-Protected Key)** - Paid

- **OCI Bastion Service** - Free (SSH/Port-forwarding gateway into private subnets at no charge)

**Traffic & Data transfer**:

- **Inbound Traffic** - Free

- **Intra-Region/Intra-VCN Traffic** - Free (same region)

- **Internet Outbound** - 10TB/Month Free

- **Inter-Region (cross-region) Egress** - Paid

## Notes: Clean Orphaned Volumes and Unattached Public IPs to avoid unwanted charges.
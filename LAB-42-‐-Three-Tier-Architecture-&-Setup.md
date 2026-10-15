In OCI, a **three-tier architecture** is a logical design that divides an application into three layers: the **Presentation Tier**, the **Application (Logic/Business) Tier**, and the **Database (Data) Tier**. Each tier is isolated within its own subnet inside a VCN. To ensure security and controlled network access, **Security Lists, Network Security Groups (NSGs)**, and **Route Tables** are configured and applied to the corresponding subnets.

This architecture proposes the creation of two separate application compartments: a `HUB compartment` for **Network and Security Administrators**, and a `SPOKE compartment` for **Application Teams and Database Administrators**.

Within the `HUB compartment`, a **HUB VCN** is created that contains a public subnet hosting a **Bastion (Jump) Server**. Within the `SPOKE compartment`, a **SPOKE VCN** is created that contains the following subnets:

- **WEB Subnet (Public Subnet)**: Responsible for receiving incoming user traffic through the **Internet Gateway (IGW)**, filtering traffic using **Load Balancers**, delivering UI assets such as **HTML, CSS, and JavaScript** to users, and routing **HTTP/HTTPS** requests to the backend application tier.
- **APP Subnet (Private Subnet)**: Responsible for executing business logic using a **Compute Instance Pool**. Instances in this subnet cannot be accessed directly from the public internet. Administrative access is restricted to the **Bastion Server** through the **DRG**, while outbound connectivity for software updates and patching is provided through the **NAT Gateway**, and private access to OCI services (Object Storage, Vault, Streaming) over Oracle's internal network fabric is provided via **Service Gateway**.
- **DB Subnet (Private Subnet)**: Responsible for storing and retrieving data using **Autonomous Database** and **Base Database Service**. Databases in this subnet accept connections and queries only from the **Application Tier**, ensuring secure access to backend data resources. To enable private database backups directly to OCI Object Storage and access to OCI Vault for encryption keys without routing through the public internet, **Service Gateway** is used.

This compartmentalized and tiered design enhances security, simplifies administration, and provides clear separation of responsibilities between networking, security, application, and database teams.

<img width="2305" alt="image" src="https://github.com/user-attachments/assets/682eaa45-fb47-4fb2-9d91-6a75ce63fac5" />

# Create Compartments

1. **Create the `hub2_compartment` within the `root` compartment, and create the `hub2_network_compartment` and `hub2_compute_and_storage_compartment` within the `hub2_compartment`.**

   <img width="890" alt="image" src="https://github.com/user-attachments/assets/e51b9347-32fc-4bed-90af-e651d31ecae0" />

   <img width="890" alt="image" src="https://github.com/user-attachments/assets/c31f5ec1-de5d-496d-ae22-816f30125ef3" />

   <img width="890" alt="image" src="https://github.com/user-attachments/assets/f7d45645-fe62-4659-a023-ce42e5ccd6c0" />

   <img width="410" alt="image" src="https://github.com/user-attachments/assets/bc5b1055-847e-4ef8-b081-8fa046cd03f0" />

2. **Create the `spoke2_compartment` within the `root` compartment, and create the `spoke2_network_compartment` and `spoke2_compute_and_storage_compartment` within the `spoke2_compartment`.**

   <img width="890" alt="image" src="https://github.com/user-attachments/assets/2e84398c-14c6-4626-ab87-49d1b91418be" />

   <img width="890" alt="image" src="https://github.com/user-attachments/assets/99cdbb1a-f6ac-416c-bdcf-7fd57a4ea08d" />
   
   <img width="890" alt="image" src="https://github.com/user-attachments/assets/761306ea-ba08-4553-b903-e56d75b03963" />

   <img width="410" alt="image" src="https://github.com/user-attachments/assets/a25cd622-213e-45e1-a07d-9f302f06a824" />

# Create VCNs & Subnets

1. **Create a `hub2_vcn` and a `public_subnet` within the `hub2_network_compartment`.**

   <img width="1657" alt="image" src="https://github.com/user-attachments/assets/dc68a875-50f7-4bc0-867b-f67a3d9d1960" />

   <img width="1656" alt="image" src="https://github.com/user-attachments/assets/1b1fcaf3-6769-42a6-b768-d01cb4947330" />

2. **Create a `spoke2_vcn` with three subnets, `web_subnet` (public), `app_subnet` (private), and `db_subnet` (private), within the `spoke2_network_compartment`.**

   <img width="1655" alt="image" src="https://github.com/user-attachments/assets/4aacc27f-996c-49f3-88b8-02f97b88e797" />

   <img width="1657" alt="image" src="https://github.com/user-attachments/assets/64a3a94c-8e09-4892-af5a-287823709ec9" />

# HUB: Create, Configure, and Attach SL

1. **Create a security list named `public_subnet-SL` for the `public_subnet` in `hub2_vcn`. Configure an ingress rule to permit SSH access from a specific IP address and an egress rule allowing all destinations and all protocols. Attach the security list to the subnet and remove the default security list association.**

   <img width="1643" alt="image" src="https://github.com/user-attachments/assets/864d79ef-ea85-425e-a7a3-3809176a00aa" />

   <img width="1656" alt="image" src="https://github.com/user-attachments/assets/e632a77d-4f41-4332-907c-6839be665ead" />

# HUB: Create IGW and DRG

1. **Create an Internet Gateway named `hub2_vcn-IGW` in the `hub2_vcn` VCN.**

   <img width="1644" alt="image" src="https://github.com/user-attachments/assets/6e9bc04b-714c-47a6-a5f6-e8e137b68b9f" />

2. **Create a Dynamic Routing Gateway (DRG) named `hub2-spoke2_DRG` in the `hub2_network_compartment`, and then create the corresponding VCN attachments.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/76c3e9e2-b207-4222-8d5a-bc78b9957f04" />

   <img width="1643" alt="image" src="https://github.com/user-attachments/assets/3aa8372d-5c23-456b-982b-2b69570f397e" />

   <img width="1643" alt="image" src="https://github.com/user-attachments/assets/e6ca54df-c162-40a4-b409-8648113b53f8" />

# HUB: Create, Configure, and Attach RT

1. **Create a route table named `public_subnet-RT`, configure route rules for both the Internet Gateway and the DRG, and associate the route table with the `public_subnet`.**

   <img width="1656" alt="image" src="https://github.com/user-attachments/assets/62f8ed51-7d15-43ef-90cc-3430e889362e" />

   <img width="1656" alt="image" src="https://github.com/user-attachments/assets/d5eda1e9-8e0d-47f3-95f2-5b7a64307a2f" />

# SPOKE: Create, Configure, and Attach SL

1. **Create security lists named `web_subnet-SL`, `app_subnet-SL`, and `db_subnet-SL` for `web_subnet`, `app_subnet`, and `db_subnet` respectively in `spoke2_vcn`.**

   <img width="1645" alt="image" src="https://github.com/user-attachments/assets/f60bc073-0c94-4f1c-a676-f1c7f035349f" />

2. **In `web_subnet-SL` allow inbound TCP connections on port 80 from any source and allow outbound TCP connections to app_subnet on destination port 80. Attach the security list to the `web_subnet` and remove the default security list association.**

   <img width="1647" alt="image" src="https://github.com/user-attachments/assets/0766c79f-cc54-428d-876e-5cd68c01670b" />

   <img width="1647" alt="image" src="https://github.com/user-attachments/assets/510733e0-ffec-4362-bf59-d22f24812b81" />

3. **In `app_subnet-SL` allow inbound TCP connections from `web_subnet` on port 80, allow inbound SSH access from the `public_subnet` of `hub2_vcn`, allow inbound TCP connections on port 80 and ICMP connections from the `public_subnet` of `hub2_vcn`, and an egress rule allowing all destinations and all protocols. Attach the security list to the `app_subnet` and remove the default security list association.**

   <img width="1647" alt="image" src="https://github.com/user-attachments/assets/7177b40b-7ba2-4c8a-89d0-e7e00f14c355" />

   <img width="1647" alt="image" src="https://github.com/user-attachments/assets/0cf5d89a-482c-46d1-ad1e-664c666c6b56" />

4. **In `db_subnet-SL` allow inbound TCP connections from app_subnet on port 1521 and allow outbound TCP connection to All IAD Services In Oracle Services Network on all ports. Attach the security list to the `db_subnet` and remove the default security list association.**

   <img width="1647" alt="image" src="https://github.com/user-attachments/assets/1fe39a7c-92f0-4e4e-83d9-89e48b2fcbba" />

   <img width="1338" alt="image" src="https://github.com/user-attachments/assets/4bb088c9-31c3-4e5f-a2fc-34c1ca9b1cfc" />

   <img width="1647" alt="image" src="https://github.com/user-attachments/assets/1616f2f4-e666-4864-ba08-e7884409a8c7" />

# SPOKE: Create IGW, NAT, and SGW

1. **Verify DRG Attachment to VCN and create an Internet Gateway named `spoke2_vcn-IGW` in the `spoke2_vcn` VCN**

   <img width="1647" alt="image" src="https://github.com/user-attachments/assets/d142a541-de7c-4f5a-a2b6-bacf3dbfc2d2" />

2. **Create a NAT Gateway named `spoke2_vcn-NAT` in the `spoke2_vcn` VCN**

   <img width="1647" alt="image" src="https://github.com/user-attachments/assets/475488e0-11dd-404d-9348-6fd48fe27398" />

3. **Create a Service Gateway named `spoke2_vcn-SGW` in the `spoke2_vcn` VCN**

   <img width="1647" alt="image" src="https://github.com/user-attachments/assets/df645f82-ea20-485a-990e-0b802cee51d5" />

# SPOKE: Create, Configure, and Attach RT

1. **For a standard three-tier SPOKE VCN, only two route tables are typically required: a Public Route Table for the `web_subnet` and a Private Route Table for the `app_subnet` and `db_subnet`. However, to maximize security and completely isolate the database subnet from the public internet, a dedicated route table should be used for the database tier. Create three route tables named `web_subnet-RT`, `app_subnet-RT`, and `db_subnet-RT` for the `web_subnet`, `app_subnet`, and `db_subnet`, respectively. Configure Internet Gateway route rules in `web_subnet-RT`, configure NAT Gateway, Service Gateway, and DRG route rules in `app_subnet-RT`, and configure only a Service Gateway route rule in `db_subnet-RT`. Finally, associate each route table with its corresponding subnet: `web_subnet-RT` with `web_subnet`, `app_subnet-RT` with `app_subnet`, and `db_subnet-RT` with `db_subnet`.**

   <img width="1658" alt="image" src="https://github.com/user-attachments/assets/898f1dfa-2373-41d7-846a-a1c23824144d" />

   <img width="1657" alt="image" src="https://github.com/user-attachments/assets/36c196e2-d176-4f33-9e0e-010c3a10e02f" />

   <img width="1658" alt="image" src="https://github.com/user-attachments/assets/8f257186-3269-44ae-a794-535abb8eb36a" />

   <img width="1658" alt="image" src="https://github.com/user-attachments/assets/b0c4a605-5d54-450e-a3b1-dec360b08da9" />

   <img width="1658" alt="image" src="https://github.com/user-attachments/assets/da9990da-5383-406b-9425-6670e60755fb" />

   <img width="1658" alt="image" src="https://github.com/user-attachments/assets/3501720d-a7a0-4c25-922f-aad46cd01f83" />

   <img width="1657" alt="image" src="https://github.com/user-attachments/assets/0404f06b-2143-45da-865e-7c2374e28239" />
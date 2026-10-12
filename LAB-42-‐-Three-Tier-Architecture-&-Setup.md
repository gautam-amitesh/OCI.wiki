In OCI, a **three-tier architecture** is a logical design that divides an application into three layers: the **Presentation Tier**, the **Application (Logic/Business) Tier**, and the **Database (Data) Tier**. Each tier is isolated within its own subnet inside a VCN. To ensure security and controlled network access, **Security Lists, Network Security Groups (NSGs)**, and **Route Tables** are configured and applied to the corresponding subnets.

This architecture proposes the creation of two separate application compartments: a `HUB compartment` for **Network and Security Administrators**, and a `SPOKE compartment` for **Application Teams and Database Administrators**.

Within the `HUB compartment`, a **HUB VCN** is created that contains a public subnet hosting a **Bastion (Jump) Server**. Within the `SPOKE compartment`, a **SPOKE VCN** is created that contains the following subnets:

- **WEB Subnet (Public Subnet)**: Responsible for receiving incoming user traffic through the **Internet Gateway (IGW)**, filtering traffic using **Load Balancers**, delivering UI assets such as **HTML, CSS, and JavaScript** to users, and routing **HTTP/HTTPS** requests to the backend application tier.
- **APP Subnet (Private Subnet)**: Responsible for executing business logic using a **Compute Instance Pool**. Instances in this subnet cannot be accessed directly from the public internet. Administrative access is restricted to the **Bastion Server** through the **DRG**, while outbound connectivity for software updates and patching is provided through the **NAT Gateway**, and private access to OCI services (Object Storage, Vault, Streaming) over Oracle's internal network fabric is provided via **Service Gateway**.
- **DB Subnet (Private Subnet)**: Responsible for storing and retrieving data using **Autonomous Database** and **Base Database Service**. Databases in this subnet accept connections and queries only from the **Application Tier**, ensuring secure access to backend data resources. To enable private database backups directly to OCI Object Storage and access to OCI Vault for encryption keys without routing through the public internet, **Service Gateway** is used.

This compartmentalized and tiered design enhances security, simplifies administration, and provides clear separation of responsibilities between networking, security, application, and database teams.

<img width="2305" alt="image" src="https://github.com/user-attachments/assets/3e529a21-82dd-49ae-b601-5bf6e0364bb3" />

# Setup

1. **Create the `hub_compartment` within the `root` compartment, and create the `hub_network_compartment` and `hub_compute_and_storage_compartment` within the `hub_compartment`.**

   
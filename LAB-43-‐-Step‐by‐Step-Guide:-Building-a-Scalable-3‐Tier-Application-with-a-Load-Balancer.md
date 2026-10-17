# Compartments

<img width="1192" alt="image" src="https://github.com/user-attachments/assets/b58de49b-576d-455e-a34a-fcd8f9d3f48b" />

## HUB

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/4b3cb181-4038-4b79-b973-499761340b84" />

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/4f50c2c4-b049-46d6-b408-f10a1d04df95" />

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/2e123ad4-85c6-433a-aaaa-6bd867e3474b" />

## SPOKE

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/b1442f85-95d0-4cd7-a6fb-c753b778c971" />

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/9a3d42d3-cb26-4eda-ae30-11fd91125eb6" />

<img width="1656" alt="image" src="https://github.com/user-attachments/assets/66b40ed5-a9de-4086-af69-9e495d24576a" />

***

# VCNs & Subnets

<img width="632" alt="image" src="https://github.com/user-attachments/assets/b82964b0-d9be-40eb-aabc-6398c5981663" />

## HUB

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/248a1784-92ec-446c-badd-80d6a372b954" />

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/904f94ce-352d-4d6f-9ee6-730f459229a2" />

## SPOKE

<img width="1656" alt="image" src="https://github.com/user-attachments/assets/cf728a4b-2952-4831-a0b3-2cb218b7c6fd" />

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/1a0f01d4-da1d-4921-bf9f-0f02f1472472" />

***

# Security Lists

## HUB

**Public Subnet**: Allow inbound SSH access (`TCP port 22`) from authorized sources. Allow outbound connectivity to the `ITSM_subnet`, `all IAD services in the Oracle Services Network`, and the `internet` for the installation of **security patches, operating system updates, and software upgrades**, and permit the corresponding return traffic.

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/a8988de6-65aa-4a91-bf08-52ddbb0b690e" />

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/f250d9d5-afdb-4ba5-9696-96d008b6fec9" />

## SPOKE

**WEB Subnet**: Allow inbound `HTTP` connections from `any source`, and permit the corresponding return traffic. Allow outbound `HTTP` connections to the `ITSM_subnet`, and permit the corresponding return traffic.

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/d4650e23-d418-4827-adfb-f1bc7f15bff6" />

**APP/ITSM Subnet**: Allow inbound `HTTP` connections from `web_subnet`, and permit the corresponding return traffic. Allow inbound `ICMP` connections from `public_subnet` of `ITSM-hub_vcn`, and permit the corresponding return traffic. Allow inbound `SSH` access (`TCP port 22`) from `public_subnet` of `ITSM-hub_vcn`, and permit the corresponding return traffic. Allow inbound `HTTP` connections from `public_subnet` of `ITSM-hub_vcn`, and permit the corresponding return traffic. Allow outbound connectivity to the `public_subnet`, `web_subnet`, `db_subnet`, `Oracle Services Network`, and the `internet` to enable the installation of **update & upgrades**, and permit the corresponding return traffic.

<img width="1809" alt="image" src="https://github.com/user-attachments/assets/133fc9e8-c43d-4626-bbef-3b345f9d47ea" />

**DB Subnet**: Allow inbound `TCP` connections on port `1521` from `ITSM_subnet`, and permit the corresponding return traffic. Allow outbound `TCP` connections to all `IAD services in Oracle Services Network`, and permit the corresponding return traffic.

<img width="1806" alt="image" src="https://github.com/user-attachments/assets/904e6927-4667-4e4b-b547-2094b22106a0" />

***

# Gateways

## DRG

<img width="1864" alt="image" src="https://github.com/user-attachments/assets/ffc76ffa-c9b0-498b-a2e5-6cbad0dff659" />

## HUB

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/a3ad5209-3592-4a3d-8758-6328313b4af8" />

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/0bccf3bd-e70f-40b5-9b61-9a045b0a66a1" />

## SPOKE

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/38326c63-e677-45b2-8a9a-6d31cb434025" />

<img width="1656" alt="image" src="https://github.com/user-attachments/assets/7d8a934c-532c-4b33-a650-a7a3811c6eae" />

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/653862d5-129e-42d3-9cf8-4443176b111d" />

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/f979309e-f767-4437-82f5-25e8735b9802" />

***

# Route Tables & Rules

## HUB

<img width="1656" alt="image" src="https://github.com/user-attachments/assets/50977d0b-880d-48ff-9914-a03e4d9ad79a" />

<img width="1108" alt="image" src="https://github.com/user-attachments/assets/43cc904f-a9dd-4731-be72-5b4d559ed294" />

## SPOKE

**WEB Subnet**:

<img width="1656" alt="image" src="https://github.com/user-attachments/assets/5f889b16-32e2-41a7-b713-280956dbb6bf" />

<img width="1108" alt="image" src="https://github.com/user-attachments/assets/0bab7e64-1097-414e-865a-3ffe3b411d11" />

**ITSM/APP Subnet**:

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/65456c68-c11a-4cea-9f3c-7240f798a4a1" />

<img width="1108" alt="image" src="https://github.com/user-attachments/assets/5acd5814-7b75-4f23-81d8-b73dae5b88cb" />

**DB Subnet**:

<img width="1656" alt="image" src="https://github.com/user-attachments/assets/1e6e5b50-9068-4603-a73e-bfd851274268" />

<img width="1108" alt="image" src="https://github.com/user-attachments/assets/2af962c3-124a-460a-aa08-19793094a9cd" />

***

**So far, I have configured the networking components using the OCI Console. Next, I will deploy a Jump Host named `bastion_server` in the `public_subnet` and an APP Server named `ITSM_server` in the `ITSM_subnet`. On the application server, I will host an `index.html` page that represents the ITSM application.**

**To provide external access to the application, I will deploy a public load balancer (even if I have a single backend server) named `ITSM_servers-LB` in the `web_subnet`. The load balancer will receive incoming web traffic and forward it to the backend server in the `ITSM_subnet`. Users will access the ITSM application through the public IP address of the load balancer rather than directly accessing the backend server.**

<img width="1174" alt="image" src="https://github.com/user-attachments/assets/834f0c2d-aa91-489c-a5ff-6e7c1f6a1324" />

**OCI Load Balancer acts as a buffer between users and backend servers. It receives incoming traffic and allows requests to reach backend servers only when the required ports are permitted by the configured security rules. Through continuous health checks, it monitors the health of backend servers, automatically removing unhealthy instances from the backend set and routing traffic only to healthy backends, helping maintain application availability without service disruption.**

**OCI Load Balancer distributes incoming traffic across backend servers using a configurable load-balancing policy such as Round Robin (deprecated), Weighted Round Robin (OCI default), Least Connections, or IP Hash. These algorithms help ensure that traffic is distributed efficiently across available backend servers.**

**In modern application architectures, instead of deploying a single large server, we deploy multiple identical instances and add them to a server pool. This approach is known as horizontal scaling (scaling out). To ensure that all active instances are utilized efficiently, incoming traffic is distributed among them using a load-balancing algorithm selected based on the application's requirements and traffic patterns. OCI Load Balancer supports the following load-balancing policies:**

- **Round Robin (deprecated)**: Round Robin is the simplest load balancing strategy, where incoming requests are distributed among healthy backend servers in a strict sequential order (Server A → Server B → Server C → repeat). This approach assumes that all servers have identical configurations (CPU/RAM) and that every request requires the same amount of processing time. In real-world scenarios, however, request processing times often vary. As a result, a server may already be busy handling existing requests when its turn comes again, causing the load balancer to continue routing additional requests to it, which can lead the server to choke.

<img width="1764" alt="image" src="https://github.com/user-attachments/assets/27263bab-5571-4397-bc37-ddc7c54a3ef2" />

1. **Weighted Round Robin (default)**: Weighted Round Robin addresses the unequal hardware limitation of basic Round Robin by assigning an integer weight to each backend node based on its compute shape. For example, if we have an older 4-core instance A (Weight = 1) and a modern 16-core compute instance B (Weight = 3), the load balancer distributes requests in a 3:1 ratio (Server A → Server B → Server B → Server B → repeat). This approach is ideal for transitional infrastructures where servers have different capacities, such as running legacy servers alongside newer high-spec nodes or combining smaller compute shapes with larger Bare Metal instances.

<img width="2354" alt="image" src="https://github.com/user-attachments/assets/39537fee-083a-43fe-a839-598ed117a25b" />

2. **Least Connections**: Least Connections takes a more dynamic approach than following a fixed sequence. Instead of distributing requests in a rigid order, it evaluates the current traffic state and routes each new request to the server with the fewest active, open client connections. This helps prevent server overload when workloads are uneven or unpredictable. By continuously balancing traffic based on real-time connection counts, it ensures that no single server becomes overwhelmed with long-running requests while other servers remain underutilized.

<img width="1175" alt="image" src="https://github.com/user-attachments/assets/6905e636-e3a0-4f94-bcd4-f5e0b303edc8" />

3. **IP Hash**: IP Hash takes the client's source IP address (and sometimes the destination IP/port), passes it through a mathematical hashing function, and maps the resulting hash value to a specific backend server. As long as the client's IP address remains unchanged, every request from that user is directed to the same backend instance, without the load balancer needing to inject tracking cookies or maintain state tables in memory. This makes it a simple way to achieve session persistence. However, IP Hash has an important limitation. If thousands of users are behind a single corporate NAT proxy or a university network, they all share the same public IP address. In that scenario, IP Hash maps all of those users to the same backend server, unintentionally creating a massive hotspot and resulting in an uneven distribution of traffic across the backend pool.

<img width="1175" alt="image" src="https://github.com/user-attachments/assets/32a7bab7-0fbc-4c34-aaf2-702b378a5b98" />

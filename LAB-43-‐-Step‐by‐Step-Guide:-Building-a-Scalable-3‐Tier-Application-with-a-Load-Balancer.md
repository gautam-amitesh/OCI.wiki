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

<img width="1657" alt="image" src="https://github.com/user-attachments/assets/4a347936-cc6b-44b0-a7bf-5dad8f1c7086" />

**APP/ITSM Subnet**: Allow inbound `HTTP` connections from `web_subnet`, and permit the corresponding return traffic. Allow inbound `ICMP` connections from `public_subnet` of `ITSM-hub_vcn`, and permit the corresponding return traffic. Allow inbound `SSH` access (`TCP port 22`) from `public_subnet` of `ITSM-hub_vcn`, and permit the corresponding return traffic. Allow inbound `HTTP` connections from `public_subnet` of `ITSM-hub_vcn`, and permit the corresponding return traffic. Allow outbound connectivity to the `public_subnet`, `web_subnet`, `db_subnet`, `Oracle Services Network`, and the `internet` to enable the installation of **update & upgrades**, and permit the corresponding return traffic.

<img width="1809" alt="image" src="https://github.com/user-attachments/assets/133fc9e8-c43d-4626-bbef-3b345f9d47ea" />

<img width="1656" alt="image" src="https://github.com/user-attachments/assets/f53d5130-e688-41dc-9005-cc0531364b6f" />

**DB Subnet**: Allow inbound `TCP` connections on port `1521` from `ITSM_subnet`, and permit the corresponding return traffic. Allow outbound `TCP` connections to all `IAD services in Oracle Services Network`, and permit the corresponding return traffic.

<img width="1806" alt="image" src="https://github.com/user-attachments/assets/904e6927-4667-4e4b-b547-2094b22106a0" />

<img width="1656" alt="image" src="https://github.com/user-attachments/assets/65b78c5f-b908-4348-a9b6-c98542861075" />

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

# Deploy Jump Host & Backend Server

**So far, I have configured the networking components using the OCI Console. Next, I will deploy a Jump Host named `bastion_server` in the `public_subnet` and an APP Server named `ITSM_server` in the `ITSM_subnet`. On the application server, I will host an `index.html` page that represents the ITSM application.**

## Deploy `bastion_server`

<img width="1111" alt="image" src="https://github.com/user-attachments/assets/90577685-914e-473c-8b7b-308d6de77dc1" />

<img width="885" alt="image" src="https://github.com/user-attachments/assets/15d4fee7-149a-40bd-bfd3-d047add5a7c0" />

<img width="885" alt="image" src="https://github.com/user-attachments/assets/ed71d43e-85ac-401e-a3aa-7cc71ec5f9c7" />

<img width="885" alt="image" src="https://github.com/user-attachments/assets/9d93866b-e590-4e94-8f78-2282fc735364" />

## Setup `bastion_server`

<img width="1919" alt="image" src="https://github.com/user-attachments/assets/955940e2-ebb3-401c-8db0-61af427bfb05" />

```
ssh -i /path-to-private-key opc@public-IP
```

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/b2aa9edf-e9ae-4acf-bf37-1a6d181d7781" />

```
sudo dnf install telnet
```

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/2e96dc12-f35c-4bb8-bf82-24938325c988" />

```
sudo su - root
```
```
mkdir ssh-keys
```
```
vi /root/ssh-keys/private_key.pem
```

<img width="665" alt="image" src="https://github.com/user-attachments/assets/3934534f-81a0-4eec-b372-3be2ad4e444c" />

```
:wq
```

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/d7f87ae7-7e45-4de1-a5f3-07da9f11076e" />

```
chmod 400 ssh-keys
```

## Deploy `ITSM_server`

<img width="1111" alt="image" src="https://github.com/user-attachments/assets/950a7887-fb43-4780-ac00-1d6ae5867b2c" />

<img width="885" alt="image" src="https://github.com/user-attachments/assets/a9484b52-e766-49a4-b190-17d13ba6ef93" />

<img width="885" alt="image" src="https://github.com/user-attachments/assets/475dff98-63ed-4015-955f-8b55eababb7c" />

<img width="885" alt="image" src="https://github.com/user-attachments/assets/b84623b5-a87f-490d-835b-373118450751" />

## Setup `ITSM_server`

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/5d68b7e2-150f-4548-8a8b-1be7b6db6074" />

```
ssh -i /root/ssh-keys/private_key.pem opc@private-IP
```

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/fe1ded99-0747-485a-bdf2-afd8f8da8d8f" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/904da8c5-5d9e-4604-8144-b0f224231a61" />

**If you are unable to connect to internet to download package but your connection seems complete then navigate to your `ITSM_subnet-RT` and delete route to `Service Gateway` and try again, run following command.**
```
sudo dnf install httpd
```

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/d5b7f9be-0fe7-4ce3-902c-fbe3dac90be3" />

```
sudo firewall-cmd --list-all
```
```
sudo firewall-cmd --permanent --add-service=http
```
```
sudo firewall-cmd --reload
```
```
sudo firewall-cmd --list-all
```

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/bd346394-39cb-4985-aefc-03c37b1f2aab" />

```
ping ITSM_server-IP
```
```
telnet ITSM_server-IP 80
```

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/6cfd3639-8568-42a8-86d1-229028e67511" />

```
sudo su - root
```
```
cd /var/www/html
```
```
vi index.html
```

<img width="1085" alt="image" src="https://github.com/user-attachments/assets/a7349b28-ac1e-4c75-8ab4-98a2b490e264" />

**GitHub link to html file [Html file Script for ITSM Tool](https://github.com/Ayushi-srivastav/OCI/wiki/Html-file-Script-for-ITSM-Tool)**
```
:wq
```

# Deploy Load Balancer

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

1. **Navigation**

   ```
   Navigation menu > Networking > Load balancer (under Load Balancers)
   ```

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/359fd7db-287a-46d2-b1ac-956a052474ce" />

2. **Click `Create load balancer`**

   <img width="1865" alt="image" src="https://github.com/user-attachments/assets/437e4d19-56cc-46b9-9c44-4dc9fb3eb203" />

3. **Provide a Load Balancer name, select the Visibility type based on your access requirements, and choose the appropriate public IP configuration. Use `Public` visibility when the load balancer must accept traffic from external users over the internet, or `Private` visibility when access is limited to internal users, such as employees within the organization's network. If you select Public visibility, choose `Ephemeral` as the Public IP Address Type to have OCI automatically assign a temporary public IP address.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/374c22db-bc46-42dd-8f9e-03e2a36b3190" />

4. **Select `ITSM-spoke_vcn` as the VCN and `web_subnet` as the subnet. Because the load balancer is deployed in the `web_subnet` (a public subnet), OCI assigns it a public IP address from the subnet's associated public IP space, enabling it to receive traffic from external users.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/01cab2c5-9676-4d8b-8580-e72198c16957" />

5. **Specify the `Load Balancing Policy`, then select the `Compartment` that contains the `backend servers`. Click `Add Instances` and choose the compute instances that will serve as the Backend Servers for the load balancer.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/86a0ca07-c7d0-4973-bd27-34f46488cd1a" />

   <img width="1534" alt="image" src="https://github.com/user-attachments/assets/833c7fc3-85c9-486c-80a7-7a9407f7c35a" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/283d7eb1-13d6-467c-a350-981353154983" />

6. **Specify the `Health Check Policy` by selecting the appropriate `Protocol` and `Port`. The load balancer uses these settings to periodically probe backend servers and verify that they are healthy, responsive, and capable of serving client requests.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/33ed30c1-fce0-4b21-9d09-595d5575d256" />

7. **Provide a `Backend Set Name`, and in the `Security List` section, select `Manually`. This allows you to configure the required security rules yourself rather than having OCI automatically create or update them, giving you greater control over network access and traffic flow to the backend servers.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/ae534093-6c71-49ba-95de-b3042e539c3d" />

8. **Provide a `Listener Name`, select the appropriate `Protocol` and `Port`, and then create the listener. The listener acts as the entry point for client traffic, accepting incoming connections on the specified protocol and port and forwarding them to the associated backend set based on the configured load balancing policy.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/1eded206-0a88-45c2-9907-1268c169ce47" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/266aa296-f5c5-4450-acfb-67341f09f159" />

# Application Testing

**To access the ITSM Application, open any web browser, enter the `Public IP address` of the Load Balancer in the address bar, and press Enter. The load balancer will receive the request and route it to one of the healthy backend servers according to the configured load balancing policy.**

<img width="1687" alt="image" src="https://github.com/user-attachments/assets/e274f31d-02ed-482e-af42-2a8fc65ead63" />

**If you have configured your browser to automatically upgrade all websites to `HTTPS`, as I have done, you may encounter an error similar to the one shown in the image below. This occurs because the load balancer is configured to accept HTTP traffic only and is not listening for HTTPS connections.**

<img width="1919" alt="image" src="https://github.com/user-attachments/assets/161315ea-abcb-43b2-b975-c5dee8d0fc8d" />

**To fix this, go to the browser's address bar and click the URL containing the IP address and click onece again. If the browser has automatically changed the protocol to HTTPS, edit the URL and replace https:// with http://, then press Enter. The browser will then connect to the load balancer using HTTP, which matches the current listener configuration.**

<img width="1919" alt="image" src="https://github.com/user-attachments/assets/a14ed487-fe34-44ca-9422-cbae83036231" />

<img width="1919" alt="image" src="https://github.com/user-attachments/assets/cf928f3a-a868-4618-bd8d-1ef3ab01d32c" />

<img width="1919" height="1169" alt="image" src="https://github.com/user-attachments/assets/2bc5e671-adee-4af8-9ace-c3729c00311f" />
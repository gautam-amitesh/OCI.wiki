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

**So far, I have configured the networking components using the OCI Console. Next, I will deploy a Jump Host named `bastion_server` in the `public_subnet` and an APP Server named `ITSM_server` in the `ITSM_subnet` for testing purposes. On the application server, I will host an `index.html` page that represents the ITSM application.**

**To provide external access to the application, I will deploy a public load balancer named `ITSM_servers-LB` in the `web_subnet`. The load balancer will receive incoming web traffic and forward it to the application server in the `ITSM_subnet`. Users will access the ITSM application through the public IP address of the load balancer rather than directly accessing the application server.**


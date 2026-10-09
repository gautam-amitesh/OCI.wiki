OCI has **native public services** whose native endpoints (network destinations) reside outside customer VCNs and have publicly routable IP addresses by default. Some examples of OCI public services are **Object Storage** and **Archive Storage**. Therefore, to access Object Storage, you need either public internet access (Internet/NAT Gateway) or a **Service Gateway**.

A **Service Gateway** in OCI is a regional component attached to a _**single VCN**_ that enables resources in private subnets to privately access supported OCI public services without exposing traffic to the public internet. It does not require **public IP addresses, NAT Gateways**, or **Internet Gateways** to reach Oracle services because it allows traffic to travel over the **Oracle Cloud network fabric**. Additionally, only resources within the VCN can initiate communication with the service endpoints, while the external services cannot initiate connections back to the VCN.

# Create Service Gateway

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual cloud networks > Spoke VCN > Gateways > Service Gateways
   ```

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/f786dd1e-b25a-49cc-9364-be3fa6ea0fc1" />

2. **Click `Create Service Gateway`**

   <img width="1640" alt="image" src="https://github.com/user-attachments/assets/0d79c45d-1147-491d-9453-f952d291eeec" />

3. **Enter `Name`, select `network-compartment`, select `OCI IAD Object Storage` Service for accessing only Object Storage, and final click `Create Service Gateway`**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/4173e7ac-f9d3-45a3-8dd2-4157a6819113" />

   <img width="1640" alt="image" src="https://github.com/user-attachments/assets/06a23371-953f-4fab-a329-bd612f7fea51" />

# Create Route Rules

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual cloud networks > Spoke VCN > Routing > RT-spoke_vcn-manual > Route Rules
   ```

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/16e7d1de-bf64-4a12-8957-6ece194d5319" />

2. **Click `Add Route Rules`**

   <img width="1654" alt="image" src="https://github.com/user-attachments/assets/dbc88336-efe0-4e00-aa81-f8ff41446252" />

3. **Select `Service Gateway` in `Target Type`**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/d94b0c03-252b-4699-bae7-8dbf4769fb53" />

4. **Select `OCI IAD Object Storage` in `Destination Service`, select `Target Service Gateway Compartment` & `Target Service Gateway`, and finally click `Add Route Rules`**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/3a99260e-09c2-4bd6-8f20-8ac5d717f46b" />

   <img width="1653" alt="image" src="https://github.com/user-attachments/assets/b9a128ce-c082-49ff-bf74-80a2177116b6" />

# Allow Egress Rule

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual cloud networks > Spoke VCN > Security > Security Lists > SL-private_subnet-01-spoke_vcn-manual > Security Rules > Egress Rules
   ```

2. **I have already allowed outbound traffic to `0.0.0.0/0` using `All Protocols`**

   <img width="1904" alt="image" src="https://github.com/user-attachments/assets/9e3172ef-6784-4642-a519-c3a80927bff3" />

# OCI-CLI Installation & Configuration

1. **Install `python3` & `python3-pip` if not already installed**

   ```
   # Verification
   python --version
   python3 -m pip --version

   # Installation
   sudo dnf install python3 python3-pip -y
   ```

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/d495417e-3b58-491c-bfaa-6fd3e828268c" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/1d99cd28-abd4-4159-8ad2-e49eda2b74b9" />

2. **Install `oci-cli` from `pip`**

   ```
   # Installation
   python3 -m pip install oci-cli --upgrade

   # Verification
   oci --version
   ```

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/3b48be41-92a2-4b3d-a5b8-31278df0797d" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/f1a5fe57-a72e-4db9-8dd1-6df1dc6f91d2" />

3. **OCI-CLI Configuration file setup`**

   ```
   oci setup config
   ```

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/fd24ffd7-5a4b-46e8-a3bf-1b0aaf6cff61" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/23cc97ee-97ea-45c0-abe9-1ecfb94e5e8b" />

# Setup API Key in OCI Console

1. **Navigation**

   ```
   Profile > Identity domain: Default > User management > select user (eg. abc1234@gmail.com) > API keys
   ```

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/63e5550d-7f80-4afa-9f9c-feb3c458ab85" />

2. **Choose `Paste a public key`, navigate to the terminal, copy paste the content of `/home/opc/.oci/oci_api_key_public.pem` file, and click `Add`**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/85065047-de07-47b4-8d7b-501d82d74550" />

   <img width="1533" alt="image" src="https://github.com/user-attachments/assets/b7ed964a-deb7-4bff-9f1e-e4e5cc61e8bc" />

3. **Match your fingerprint shown here and click `Close` and now we are ready to upload objects in the bucket**

   <img width="1534" alt="image" src="https://github.com/user-attachments/assets/148db3cb-ba7d-46e1-82ef-a77d2fe777bb" />

# Upload Objects to Bucket using OCI-CLI via Service Gateway

1. **Delete the NAT Gateway to validate that objects can be uploaded to the bucket using only the Service Gateway, since the reverse scenario is possible.**

   <img width="1919" height="714" alt="image" src="https://github.com/user-attachments/assets/d8ada90c-8489-4365-b485-246517e5be0e" />

2. **Create compressed and archived file to test upload**

   ```
   # Create Directory
   mkdir scripts

   # Create Script Files
   touch scripts/script01.sh scripts/script02.sh

   # Verify Creation
   ls -lrth scripts/

   # Create Compressed Archive
   tar -cjvf scripts_20261009.tar.bz2 scripts

   # Verify Creation
   ls -lrth
   ```

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/0cea1568-7d46-44b6-a60c-50b91154e089" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/94446ce7-67bd-45d5-8fed-d82743136a88" />

3. **Run OCI-CLI command to upload this archive file to OCI bucket**

   ```
   oci os object put -bn <bucket-name> --file <archive-name>
   ```

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/2a7f923d-745b-441c-b062-b71ee0305491" />

4. **Verify object upload in bucket via OCI Console**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/fc55407c-313c-4933-97c0-a6f4b9ac0a81" />
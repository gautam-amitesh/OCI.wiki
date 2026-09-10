Earlier, I created a VCN using the **VCN Wizard**, which set up networking in OCI with default settings. These settings included a **VCN, Subnets, Security Lists, Route Table,** and **Gateway**. Now, I want to create the network manually. I prefer a clean start after terminating the current network setup, which is only possible if all **child resources** and **VNIC dependencies** attached to it are detached or destroyed.

# VCN Deletion

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual Cloud Networks
   ```

2. **Click** `Actions` **and then click** `Delete`

   <img width="1654" height="532" alt="image" src="https://github.com/user-attachments/assets/0791e9a3-b0b8-48c5-8761-d34a0d46a23e" />

3. **Check** `Search compartments for resources associated with this VCN.` **and then if you want to scan specific compartments then check** `Specific compartments` **or if you want to scan all compartments then check** `All Compartments`. I have already terminated associated instances so I will only select network compartment. Click `Scan`.

   <img width="1530" height="1016" alt="image" src="https://github.com/user-attachments/assets/ecde6883-1e50-40a0-bbe2-688444a3c297" />

4. **Once scan is completed ensure that you have all required permission to delete resources and click** `Delete All`

   <img width="1518" height="1011" alt="image" src="https://github.com/user-attachments/assets/4f9918cc-6eb0-42fc-bb2c-2149b7c1c421" />

5. **Once deleting is completed you will not see that VCN**

   <img width="1649" height="440" alt="image" src="https://github.com/user-attachments/assets/b2f1994d-40ac-4c35-b3b2-6e03be3983eb" />

# VCN Creation

1. **Click** `Create VCN`

   <img width="1919" height="464" alt="image" src="https://github.com/user-attachments/assets/fa165232-65da-4501-a3b4-287cec0e1c75" />

2. **Provide** `Name` **and select** `Compartment`

   <img width="970" height="226" alt="image" src="https://github.com/user-attachments/assets/001c7448-8fbc-48fd-8e51-06b239c07b59" />

3. **Type** `IPv4 CIDR Blocks` **then click** `Add to list`

   <img width="966" height="220" alt="image" src="https://github.com/user-attachments/assets/9e225661-14d9-429c-bcf3-51eafea10de2" />

4. **Click** `Create VCN`

   <img width="1918" height="1005" alt="image" src="https://github.com/user-attachments/assets/132a6e48-6324-4e79-bf85-a146799f5f36" />

   <img width="1649" height="808" alt="image" src="https://github.com/user-attachments/assets/6392a0c6-7942-4bf4-ac22-726829461187" />

# Create Public Subnet

1. **Navigate to Subnets and click** `Create Subnet`

   <img width="1653" height="599" alt="image" src="https://github.com/user-attachments/assets/1829f845-32c9-41d4-83ff-550c8120e850" />

2. **Provide** `Name` **and select** `Compartment`

   <img width="889" height="215" alt="image" src="https://github.com/user-attachments/assets/4f43486a-a8e3-4492-8530-0e5f8e7a5055" />

3. **Leave** `Subnet Type` **to** `Regional(Recommended)`

   <img width="1284" height="176" alt="image" src="https://github.com/user-attachments/assets/6cf9202c-380f-4f40-a8e9-dd1d48806b0d" />

4. **Provide** `IPv4 CIDR Block`

   <img width="1302" height="246" alt="image" src="https://github.com/user-attachments/assets/0643ce96-4ee8-4d5e-9f08-9e1d4c151910" />

5. **OCI provides** `Default Route Table` **later on we will change it**

   <img width="886" height="96" alt="image" src="https://github.com/user-attachments/assets/d693e40b-08e0-4350-95cb-90ad5704b399" />

6. **I am creating public subnet so I will select** `Public Subnet`

   <img width="1284" height="163" alt="image" src="https://github.com/user-attachments/assets/eb40dcc6-912c-4f4f-a0ee-489adef3700a" />

7. **OCI provides** `Default Security List` **but once I will create custom security list then I will attach it to this subnet**

   <img width="1309" height="209" alt="image" src="https://github.com/user-attachments/assets/bf1955f0-de74-45b0-9eb7-bf0aa95d8754" />

8. **Click** `Create Subnet`

   <img width="1896" height="998" alt="image" src="https://github.com/user-attachments/assets/f8b5a1f1-b223-4580-a796-a127bdb53838" />

# Create Private Subnet

1. **Click** `Create Subnet`

   <img width="1655" height="606" alt="image" src="https://github.com/user-attachments/assets/2200571c-11d2-4146-9278-48cf340d037e" />

2. **Provide** `Name` **and select** `Compartment`

   <img width="880" height="132" alt="image" src="https://github.com/user-attachments/assets/6dd54e79-17da-4cb4-b0c5-3fb025f079e1" />

3. **Leave** `Subnet Type` **to** `Regional(Recommended)`

   <img width="1285" height="180" alt="image" src="https://github.com/user-attachments/assets/86810b5a-ace1-4467-a489-66fe21394f0e" />

4. **Provide** `IPv4 CIDR Block`

   <img width="1291" height="243" alt="image" src="https://github.com/user-attachments/assets/4947e704-4f07-484a-b5ab-f600bc02bcca" />

5. **OCI provides** `Default Route Table` **later on we will change it**

   <img width="829" height="103" alt="image" src="https://github.com/user-attachments/assets/8eb79c6b-1239-498a-8038-533ae8784dd7" />

6. **I am creating private subnet so I will select** `Private Subnet`

   <img width="1293" height="170" alt="image" src="https://github.com/user-attachments/assets/b235fde1-8b93-46d9-99f6-0d30a3b4bf9f" />

7. **OCI provides** `Default Security List` **but once I will create custom security list then I will attach it to this subnet**

   <img width="1247" height="208" alt="image" src="https://github.com/user-attachments/assets/ad976252-b095-4946-a2d9-cfc00fe00242" />

8. **Click** `Create Subnet`

   <img width="1896" height="1006" alt="image" src="https://github.com/user-attachments/assets/9b2d08b5-d1d8-4520-8301-9ae394520a09" />

   <img width="1630" height="630" alt="image" src="https://github.com/user-attachments/assets/b48e2c94-3f90-4bad-8f46-e330e11cfe89" />

# Create Security List

## For Public Subnet

1. **Navigation**

   <img width="1622" height="615" alt="image" src="https://github.com/user-attachments/assets/744ea732-db52-4421-af6b-a774616f8973" />

2. **Click** `Create Security List`

   <img width="1580" height="407" alt="image" src="https://github.com/user-attachments/assets/951a65f2-68ea-4af0-b3c3-14e4dfb972de" />

3. **Provide** `Name` **and select** `Compartment`

   <img width="944" height="242" alt="image" src="https://github.com/user-attachments/assets/6176abf1-73fc-42ac-95d1-df8165a2493e" />

4. **I prefer to add rules while creating SL so click** `Another Ingress Rule` **for ingress rule and click** `Another Egress Rule` **for egress rule and add as many rules you need, I am allowing outgoing connection using all protocol to** `0.0.0.0/0` **for installing telnet but after installation I will remove this egress rule and only** `tcp` **protocol will be left allowed**.

   <img width="1243" height="266" alt="image" src="https://github.com/user-attachments/assets/990404d4-cbf9-4cbc-a702-811c99cf696b" />

   <img width="1273" height="540" alt="image" src="https://github.com/user-attachments/assets/e226193e-19a7-4bff-9a49-034b5d213284" />

   <img width="1261" height="504" alt="image" src="https://github.com/user-attachments/assets/f47b8f46-0bb1-4e53-b94d-0ef78fd953bd" />

   <img width="1275" height="434" alt="image" src="https://github.com/user-attachments/assets/fcb59215-c01f-4443-b5d8-07367ea5b58b" />

   <img width="1275" height="499" alt="image" src="https://github.com/user-attachments/assets/4df06e07-d4e9-4958-9ca4-083b854ae2a3" />

5. **Click** `Create Security List`

   <img width="1898" height="1006" alt="image" src="https://github.com/user-attachments/assets/35fc31fb-a9b1-4ffd-b9ce-88756a7373c6" />

## For Private Subnet

1. **Click** `Create Security List`

   <img width="1623" height="643" alt="image" src="https://github.com/user-attachments/assets/25fdc746-4ec0-4871-be90-de5c5a113b99" />

2. **Provide** `Name` **and select** `Compartment`

   <img width="1004" height="242" alt="image" src="https://github.com/user-attachments/assets/98900020-12c0-4704-898f-30b7515e08db" />

3. **I prefer to add rules while creating SL so click** `Another Ingress Rule` **for ingress rule and click** `Another Egress Rule` **for egress rule and add as many rules you need I don't need egress rule for my private subnet so I will only create ingress rule**

   <img width="1270" height="536" alt="image" src="https://github.com/user-attachments/assets/d14dccc6-dbe0-4964-a156-6547080885ce" />

   <img width="1269" height="492" alt="image" src="https://github.com/user-attachments/assets/541fd589-514e-48ee-8796-d634e052e222" />

4. **Click** `Create Security List`

   <img width="1894" height="991" alt="image" src="https://github.com/user-attachments/assets/d35f43e1-612e-4694-a4e5-bfd9becb057a" />

   <img width="1585" height="508" alt="image" src="https://github.com/user-attachments/assets/a422c451-a687-49d5-88cd-653269428d8e" />

# Add Security Lists

## To Public Subnet

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual Cloud Networks > VCN (specific vcn) > Subnets > public_subnet > Security > Add Security List
   ```

   <img width="1651" height="581" alt="image" src="https://github.com/user-attachments/assets/112511dc-8882-494f-a621-d754a927421b" />

2. **Select** `Compartment`** then select** `Security List` **and finally click** `Add Security List`

   <img width="1919" height="1000" alt="image" src="https://github.com/user-attachments/assets/d7f704b2-14f5-4e13-b9f8-188c92f383d4" />

3. `Remove` **default security list and when confirmation dialogue box appears click** `Remove` **again**

   <img width="1646" height="805" alt="image" src="https://github.com/user-attachments/assets/25c5b88c-b16b-47d2-b6dc-94d130aae9b9" />

   <img width="1627" height="394" alt="image" src="https://github.com/user-attachments/assets/13c89aae-754c-4a64-89e0-b9378feb2e6e" />

## To Private Subnet

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual Cloud Networks > VCN (specific vcn) > Subnets > private_subnet > Security > Add Security List
   ```

   <img width="1650" height="578" alt="image" src="https://github.com/user-attachments/assets/ea384041-17e7-4f3d-b922-29ffff0dbf30" />

2. **Select** `Compartment`** then select** `Security List` **and finally click** `Add Security List`

   <img width="1919" height="1009" alt="image" src="https://github.com/user-attachments/assets/63499165-aaa0-41ca-9fb4-67fdbe5fef9c" />

3. `Remove` **default security list and when confirmation dialogue box appears click** `Remove` **again**

   <img width="1652" height="829" alt="image" src="https://github.com/user-attachments/assets/1535205f-1cf4-4d1d-890e-bf06d91a60f4" />

   <img width="600" height="220" alt="image" src="https://github.com/user-attachments/assets/bdbb71a9-fc41-4e1c-b768-c79cce5b12af" />

   <img width="1628" height="398" alt="image" src="https://github.com/user-attachments/assets/3d71af98-d6cb-42e5-80c3-62d4f4a3afa3" />

# Gateway

**Gateway** is an **intermediary network node** that connects two **distinct networks** operating on different protocols or subnets by acting as the entry and exit point for traffic between them. In OCI, it is created at the VCN level, but it sits on the boundary of the VCN, not inside the VCN or subnet. Think of a gateway as an advanced post office with an IP address that can open an envelope (packet), read where it is trying to go, inspect it, rewrite information if needed, and decide where to send it next.

**Node** is any active physical or virtual device with a distinct network address that is connected to a network and can generate, receive, store, or transmit data. There are two type of **Node**, First one is **Endpoint (Host Nodes)** like, _Laptops, Smartphones, Printers,_ and _Database Servers_. Second one is **Intermediary Nodes** like, _Routers_ and _Gateways_ that handle data forwarding.

**Distinct Networks** are independent communication domains that cannot exchange data directly at the local link level without intermediary translation.

## Create Internet Gateway

**Internet Gateway**: As the name suggests, this is the door of a VCN which allows instances to communicate with the internet.

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual Cloud Networks > VCN (hub_vcn-manual) > Gateways > Internet Gateways > Create Internet Gateway
   ```

   <img width="1915" height="986" alt="image" src="https://github.com/user-attachments/assets/99ea2b52-9f36-4570-8682-4e7312b2065c" />

2. **Give it a** `Name` **and select** `Compartment`

   <img width="906" height="215" alt="image" src="https://github.com/user-attachments/assets/226726c9-f6b0-4e2a-9f6b-11c659991421" />

3. **I have not created route table yet but if you want to associate a route table click** `Advanced options` **then select** `Compartment` **and** `Route Table` **and finally click** `Create Internet Gateway`.

   <img width="1881" height="779" alt="image" src="https://github.com/user-attachments/assets/484a9866-3cad-4d7a-ad0b-d9c72d223083" />

# Routing

**Route** is a single instructional path (one simple rule or direction) that tells a device how to reach a specific destination network. A **Route Table** is the in-memory (device's volatile memory) database where all these individual route instructions live. In OCI, a Route Table is created inside the VCN as a resource, but it is enforced by associating it with subnets (or individual VNIC/gateways).

The **Gateway** is the VCN's exterior door and the **Route Table** is the subnet-level directory that tells packets whether they are allowed to take the route leading to that door.

## Working

**Instance** (private & public IP) >> **Security List** (Egress) >> **Subnet Route Table** >> **Internet Gateway** (private IP => public IP) >> **Remote Server**

**Remote Server** >> **Internet Gateway** >> **Security List** (Ingress) >> **Instance**

## Create Route Table

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual Cloud Networks > VCN (hub_vcn-manual) > Routing > Create Route Table
   ```

   <img width="1919" height="604" alt="image" src="https://github.com/user-attachments/assets/76edbcea-cbcc-423f-8e10-0e5d14daf700" />

2. **Give it a** `Name` **and select** `Compartment`

   <img width="949" height="215" alt="image" src="https://github.com/user-attachments/assets/38940e03-5575-493b-b2d9-0e3e9dac16e5" />

3. **Click** `Another Route Rule` **and select** `Target Type`

   <img width="1282" height="227" alt="image" src="https://github.com/user-attachments/assets/5b57d824-0f76-4529-bc11-b4b027b0129f" />

   <img width="1154" height="378" alt="image" src="https://github.com/user-attachments/assets/59c38e3b-3a2d-4086-a1a4-ec7ddf1e77d5" />

4. **Provide** `Destination CIDR Block` **as** `0.0.0.0/0`, **select** `Compartment`, and **select** `Target Internet Gateway`

   <img width="1248" height="543" alt="image" src="https://github.com/user-attachments/assets/116a0c53-e672-41fb-888d-278845abcfe9" />

5. **Finally click** `Create`

   <img width="1900" height="1018" alt="image" src="https://github.com/user-attachments/assets/d8ea912f-24cc-4ebc-afca-b788aa1965a3" />

   <img width="1632" height="500" alt="image" src="https://github.com/user-attachments/assets/166420d5-53e6-4afd-800e-8e2935b26eaf" />

## Add Route Rules

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual Cloud Networks > VCN (hub_vcn-manual) > Subnets > public_subnet > Actions > Edit
   ```

   <img width="1919" height="961" alt="image" src="https://github.com/user-attachments/assets/5537b870-a6f9-469d-9cdc-e387b54e303a" />

2. **Select** `Route Table` **from the dropdown and click** `Save changes`

   <img width="1517" height="1020" alt="image" src="https://github.com/user-attachments/assets/4527127a-16ff-44e2-a16b-4a90557dbd63" />

3. **Verify the change**

   <img width="1655" height="951" alt="image" src="https://github.com/user-attachments/assets/4bc70d2f-f570-43bb-aefb-7ae145ae7f42" />

# Create Private & Public Instance

<img width="1653" height="613" alt="image" src="https://github.com/user-attachments/assets/ca3d5f53-5c7a-43b5-a9eb-5221a3f70dfe" />

1. **Log in** `bastion_server`

   <img width="1123" height="357" alt="image" src="https://github.com/user-attachments/assets/849210fb-02c5-49fc-9979-ad6e9b2c3322" />

2. **Test ping to** `amazon_server`

   <img width="619" height="201" alt="image" src="https://github.com/user-attachments/assets/838cce35-2248-4c97-adb0-3d70b23483e9" />

3. **Install** `telnet` **in** `bastion_server` **and test** `TCP` **connectivity on Port** `22` **of** `amazon_server`

   <img width="1919" height="925" alt="image" src="https://github.com/user-attachments/assets/66ef1671-45af-42fb-8a2b-53311316bac4" />

4. **Let's create private key and try to log in** `amazon_server` **from** `bastion_server`

   <img width="811" height="696" alt="image" src="https://github.com/user-attachments/assets/356e84ce-f812-4c41-acb5-31e54eab279a" />

# Working

<img width="1434" height="881" alt="image" src="https://github.com/user-attachments/assets/c73cf028-8bad-46da-98a5-9021cbe76aae" />

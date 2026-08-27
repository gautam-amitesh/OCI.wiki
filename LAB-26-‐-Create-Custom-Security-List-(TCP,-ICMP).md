It is considered a good practice to remove the `default security list` from the subnet after adding `custom security list`. We first `create` security list in OCI then we add it to required subnet.

# Create Security List

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual cloud networks > VCN Name (hub-vcn) > Security > Create Security List
   ```

   <img width="1902" height="643" alt="image" src="https://github.com/user-attachments/assets/8588dc39-3642-43eb-8f8e-4d4469f02fd6" />

2. Give it a `Name`, select `network compartment`, and click `Create Security List`

   <img width="1919" height="971" alt="image" src="https://github.com/user-attachments/assets/f1858a8b-1e1b-483b-8d0c-e5b7a0cf0dc3" />

# Add Security List to Subnet

1. **Navigation**

   ```
   Navigation menu > Networking > Virtual cloud networks > VCN Name (hub-vcn) > Subnets > Public Subnet > Security > Add Security List
   ```

   <img width="1919" height="621" alt="image" src="https://github.com/user-attachments/assets/48d93642-23af-4536-8327-903660bb0f8c" />

2. Select `network compartment` in compartment, select `custom_SL-public_subnet-TCP-ICMP` in Security List, and click `Add Security List`

   <img width="1919" height="977" alt="image" src="https://github.com/user-attachments/assets/588c7583-c3a1-4cf4-8e5a-faad7ff7c79b" />

# Create **Security Rules**

1. In the public subnet's security tab click on newly added custom security list and navigate to `Security rules` section

   <img width="1919" height="572" alt="image" src="https://github.com/user-attachments/assets/e1e467d4-4cb1-4de5-ae07-7525ae972f72" />

   <img width="1919" height="883" alt="image" src="https://github.com/user-attachments/assets/aad0d04d-e0ff-4a16-bb42-19726924b3b2" />

2. Now first we will create `Ingress` rule which allow remote login and ICMP from specific IP Address

   <img width="1919" height="979" alt="image" src="https://github.com/user-attachments/assets/2c96ebc8-8169-4622-ba28-5c59abaaa258" />

3. Now we will create `Egress` rule which allow ICMP from specific IP Address

   <img width="1918" height="976" alt="image" src="https://github.com/user-attachments/assets/00db2020-fbae-460f-bdfb-fbe7e05e9b69" />

# Testing

Currently I have single instance (Bastion Server) in my Public Subnet and I don't want to create another instance in this case there are two ways to check either I can send packets from my instance to `google.com` or I can send packets to my instance using `Command Prompt`

## Sending Packets to Instance

1. Open CMD in Windows

   <img width="1108" height="615" alt="image" src="https://github.com/user-attachments/assets/a6fe4733-b7ac-4d40-b4fa-80ade2852d4f" />

2. Run `ping` command with `public IP` of instance

   <img width="1681" height="289" alt="image" src="https://github.com/user-attachments/assets/f3b61715-bacd-46e3-ac3e-c9f701264b05" />

   <img width="519" height="375" alt="image" src="https://github.com/user-attachments/assets/da7fd844-f280-4906-a5d3-b271e269b4e8" />

3. It worked because above I created Ingress and Egress rules allowing ICMP for my IP Address

   <img width="1663" height="718" alt="image" src="https://github.com/user-attachments/assets/25018bf8-8aed-42d9-8e23-e06905c87f6b" />

## Sending Packets from Instance

1. First of all I need to allow `ICMP` communication for all IPs in Egress for that I would like to edit the rule I created earlier

   <img width="1498" height="964" alt="image" src="https://github.com/user-attachments/assets/f66f37df-0209-42f9-a508-ae8092dde1f8" />

2. Now run `ping` command in PuTTY

   <img width="963" height="364" alt="image" src="https://github.com/user-attachments/assets/d3e923e0-ed03-4112-945a-00444aa1785d" />

## Remove Security List

Navigate there from where we added the security list to our public subnet, click on three dot `Actions` menu of the particular security list, and click on `Remove`. Confirm by clicking `Remove` when prompted again

<img width="1919" height="753" alt="image" src="https://github.com/user-attachments/assets/8076a2dc-e606-4b5d-9e88-80b7d7f843f5" />

<img width="768" height="292" alt="image" src="https://github.com/user-attachments/assets/c1886035-c416-4eb0-a198-c48dcbe44311" />

## Terminate Security List

Although it is not recommended to terminate active custom security list but in case if we need to terminate an inactive custom SL, navigate there from where we created the security list in our tenancy, click on three dot `Actions` menu of the particular security list (can't terminate default), and click on `Terminate`. Confirm by clicking `Terminate` when prompted again. I am admin in my tenancy so I am able to do so but if you are not an admin then you will need to add poilicy statment for example: `Allow group <group_name> to manage virtual-network-family in compartment <compartment_name>`

<img width="1919" height="625" alt="image" src="https://github.com/user-attachments/assets/99104a9e-32fd-44fd-9ad9-772384c1b7a2" />

<img width="582" height="246" alt="image" src="https://github.com/user-attachments/assets/a111c2c2-1a18-4d99-9513-e835e7cea69c" />

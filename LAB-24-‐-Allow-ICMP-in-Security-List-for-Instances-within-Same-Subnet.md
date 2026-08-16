I have two instances `test-server-01` and `bastion_server_01` in same public subnet `10.0.0.0/24` now we will test `ping` command with different security list settings.

# Navigation

1. **Create Security List**

   ```
   Navigation menu > Networking > Virtual cloud networks > VCN (hub-vcn) > Security
   ```

   <img width="1918" height="796" alt="image" src="https://github.com/user-attachments/assets/c9ed235c-d979-47d5-9b86-9e1efd9fcde7" />

2. **Add Security List**

   ```
   Navigation menu > Networking > Virtual cloud networks > VCN (hub-vcn) > Subnets > public subnet (public subnet-hub-vcn) > Security > 
   ```

   <img width="1919" height="721" alt="image" src="https://github.com/user-attachments/assets/13652047-6473-4dcf-be77-1af5f427ce71" />

# Default (Stateful Egress Only)

When we create VCN and Subnet by default OCI provides a security list which helps us to login remotely via SSH but don't allow ICMP Type 8 and Type 0 due to which when we will `ping` it will not work.

<img width="1918" height="735" alt="image" src="https://github.com/user-attachments/assets/f05b5bad-47cc-4cb0-93af-86b38238313f" />

<img width="1493" height="515" alt="image" src="https://github.com/user-attachments/assets/a6aad704-a83e-4b31-a71c-325e74e54d4d" />

<img width="1481" height="454" alt="image" src="https://github.com/user-attachments/assets/9efafc9a-c2e1-43f6-ac27-01597a1070ba" />

1. First login to both instances and get the private IP of both instances which we will use for connection

   ```
   hostname -i
   ```

   <img width="1911" height="210" alt="image" src="https://github.com/user-attachments/assets/47c1ebf0-ce7f-47a3-b004-e0badf0298c2" />

2. Now run the ping command on `bastion_server_01` it successfully sent packet to `test-server-01` due to active egress rule for all, the packet arrives at `test-server-01` and its ingress rule drops the packet and the ping fails.

   <img width="1919" height="267" alt="image" src="https://github.com/user-attachments/assets/b128e4d4-ff85-4de3-a55b-53a30f6dba2c" />

3. Now run the ping command on `test-server-01` you will see that now it works. Actually the ping didn't really worked but we have successfully exploited the firewall, due to active connection tracking when we run ping on `test-server-01` it sent packet to `bastion_server_01` and expecting return traffic and then it receives the packet sent previously by `bastion_server_01` due to which we see that its working.

   <img width="1919" height="381" alt="image" src="https://github.com/user-attachments/assets/869554e0-191c-4aba-916c-0a8a69e1158c" />

# Enable Stateless in default Egress Rules for ICMP

When we enable stateless in default egress rules then we will see that even if we run ping in both terminal we will not see ping working.

1. To enable Stateless click on actions menu of particular egress rule and click edit then enable Stateless and click `Save changes`

   <img width="1481" height="382" alt="image" src="https://github.com/user-attachments/assets/7421ad1e-e8f5-4b4e-8883-ae6f3c708ab4" />

   <img width="1487" height="874" alt="image" src="https://github.com/user-attachments/assets/78022b07-6791-46f2-be03-f7b297445fb0" />

   <img width="1491" height="387" alt="image" src="https://github.com/user-attachments/assets/5adb9311-51ab-409e-8c9e-c480b781a2da" />

2. Now lets test ping again first run in `bastion_server_01` it fails

   <img width="1919" height="133" alt="image" src="https://github.com/user-attachments/assets/e0e2a813-ad08-445e-87e5-78c9593760cd" />

3. Now try ping in `test-server-01` which also fails because we fixed the loophole by enabling stateless

   <img width="1919" height="217" alt="image" src="https://github.com/user-attachments/assets/cf51557e-faab-40be-a97c-f1160c543b83" />

# Enable Stateless Ingress & Stateless Egress Rules for ICMP

1. First lets remove all ingress and egress rules associated with ICMP to make the interface clean but **don't touch the default TCP ingress rule**

   <img width="1511" height="853" alt="image" src="https://github.com/user-attachments/assets/7b060c27-6750-447a-a8c9-bb9f63e8dc80" />

2. Now first add the ingress rule, Enable `Stateless`, provide public subnet CIDR in `Source CIDR`, select `ICMP`, provide relevant `Description`, and click `Add Ingress Rules`

   <img width="1846" height="874" alt="image" src="https://github.com/user-attachments/assets/6dd7a6eb-7726-471d-9d40-665a61b34bca" />

3. Now lets add the egress rule, Enable `Stateless`, provide public subnet CIDR in `Destination CIDR`, select `ICMP`, provide relevant `Description`, and click `Add Egress Rules`

   <img width="1835" height="761" alt="image" src="https://github.com/user-attachments/assets/7eec5e8b-3827-4401-a77a-7d95b5d8ca6d" />

4. Now lets test ping again first run in `bastion_server_01` it works

   <img width="1917" height="237" alt="image" src="https://github.com/user-attachments/assets/004e4ec0-d333-4bd8-9650-303ac473e430" />

5. Now try ping in `test-server-01` which also works

   <img width="1919" height="271" alt="image" src="https://github.com/user-attachments/assets/aad6bbaf-5db5-457e-bff5-c84cff01649b" />

# Enable Stateful Ingress & Stateful Egress Rules for ICMP

1. We just need to edit both rules one by one to disable `Stateless`

   <img width="1458" height="872" alt="image" src="https://github.com/user-attachments/assets/b7112fd2-037a-4294-87fd-79d1bfa7c81c" />

   <img width="1458" height="880" alt="image" src="https://github.com/user-attachments/assets/b7ef613a-ad58-4ce2-b618-b13900d123d3" />

2. Now lets test ping again first run in `bastion_server_01` it works

   <img width="1919" height="195" alt="image" src="https://github.com/user-attachments/assets/224f20ff-550c-4ea8-bf71-af173317664e" />

3. Now try ping in `test-server-01` which also works

   <img width="1919" height="252" alt="image" src="https://github.com/user-attachments/assets/26ca96d3-ecfe-498f-b560-e43dc80bb4c3" />

# Stateful Ingress Only

1. We need to delete Egress rules for ICMP and as we already have Stateful Ingress for ICMP we don't need to do anything else

   <img width="1557" height="842" alt="image" src="https://github.com/user-attachments/assets/78b4d45b-8fb2-4504-8b30-7cc1de9de2e7" />

2. Now lets test ping again first run in `bastion_server_01` it fails

   <img width="1919" height="159" alt="image" src="https://github.com/user-attachments/assets/2a4da5cc-c838-4954-bd9d-9ff30730a910" />

3. Now try ping in `test-server-01` which also fails

   <img width="1919" height="156" alt="image" src="https://github.com/user-attachments/assets/aba73753-bbf9-43b3-a565-34bbbef015de" />

# Stateless Ingress Only

1. We need to enable Stateless in Ingress Rules for ICMP

   <img width="1458" height="887" alt="image" src="https://github.com/user-attachments/assets/ed1a0b58-0784-43fa-a21e-abe0a11820e8" />

   <img width="1533" height="838" alt="image" src="https://github.com/user-attachments/assets/971e2ef9-8ad6-4d54-88be-9a792ef7c007" />

2. Now lets test ping again first run in `bastion_server_01` it fails

   <img width="1919" height="355" alt="image" src="https://github.com/user-attachments/assets/0225e856-c421-4b01-9943-130d8548e1e4" />

3. Now try ping in `test-server-01` which also fails

   <img width="1919" height="327" alt="image" src="https://github.com/user-attachments/assets/ace4e119-a35f-4667-9407-645953270b29" />
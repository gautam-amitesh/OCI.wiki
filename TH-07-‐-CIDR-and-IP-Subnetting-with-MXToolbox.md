# CIDR 
**CIDR** stands for _Classless Inter-Domain Routing_, which is an IP addressing method used to allocate IP addresses efficiently and route internet traffic. `10.0.0.0` is a simple 32-bit number, and by reading this number, a router does not know the name of a network. However, `10.0.0.0/8` expresses a range of IP addresses, which tells a router how large that specific network is. The `/` symbol we see, along with the number following it, is called **CIDR notation**. The CIDR notation indicates how many bits are locked in a 32-bit IP address starting from the left. These locked bits represent the `Network ID` (building), while the remaining unlocked bits represent the `Host IDs` (specific systems).

## Conclusion
Originally IP addresses were provided in **CLASSES** (Class A, Class B, and Class C) and every class have a specified ammount of IPs so you get a massive block of addresses whether you need that much or not which means there was no any in-between option to choose. This was the wastage of lots of IPs and then comes **CIDR** which was the hotfix and subnetting is the practical application of that fix

Originally, IP addresses were provided in **CLASSES** (Class A, Class B, and Class C), and every class had a specified amount of IPs. As a result, you received a massive block of addresses whether you needed that many or not, which meant there was no in‑between option to choose. This led to the huge wastage of many IPs. Then came **CIDR**, which served as the hotfix, and **subnetting** became the practical application of that fix.

# IP Subnetting
Subnetting is the process of taking large block of IP addresses and mathematically slicing it into smaller networks (subnets) according to the ammount of IP addresses needed from a particular **RFC 1918 CLASS**. 

## Subnet Masking
Subnet Masking is somehow similar thing as IP Subnetting where we actually freeze some parts (eg. /8) of an 32-bit IP from the left and the rest of the parts can still be changed to get unique IPs.

## IP Subnetting with MXToolbox
* Open this website in a new tab [MXToolbox](https://mxtoolbox.com/subnetcalculator.aspx)
* Provide a RFC 1918 Private IP eg. `10.0.0.0`

<img width="1043" height="187" alt="image" src="https://github.com/user-attachments/assets/2b0fa457-951c-4090-8fcf-4b54aeb99f8e" />

* Click on dropdown menu

<img width="250" height="562" alt="image" src="https://github.com/user-attachments/assets/de0dc0cc-dc0c-4c23-93b7-25c055ea320c" />

* According to how much IPs you need select CIDR suffix for that like I want 16 of it

<img width="227" height="501" alt="image" src="https://github.com/user-attachments/assets/9a356bdc-3662-4c93-beca-2b2380a316ec" />

* You will see the output details

<img width="1007" height="382" alt="image" src="https://github.com/user-attachments/assets/948baeb0-1712-4a7e-8be3-2428d7d06887" />

### Creating separate networks out of single network (splitting subnet into subnets)
* suppose to divide a network into two networks having equal ammount of IPs eg. `10.0.0.0/16` into two 256 IPs
* first network we choose `10.0.0.0/24`

<img width="1007" height="378" alt="image" src="https://github.com/user-attachments/assets/dae08a55-04a5-42d2-94b3-d7be57253652" />

* second network we choose `10.0.1.0/24`

<img width="1013" height="376" alt="image" src="https://github.com/user-attachments/assets/40a07f47-b2dd-49df-aea3-8e01991c3148" />

* we can choose 255 networks like this eg. `10.0.0.0/24`, `10.0.1.0/24`, `10.0.2.0/24`, `10.0.3.0/24`, `10.0.4.0/24`, `10.0.5.0/24` ..., and each network consists of 255 IPs.
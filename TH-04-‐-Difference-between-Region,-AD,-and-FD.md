# Region
The **country** or the **city** a cloud provider choose to create a data center is called _region_.
***
<img width="1918" height="80" alt="image" src="https://github.com/user-attachments/assets/c79d6b98-8f7d-4916-9036-4e4aa0c8f6b9" />
<img width="500" height="317" alt="image" src="https://github.com/user-attachments/assets/1b5b6b18-8919-46c2-b75d-9acb198d2782" />
<img width="1024" height="380" alt="image" src="https://github.com/user-attachments/assets/8e59bf90-e039-40c7-8e29-b25e0afdfdb4" />

***

# AD
AD stands for **Availability Domain** which is just a data center where servers are stored. It is recommended to have atleast 1 AD and maximum of 3 AD, it is a fail safe mechanism. When creating data center in a country or city cloud provider choose locations where to store servers which is upto 3 locations and minimum of 1 location.

## Criteria for AD
1. far distinct locations
2. different power supply for every location
3. secure place(natural and man-made threat)
4. best networking

## Exception
Some times cloud provider want to build single AD due to selection criteria, area availability, and userbase.

# FD
FD stands for **Fault Domain** which is just server rooms, every AD have 3 FD to create a fail safe mechanism such that if one server have problem other servers can still perform.

<img width="851" height="521" alt="image" src="https://github.com/user-attachments/assets/fe708355-618d-4689-ab47-fd6d844b58bf" />
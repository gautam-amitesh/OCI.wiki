# Compartment
In **OCI** _compartment_ is a logical separation of services inside a tenancy.

## Navigation
To navigate to the `compartment` inside OCI tenancy
```
Navigation menu > Identity & Security > Compartments
```
<img width="1918" height="71" alt="image" src="https://github.com/user-attachments/assets/12102f4d-42f3-40f2-b58b-a7bcc607b8d4" />

***

<img width="323" height="690" alt="image" src="https://github.com/user-attachments/assets/8a1c80ad-cd31-4865-a1a8-c5cc86d33c99" />

***

<img width="582" height="367" alt="image" src="https://github.com/user-attachments/assets/b095bf2e-4f17-4498-8b15-043a7ead3b3a" />

***

<img width="1912" height="508" alt="image" src="https://github.com/user-attachments/assets/fad67304-0820-4e27-8a63-2ed050ac8d50" />


***

## Compartment hierarchy
1. root compartment
2. application compartment
3. service compartment

## Root compartment
Root compartment is the first layer of compartment. When tenancy is created, a root compartment with the same tenancy name is automatically created. In my case `devoncloud01 (root)` is the root compartment.
<img width="1571" height="647" alt="image" src="https://github.com/user-attachments/assets/8d82ab65-07fa-494d-9a74-38ce1620a427" />

***

## Application compartment
Application compartment is the second layer of compartment. It is created to separate each application by its name and for ease of access to services related to a particular application. In my case `hub_compartment` is the application compartment inside root compartment.
<img width="1092" height="366" alt="image" src="https://github.com/user-attachments/assets/053a79db-e811-4ac6-898e-84463d4b1939" />


***

## Service compartment
Service compartment is the third layer of compartment. It is created to separate different services for an application based on the service type. In my case `hub_compute_and_storage_compartment` and `hub_network_compartment` are service compartments inside application compartment.
<img width="1110" height="382" alt="image" src="https://github.com/user-attachments/assets/e5a8d4eb-f742-43a7-8285-118f36ef6429" />
<img width="1118" height="377" alt="image" src="https://github.com/user-attachments/assets/a70ddb00-9873-4fc4-9b17-da7bdbbd22a8" />

<img width="762" height="342" alt="image" src="https://github.com/user-attachments/assets/fa8e83e3-e11a-4cff-85c6-3761d0580cc4" />

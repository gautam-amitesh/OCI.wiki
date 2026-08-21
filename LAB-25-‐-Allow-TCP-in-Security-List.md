We know that a **Default Security List** provided by OCI only let us login to our instance via **SSH Application Layer Protocol** which relies on **TCP Transport Layer Protocol**. When we were performing cleanup in `Default SL` rules we didn't remove that Ingress rule allowing `TCP` at `Port 22` for `All Source` just because we wanted to let users login to that instance but we also didn't want unauthorised users to access our instance so in this case we need to allow `TCP` connection at `Port 22` from specific **Public IP/IPs**. These **Public IPs** are assigned by **Internet Service Provider (ISP)** and depending on the type of service (Dynamic/Static IP) you have subscribed, the _Public IP_ can also change if it is **Dynamic IP** when the router restarts, after power outage, or when ISP refreshes its network. SO, it's recommended to update the Public IP in SL from OCI console daily for secure and smooth login.

We know that the **Default Security List** provided by OCI only allows us to log in to our instance via the **SSH Application Layer Protocol**, which relies on the **TCP Transport Layer Protocol**. While performing cleanup in the `Default SL` rules, we did not remove the ingress rule allowing `TCP` at `Port 22` for `All Sources`, because we wanted users to be able to log in to the instance. However, we also wanted to prevent unauthorized access. Therefore, in this case, we need to allow `TCP` connections at `Port 22` only from specific `Public IP/IPs`. These **Public IPs** are assigned by the **Internet Service Provider (ISP)**, and depending on the type of service (Dynamic/Static IP) you have subscribed to, the `Public IP` may change if it is a **Dynamic IP**—for example, when the router restarts, after a power outage, or when the ISP refreshes its network. Hence, it is recommended to update the `Public IP` in the Security List from the OCI console **everyday** to ensure secure and smooth login.

First lets delete the **Ingress Rule** allowing `TCP` in our **Default SL** to check what happens:

1. Click on the three dot `Actions` menu available in `TCP` rule container and click `Remove`

   <img width="1683" height="900" alt="image" src="https://github.com/user-attachments/assets/abaafc35-5fa6-478c-ba94-49fcce72b47d" />

2. Now when I try to login it shows an error

   <img width="736" height="324" alt="image" src="https://github.com/user-attachments/assets/a15f13d4-a5b8-44fe-b39c-408b8f83e722" />

3. Now lets allow `TCP` connection over `Port 22` but this time I'll add my **Public IP** for that I need to know my IP for that I open [What Is My IP Address](https://whatismyipaddress.com/)

   <img width="1394" height="732" alt="image" src="https://github.com/user-attachments/assets/c8ceaea5-ea4f-437b-9318-faf2a9e200a5" />

   <img width="1624" height="311" alt="image" src="https://github.com/user-attachments/assets/a8f32ea1-dd60-4560-aa67-7900d6d18f89" />

   <img width="1919" height="957" alt="image" src="https://github.com/user-attachments/assets/a629dd15-86db-4c09-a88e-24c6298d6414" />

3. If you want to allow log in from multiple IPs you can do it simply by clicking `Another Ingress Rule` and add same rule for that IP

   <img width="1191" height="518" alt="image" src="https://github.com/user-attachments/assets/76ebd7eb-080b-4972-afb8-168980bae5bd" />

   <img width="1919" height="968" alt="image" src="https://github.com/user-attachments/assets/94038db7-5ff2-44ae-af51-44b1fc620077" />

   <img width="1616" height="402" alt="image" src="https://github.com/user-attachments/assets/10344503-b5d1-4364-b833-cfe1c312402f" />

4. Now lets check log in again

   <img width="747" height="236" alt="image" src="https://github.com/user-attachments/assets/8bc27c26-88f2-4faf-a215-95143cfcb216" />
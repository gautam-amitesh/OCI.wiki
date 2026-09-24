When a user reports that “**the application is down**,” it means the user sent a request but did not receive a response from the application.

When a user sends a request (**TCP packet**), it goes through several checks before it finally reaches the **backend application** (Node/Python/Java). The user’s complaint does not reveal where in the chain the failure occurred; it only indicates that the client was unable to complete the request.

***

<img width="1209" height="141" alt="image" src="https://github.com/user-attachments/assets/b29a7d35-6d15-43ab-9aa2-8375d243467c" />

***

We follow the standard **outside-in** troubleshooting methodology, starting with **Client/Hub Ingress Connectivity**. If that fails, we then move to the **Private Subnet’s Security List and Routing**, followed by the **App Server’s OS Firewall**, then **Verify httpd Running & Listening Status**, and finally the **Backend Application**.

For testing this, there are some prerequisites listed below:

1. **Networking setup includes HUB VCN & Public Subnet, SPOKE VCN & Private Subnet, Security Lists, Route Table, Internet Gateway (Hub), Dynamic Routing Gateway, VCN Attachments, and [NAT Gateway](https://github.com/gautam-amitesh/OCI/wiki/LAB-%E2%80%90-33-NAT-Gateway:-Enabling-Outbound%E2%80%90Initiated-Internet-Access-for-Private-Subnets) (Spoke).**

   <img width="1919" height="450" alt="image" src="https://github.com/user-attachments/assets/ed2ff77e-0ba4-4000-86db-73b4a76cd215" />

   <img width="1919" height="524" alt="image" src="https://github.com/user-attachments/assets/8b7b552e-a87c-482c-ac95-7acbea7dd2e1" />

   <img width="1919" height="524" alt="image" src="https://github.com/user-attachments/assets/5e5ffd0e-2e5c-439a-ad1a-6dea36f74de9" />

   <img width="1906" height="991" alt="image" src="https://github.com/user-attachments/assets/5c5880f2-3b30-413f-8d83-24a7d1c8d648" />

   <img width="1907" height="986" alt="image" src="https://github.com/user-attachments/assets/73ad7d3f-ded0-4aaf-82ef-b50072f96625" />

   When installing the `httpd` package on the **App Server**, we will temporarily need internet access. Therefore, we will create an additional security rule allowing internet traffic through the **NAT Gateway**, and once the installation is complete, we will remove it.

   <img width="1914" height="613" alt="image" src="https://github.com/user-attachments/assets/d7742dc2-ea25-49d7-968f-dbb1de92a3f4" />

   <img width="1919" height="964" alt="image" src="https://github.com/user-attachments/assets/e31edb72-9991-4f6f-92be-9331157befdc" />

   <img width="1919" height="634" alt="image" src="https://github.com/user-attachments/assets/e9afe0c7-19dc-4983-bcba-e627011dbb04" />

   <img width="1919" height="959" alt="image" src="https://github.com/user-attachments/assets/f173d46b-a283-4a5a-9cb4-1fda2483242b" />

   <img width="1903" height="463" alt="image" src="https://github.com/user-attachments/assets/b13037af-c764-45ef-a783-1557bd0b1db0" />

   <img width="1905" height="678" alt="image" src="https://github.com/user-attachments/assets/fd38a2a5-15fb-4c7a-8369-fd98d53f12ba" />

   <img width="1901" height="528" alt="image" src="https://github.com/user-attachments/assets/fc0dcc54-a742-46ea-be9d-8c655bfd29d3" />

2. **Bastion & Application Server setup**

   <img width="1919" height="502" alt="image" src="https://github.com/user-attachments/assets/c8a9df59-f171-42c2-8ad1-ad6abc615446" />

   <img width="1920" height="315" alt="image" src="https://github.com/user-attachments/assets/0d1cb96a-82d3-4105-a7e9-f3ae6a339914" />

   <img width="1919" height="564" alt="image" src="https://github.com/user-attachments/assets/c9f83177-f519-4e56-9c59-2c001c6d0b5f" />

   <img width="1920" height="556" alt="image" src="https://github.com/user-attachments/assets/7fe827c7-9d8f-48d7-9ab1-c4e09fca7f01" />

   Now before installing `httpd` we will update our **Security List**

   <img width="1317" height="432" alt="image" src="https://github.com/user-attachments/assets/f5f15b1c-3587-4846-8de3-117e63b4eee6" />

   <img width="1907" height="989" alt="image" src="https://github.com/user-attachments/assets/fc888eb0-bc09-4d77-93ac-efcf4d7e29b0" />

   ```
   sudo dnf install httpd -y
   ```
   ```
   httpd -v
   ```

   <img width="1919" height="710" alt="image" src="https://github.com/user-attachments/assets/493c807f-5564-4a48-b9b6-d2c7f20b3ac9" />

   <img width="1919" height="965" alt="image" src="https://github.com/user-attachments/assets/16bef82f-dbe2-4b93-a95d-b430017a5055" />

   Our `httpd` installation is complete, which we have verified using `httpd -v`. We can now revert to our previous **Security Rules**.

   <img width="600" height="221" alt="image" src="https://github.com/user-attachments/assets/9376e3ab-7726-4908-8d12-d74a7eb21f26" />

   <img width="1904" height="984" alt="image" src="https://github.com/user-attachments/assets/aad85704-9513-4bcf-80d9-821521d70deb" />

# Testing

1. **First, we will test the connection on port `80` of the `app_server` from the `bastion_server` using `telnet`.**

   ```
   telnet 10.1.0.26 80
   ```

   <img width="1919" height="94" alt="image" src="https://github.com/user-attachments/assets/52901669-71f9-491b-8c68-cb6398b840a5" />

   A connection hang or `Connection timed out` indicates that traffic is being dropped at the **Private Subnet routing or Security List layer**. However, the error we received `telnet: connect to address 10.1.0.26: No route to host` means our **Security List** is properly configured, but the **OS Firewall** of the `app_server` is blocking the connection.

2. **Now we should check on the `app_server` to determine whether the firewall is active. This can be done using `systemctl status firewalld` or `sudo firewall-cmd --state`.**

   ```
   systemctl status firewalld
   ```

   <img width="1919" height="272" alt="image" src="https://github.com/user-attachments/assets/2aad010f-e3bc-4c3d-b952-35283666320e" />

3. **The firewall is active. Now we will check if it is allowing `HTTP` by using `sudo firewall-cmd --list-all`.**

   ```
   sudo firewall-cmd --list-all
   ```

   <img width="1918" height="283" alt="image" src="https://github.com/user-attachments/assets/bb5fc500-0df8-446a-9c5d-4bed81a8a6eb" />

4. **We can see in the above screenshot that the firewall is only allowing `SSH` and `dhcpv6-client`. Therefore, we can either deactivate the firewall which is not considered a good practice or explicitly and permanently allow `http` using `sudo firewall-cmd --permanent --add-service=http`. After that, we need to reload the firewall to apply the change immediately by running `sudo firewall-cmd --reload`. Finally, we will verify the change using `sudo firewall-cmd --list-all`.**

   ```
   sudo firewall-cmd --permanent --add-service=http
   ```
   ```
   sudo firewall-cmd --reload
   ```
   ```
   sudo firewall-cmd --list-all
   ```

   <img width="1919" height="380" alt="image" src="https://github.com/user-attachments/assets/cdeeab0a-c38f-4cc4-a973-51af027f50c5" />

5. **Now we will switch to the `bastion_server` and repeat step 1 to see if it is working.**

   ```
   telnet 10.1.0.26 80
   ```

   <img width="1915" height="76" alt="image" src="https://github.com/user-attachments/assets/da2bff44-8062-4ef7-befd-b73bfe79b1d4" />

6. **Now it is throwing a new error: `telnet: connect to address 10.1.0.26: Connection refused`. Therefore, we should check whether `httpd` is running and listening on port `80`. To do this, first switch to the `app_server`, and then run `sudo systemctl status httpd`.**

   ```
   sudo systemctl status httpd
   ```

   <img width="1918" height="197" alt="image" src="https://github.com/user-attachments/assets/f6d57928-ca43-43ea-bf3c-0c0c178275af" />

7. **When we install `httpd`, it is inactive by default. Therefore, we need to start it using `sudo systemctl start httpd` and verify its status again. We also need to keep the `app_server` logged in; if we log out, the `Apache HTTP Server` might become inactive again.**

   ```
   sudo systemctl start httpd
   ```
   ```
   sudo systemctl status httpd
   ```

   <img width="1915" height="384" alt="image" src="https://github.com/user-attachments/assets/9db81149-5292-4254-838b-0f56d6702570" />

8. **Now it is running, but it should also be listening on port `80` to allow connections. Let’s check this by using: `sudo netstat -plan | grep ':80'`**

   ```
   sudo netstat -plan | grep ':80'
   ```

   <img width="1917" height="198" alt="image" src="https://github.com/user-attachments/assets/c88dceda-7e25-4c4a-a72a-fd774fe864fa" />

   We can see that it has started listening as well. By default, when we start the `Apache HTTP Server`, it also begins listening on port `80`.

9. **Now we can expect to connect without any errors. First, switch back to the `bastion_server` or just open a new terminal to log in to `bastion_server` and let’s try again.**

   ```
   telnet 10.1.0.26 80
   ```

   <img width="1919" height="249" alt="image" src="https://github.com/user-attachments/assets/e66e40e6-eb89-4afc-998d-2bb593efd6bc" />

   Now we can see its connected finally.

# Conclusion

<img width="790" height="820" alt="image" src="https://github.com/user-attachments/assets/e6de0085-d68b-430e-ba9a-f4150a217d4c" />

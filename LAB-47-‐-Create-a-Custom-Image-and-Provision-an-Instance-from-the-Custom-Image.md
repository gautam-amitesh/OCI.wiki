**A company may have several servers to handle customer workloads. As the company grows and scales, it needs to provision additional servers to support the increasing load. In such a scalable environment, maintaining consistency in utility software, dependencies, and security applications across all servers can be challenging because each server would otherwise require manual installation and configuration.**

**To automate this process, we can configure a server with all the required applications, utilities, and security software, and then create a Custom Image from it. New instances can subsequently be launched from this Custom Image, ensuring a consistent configuration, software stack, and operating environment across all servers. We can create custom images for free, but they need to be stored somewhere. This storage is managed by OCI, which _stores custom images in Object Storage_ because they are not typically accessed on a daily basis. Such data can be compressed and archived in a cost-effective storage tier, making Object Storage an ideal choice.**

<img width="978" alt="image" src="https://github.com/user-attachments/assets/e8436557-bc0e-42e8-b1c8-c0fb96ce0edb" />

**To do so, follow the step-by-step guide below.**

1. **Navigate to the `Details` page of the instance for which you want to create a `Custom Image`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/b1822363-6b83-4ed7-babd-7179521ec36c" />

2. **Click the `Actions` button, select `More actions`, and then click `Create custom image`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/bf16ad18-5b25-4312-846f-21bb6bf552e5" />

3. **Select the `Compartment` where you want to create the `Custom Image`, provide a `Custom Image Name`, and click `Create Custom Image`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/28bd4abd-2bb5-4a81-aee0-bac53b8c1416" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/607158a6-925a-4bf1-a2b2-49e3e6656d95" />

4. **Before creating a new instance from this `Custom Image`, verify the applications installed on the source server. In my case, I have installed the `HTTPD` application. Let's also verify that the `HTTPD` service is `installed`, `running`, and `listening` on its configured port. We will use the same checks later to verify the newly created instance.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/7955c331-74e7-4e8d-850e-9d2a9089c5bb" />

   ```
   dnf list installed | wc -l
   ```
   ```
   dnf list installed httpd
   ```
   ```
   systemctl status httpd
   ```
   ```
   sudo netstat -plan | grep ':80'
   ```

5. **Create a new instance from the `Custom Image`.**

   - **Method 1:**

      <img width="1920" alt="image" src="https://github.com/user-attachments/assets/d57cc055-2a72-4412-9bd0-03a5e35dbbe7" />

   - **Method 2:**

      <img width="1920" alt="image" src="https://github.com/user-attachments/assets/884fffd3-dc26-45b1-b6ac-3fad22dbdc01" />

6. **Verify the same configurations and services on `ITSM_server-new` that we previously checked on `ITSM_server`, including the installed applications, service status, and listening ports, to confirm that the `Custom Image` was created and deployed successfully.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/8de0a6de-a515-49f0-be27-fb1b35f7b0c3" />

   ```
   dnf list installed | wc -l
   ```
   ```
   dnf list installed httpd
   ```
   ```
   systemctl status httpd
   ```
   ```
   sudo netstat -plan | grep ':80'
   ```
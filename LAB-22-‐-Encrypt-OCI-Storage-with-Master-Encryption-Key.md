# Encrypting Boot Volume

1. Navigation

   ```
   Navigation menu > Storage > Block Storage > Boot Volumes
   ```

2. Click three dot `Actions` menu of the specific boot volume and click `Assign master encryption key`

   <img width="1917" height="896" alt="image" src="https://github.com/user-attachments/assets/8820106c-2cd2-4149-8629-394cb0dd40dd" />

3. Select `Vault compartment`, `Vault`, `Master encryption key compartment`, and `Master encryption key` then click `Assign`

   <img width="1487" height="900" alt="image" src="https://github.com/user-attachments/assets/bbb7c373-596a-4eeb-8991-850badd9155a" />

4. If it throws an error like shown in below snapshot, most likely you are missing policy

   <img width="1177" height="80" alt="Screenshot 2026-08-02 102634" src="https://github.com/user-attachments/assets/241498f6-840f-4c07-8acb-19b75536287e" />

5. To fix this go to policy creation and click `Create Policy` and fill in the details

   ```
   Allow service blockstorage to use keys in compartment <Your_Compartment_Name>
   Allow group <Your_Group_Name> to use key-delegates in compartment <Your_Compartment_Name>
   Allow group <Your_Group_Name> to use keys in compartment <Your_Compartment_Name>
   ```

   <img width="1040" height="693" alt="image" src="https://github.com/user-attachments/assets/c7f15da4-3286-485b-9a95-1041d5ca7f78" />

6. Now again try to assign key this time it will work

   <img width="1466" height="61" alt="image" src="https://github.com/user-attachments/assets/5ea7a690-0e29-4cc1-bed9-44c7c6491b20" />

7. To unassign master encryption key or to edit it, click `Actions` menu and then `Unassign master encryption key` or `Edit master encryption key`

   <img width="1470" height="531" alt="image" src="https://github.com/user-attachments/assets/7db96a9e-1f91-46cd-9b9c-3172318cbcf9" />

# Encrypting Block Volume

1. Navigation

   ```
   Navigation menu > Storage > Block Storage > Block Volumes
   ```

2. Click three dot `Actions` menu of the specific block volume and click `Assign master encryption key`\

   <img width="1917" height="485" alt="image" src="https://github.com/user-attachments/assets/76f179d7-b550-4547-81eb-a1554d9df431" />

3. Select `Vault compartment`, `Vault`, `Master encryption key compartment`, and `Master encryption key` then click `Assign`

   <img width="1503" height="882" alt="image" src="https://github.com/user-attachments/assets/4a57bfa7-de31-43e7-9f75-7df61b92b7a9" />

   <img width="1480" height="60" alt="image" src="https://github.com/user-attachments/assets/48224ac9-b6aa-423f-b7ed-c36fbd1009f2" />

   <img width="1490" height="57" alt="image" src="https://github.com/user-attachments/assets/7f29cd99-5486-41b8-8e25-7d7049846acd" />

4. To unassign master encryption key or to edit it, click `Actions` menu and then `Unassign master encryption key` or `Edit master encryption key`

   <img width="1552" height="501" alt="image" src="https://github.com/user-attachments/assets/9923d7de-b850-4ece-a29a-93a71be86d7f" />

# Encrypting Bucket

1. Navigation

   ```
   Navigation menu > Storage > Object Storage & Archive Storage > Buckets
   ```

2. Click on the specific bucken name to headover to the details page

   <img width="1917" height="550" alt="image" src="https://github.com/user-attachments/assets/61380e07-d42d-4677-a0f1-7bf6a1f673ae" />

3. On the details page find **Encryption key** and click `Assign key`

   <img width="1566" height="472" alt="image" src="https://github.com/user-attachments/assets/bce728dd-6544-49e9-a740-f3eac6567f92" />

4. Select `Vault compartment`, `Vault`, `Master encryption key compartment`, and `Master encryption key` then click `Assign`

   <img width="1485" height="886" alt="image" src="https://github.com/user-attachments/assets/3744a1dd-e4e1-4206-86db-05c562a2b56b" />

5. If you encounter an error like shown in below snapshot then you will again need to add a policy statement

   <img width="1495" height="161" alt="image" src="https://github.com/user-attachments/assets/909e5334-d85d-4703-8faf-bee1c2b194bd" />

6. To fix this go to policy creation and click `Create Policy` and fill in the details

   ```
   Allow service objectstorage-us-ashburn-1 to use keys in compartment <Your_Compartment_Name>
   ```

   <img width="1835" height="867" alt="image" src="https://github.com/user-attachments/assets/67e63a7a-1a7e-4d89-9dad-bea7db3668a1" />

   <img width="1537" height="607" alt="image" src="https://github.com/user-attachments/assets/be1e3d63-6c2f-4e93-86ec-e8c01f327635" />

7. Let's try again

   <img width="1557" height="697" alt="image" src="https://github.com/user-attachments/assets/6fb8de9c-a991-415c-a302-389c2114b268" />

8. If you want to unassign or edit key you can do it by clicking on the `Actions` menu 

   <img width="1522" height="837" alt="image" src="https://github.com/user-attachments/assets/89baa809-f89a-4f62-be5e-43646f109f5c" />

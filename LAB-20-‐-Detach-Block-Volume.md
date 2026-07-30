Earlier we attached a block volume to an instance first by using the **OCI console** then we got **iSCI attach commands** (updated as **Connect**) which we used in PuTTY terminal. Now we want to detach this block volume from this instance. First, we need to ensure that no any applications are using the volume.  Second, we unmount the filesystem using `umount` command. Third, we remove or comment out any references to this specific volume in our `/etc/fstab` file using `vi` in the PuTTY terminal. Fourth, we run the **iSCSI detach commands** (updated as **Disconnect**) that we obtained earlier when attaching it via the [OCI console](https://github.com/gautam-amitesh/OCI/wiki/LAB-13-%E2%80%90-Create-Block-volume-with-Backup#attach-block-volume-to-an-instance-via-putty). Finally, we detach the volume using the OCI console.

<img width="1530" height="902" alt="image" src="https://github.com/user-attachments/assets/285d04da-b7ab-4719-9087-e62a94531a34" />

***

1. After ensuring that no any applications are using the volume, unmount the volume but before that we want a reference from where we can compare the current state after performing any operation (eg. unmount) so we run `lsblk` and `df -h`

   ```
   lsblk
   ```

   <img width="785" height="302" alt="image" src="https://github.com/user-attachments/assets/073c0d82-ae9c-4bd0-ad60-92a6e5f5544f" />

   ```
   df -h
   ```

   <img width="1065" height="351" alt="image" src="https://github.com/user-attachments/assets/36e6f294-199a-4855-99f1-20f9e672b731" />

   ```
   sudo umount /u01
   ```

   <img width="587" height="70" alt="image" src="https://github.com/user-attachments/assets/755d393a-2148-4d20-a114-9237e5ba6061" />

   ```
   lsblk
   ```
   
   <img width="780" height="322" alt="image" src="https://github.com/user-attachments/assets/792ad857-3da5-40b3-8dd4-542b77488c1c" />

   ```
   df -h
   ```

   <img width="1055" height="300" alt="image" src="https://github.com/user-attachments/assets/a59f30c0-30e5-4350-94bd-eb959f5f563d" />

2. Now we will either comment out the line or delete the line which refernces this volume in `/etc/fstab` file

   ```
   sudo vi /etc/fstab
   ```

   <img width="627" height="55" alt="image" src="https://github.com/user-attachments/assets/f9f2e367-101c-4c92-ad5e-31da25a00b1b" />

   - comment out the line

     ```
     add # before the line
     ```

     <img width="1487" height="856" alt="image" src="https://github.com/user-attachments/assets/1592d04b-9dff-44e4-91e7-01b91199e2a2" />

   - remove the line

     <img width="1510" height="856" alt="image" src="https://github.com/user-attachments/assets/71bca30e-8f85-44a4-b384-fbfc9ecdac7c" />

3. Now we run `iSCSI Disconnect command` which will show a successful message

   ```
   sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:d0e3a79c-4036-4db5-8df5-ea1981e21e46 -p 169.254.2.2:3260 -u
   sudo iscsiadm -m node -o delete -T iqn.2015-12.com.oracleiaas:d0e3a79c-4036-4db5-8df5-ea1981e21e46 -p 169.254.2.2:3260
   ```

   <img width="1895" height="152" alt="image" src="https://github.com/user-attachments/assets/8a54b8d9-f803-41fe-88da-5e66f12d34c8" />

4. Now we will verify if the volume is detached

   ```
   lsblk
   ```

   <img width="772" height="197" alt="image" src="https://github.com/user-attachments/assets/39a151ef-9105-4f31-a5bc-fffdc9dad3c8" />

5. In **OCI console** navigate to `storage details` page of the instance and click the `actions` menu in the `Attached block volumes` section and click `Detach volume`

   ```
   Navigation menu > Compute > Instances > the instance (bastion-server1) > Storage > Actions > Detach
   ```

   - <img width="1850" height="822" alt="image" src="https://github.com/user-attachments/assets/a135b016-9132-48f5-ae38-5e8ebb52718a" />

   - <img width="296" height="345" alt="image" src="https://github.com/user-attachments/assets/ec5a3bdc-f577-475b-954c-06f1f9d0f71b" />

   - <img width="743" height="416" alt="image" src="https://github.com/user-attachments/assets/38eb08e9-d785-4219-b271-67dbddbdb749" />

   - <img width="1492" height="492" alt="image" src="https://github.com/user-attachments/assets/09dc12fc-8870-4f96-af52-0db36e5b517d" />

   - <img width="1483" height="462" alt="image" src="https://github.com/user-attachments/assets/44783d59-a70a-48a9-b8ee-d5600992318e" />

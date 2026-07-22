# Resizing Block Volumes

In **_OCI_** we can't directly shrink or reduce the size of block volume due to which resizing block volume means expanding volume capacity. In OCI **_compute shapes_** and **_block storage_** are managed independently so it is not important to select a flex shape to be able to resize block volume. To resize a block volume first we need to do it in OCI console and then we need to update it via PuTTY terminal.

1. In OCI console navigate to the block volume which you need to resize

   <img width="1917" height="560" alt="image" src="https://github.com/user-attachments/assets/4dbc329b-4d3f-4688-a23c-3fec594b5afb" />

   ```
   Navigation menu > Storage > Block Volumes (under Block Storage)
   ```

2. Click on the particular Block Volume name (bastion_bv1-50GB) and click `Edit`

   <img width="1566" height="172" alt="image" src="https://github.com/user-attachments/assets/d0613222-c202-4cf8-ad8d-6d2712253432" />

3. On the **_Edit block volume_** page increase the size and click `Update`

   <img width="1455" height="357" alt="image" src="https://github.com/user-attachments/assets/0ebbbd9e-b047-4845-9521-2925b04d6d1d" />

   <img width="1501" height="906" alt="image" src="https://github.com/user-attachments/assets/09a78540-29f5-4717-805e-f8352ddf5101" />

4. After clicking `Update` a notice will appear from there copy **_rescan_** commands

   <img width="741" height="435" alt="image" src="https://github.com/user-attachments/assets/fc305037-aca5-4f53-98bb-0d0041bb3a63" />

   ```
   sudo dd iflag=direct if=/dev/<device_name> of=/dev/null count=1
   echo "1" | sudo tee /sys/class/block/<device_name>/device/rescan
   ```

5. Login to instance in PuTTY and run lsblk command to check if volume size is updated but you will see only the physical volume's size is updated

   <img width="786" height="273" alt="image" src="https://github.com/user-attachments/assets/2fb2ab4b-1d1c-4eb8-a464-2f84f8c1c9b9" />

6. Paste the above rescan commands

   <img width="1097" height="147" alt="image" src="https://github.com/user-attachments/assets/f0994bc7-2662-48dd-abe8-4ac4adea172d" />

7. Again run `lsblk` command to check for modifications but you will see change in only block volume not in partition and logical volume

   <img width="772" height="281" alt="image" src="https://github.com/user-attachments/assets/bb69aa52-2bd0-41d5-beee-ec4861746f5d" />

8. We can't see any change in partition so to display detailed information about the partition table of a specific storage device (eg. /dev/sdb) we run below command. It will show 53.7GB instead of 50GB because OCI use GiB (binary) and linux parted utility use standard metric GB (decimal) to display sizes)

   <img width="838" height="240" alt="image" src="https://github.com/user-attachments/assets/0e66e0d4-dd41-43d1-9035-3508d9487dad" />

   ```
   parted /dev/sdb print
   ```

9. We see no change in partition size so we need to extend the partition 1 so that it fills all the remaining unallocated space on the volume

   <img width="1402" height="80" alt="image" src="https://github.com/user-attachments/assets/c3a45f83-3335-49d4-8d06-7f6f65b7a31a" />

   ```
   growpart /dev/sdb 1
   ```

10. We can verify the change using `parted print` or `lsblk`

    <img width="841" height="232" alt="image" src="https://github.com/user-attachments/assets/d5d78fe2-9408-4638-913f-35786e66e8d6" />

    <img width="785" height="311" alt="image" src="https://github.com/user-attachments/assets/5b1ffc64-6399-42ac-8632-cbf5933f70e9" />

    ```
    parted /dev/sdb print
    ```
    ```
    lsblk
    ```

11. Now we need to resize physical volume

    <img width="1077" height="102" alt="image" src="https://github.com/user-attachments/assets/644213c2-ba40-4689-85ef-85a828426f6e" />

    ```
    pvresize /dev/sdb1
    ```

12. To verify the change we run `pvdisplay`

    <img width="898" height="286" alt="image" src="https://github.com/user-attachments/assets/6ec2046c-0487-4d6a-beb7-5b651ffc4edf" />

    ```
    pvdisplay /dev/sdb1
    ```

13. When we run `pvdisplay` we see size grown but Allocated PE remained same so we first need to check Volume Group details which shows Free PE is 2560 which is equal to 10 GiB

    <img width="882" height="528" alt="image" src="https://github.com/user-attachments/assets/731e029c-09e5-44bd-8f26-3ead5adbed40" />

    ```
    vgdisplay vg_u01
    ```

14. We need to expand logical volume to consume all the remaining unallocated free space available in its parent Volume Group

    <img width="1541" height="113" alt="image" src="https://github.com/user-attachments/assets/dd077f60-41ea-4d46-b9c7-89c3b7f1e79c" />

    ```
    lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
    ```

15. We need to verify using `lsblk` which will show us that Logical Volume is resized but when we run `df -h` we still see the same so we need to resize filesystem so that it recognizes and utilizes newly added storage space on a logical volume

    <img width="1227" height="126" alt="image" src="https://github.com/user-attachments/assets/91561a63-e097-4c53-994c-a6c5c8c70a47" />

    ```
    resize2fs /dev/mapper/vg_u01-lv_u01
    ```

16. Now if we verify using `df -h` it we show us the resized filesystem

    <img width="1071" height="322" alt="image" src="https://github.com/user-attachments/assets/5f65d1e0-7672-49b4-a71f-70696dc4d101" />

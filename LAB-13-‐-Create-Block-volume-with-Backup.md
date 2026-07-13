# Block Volume in OCI
In **OCI** a **Block Volume** is a _high-performance, network-attached **storage service**_ that provides persistent _block-level storage_ for compute instances. Think of it as virtual eqivalent of a physical hard drive that is attached to the computer to store and access data, even if the computer becomes inaccessible we can access the data stored in hard drive using another computer. Block volumes allow us to dynamically scale storage capacity from 50 **GB** up to 32 **TB** per volume according to our needs and we can attach up to 32 block volumes to a single instance. In linux we mount a block volume to a local directory in linux which is called **_mount point_** and then OS treats that volume exactly like any other directory.

## Creating Block Volume
```
Navigation menu > Storage > Block Volumes
```
1. On the **Block volumes** page click `Create block volume`
   - <img width="1040" height="348" alt="image" src="https://github.com/user-attachments/assets/e233936c-50d9-494f-b05e-d1f6f1e977f5" />

2. On the new page type volume `Name`
   - <img width="1092" height="208" alt="image" src="https://github.com/user-attachments/assets/0b9c0210-0768-4ce1-a47c-2f9cddaf7862" />

3. From the `Create in compartment` dropdown select the storage compartment
   - <img width="1076" height="252" alt="image" src="https://github.com/user-attachments/assets/958dab62-6c98-48c5-ae39-148ec342a5a8" />

4. From the `Availability domain` dropdown select the same _AD_ in which your _compute instance_ resides
   - <img width="1062" height="245" alt="image" src="https://github.com/user-attachments/assets/1ca4af40-4edf-42de-8e29-7ad8fa857680" />

5. In the **_Volume size and performance_** section there are two options `Default` and `Custom` to customize the block volume select `Custom` which takes two inputs `Volume size (in GB)` and `VPUs type`
   * `Default`
     - <img width="663" height="418" alt="image" src="https://github.com/user-attachments/assets/b2d172cd-3f4b-437f-aecb-4e275894a295" />

   * `Volume size (in GB)`: ranges from **_50 GB_** to **_32 TB_** and volume performance varies with volume size
     - <img width="1080" height="257" alt="image" src="https://github.com/user-attachments/assets/5761622f-c324-4c21-91eb-c337ba3129ef" />
   
   * `Target volume performance`: Represented in **_VPU (Volume Performance Unit)_** select a preferred option from the `VPUs type` dropdown or enable `Performance based auto-tune` which dynamically adjust the volume performance between VPUs specified for default and maximum.
     - <img width="1007" height="491" alt="image" src="https://github.com/user-attachments/assets/9d3fb361-677d-4c38-9f87-4db060a822bf" />
     - <img width="1123" height="706" alt="image" src="https://github.com/user-attachments/assets/8c40d017-1934-4fbd-9242-452b58a59304" />

6. In the **_Backup policies_** section select storage compartment in `Select backup policy compartment` dropdown and in `Select backup policy` dropdown generally we choose `Gold` option which is considered the best option for protection against data loss but according to the type of data and purpose preferred option can change like in case of testing we should generally choose `Bronze` option.
   * <img width="1032" height="137" alt="image" src="https://github.com/user-attachments/assets/dde211f7-0624-47ef-b1b7-473e81b04af6" />

   * `Gold`: Daily incremental backups at midnight
     - <img width="1575" height="241" alt="image" src="https://github.com/user-attachments/assets/af9af906-0022-43bf-b2b3-f0991642e610" />

   * `Silver`: Weekly incremental backups at midnight sunday
     - <img width="1576" height="251" alt="image" src="https://github.com/user-attachments/assets/49124014-f237-4ba0-ae9c-0d74663fee56" />

   * `Bronze`: Monthly incremental backups at midnight on the 1st of the month.
     - <img width="1281" height="212" alt="image" src="https://github.com/user-attachments/assets/83bcc1c4-fadf-454c-984f-2022d07d22aa" />

7. In the **_Cross ad/region replication_** section you can enable it and you can select **_region_**, **_AD_**, type `Volume replica name`, and select `encryption` from the sub section `Cross region replica encryption` but to access this replica you must have an instance in same region/AD. Instead of relying on traditional backups you can create up-to-date standby replicas for disaster recovery, geographical migrations, or business expansion but only if you are subscribed to multi-region then only you can replicate over other region.
   * <img width="1547" height="682" alt="image" src="https://github.com/user-attachments/assets/6d2dfcf3-6730-4622-9125-7a9d85fcfa07" />

8. In the **_Volume encryption_** section we prefer to choose `Encrypt using oracle-managed keys` but we can also choose another option `Encrypt using customer-managed keys` according to client's requirement.
   * <img width="1601" height="250" alt="image" src="https://github.com/user-attachments/assets/d88a745b-9ed1-4b52-a993-061c80f45c1e" />

9. Finally click on `Create block volume`
   * <img width="516" height="92" alt="image" src="https://github.com/user-attachments/assets/cc4f1e05-488e-4cd7-9bf1-9ade87ca8b61" />

## Attach Block Volume to an Instance in OCI
```
Navigation menu > Storage > Block volumes
```
1. On the **Block volumes** page in the right side of **_Applied filters_** click on compartment selection dropdown and select the storage compartment in which you created block volume.
   * <img width="1036" height="606" alt="image" src="https://github.com/user-attachments/assets/f23bcf8b-a221-4a7c-a035-3fa4d75f785b" />

2. Now click on the block volume name
   * <img width="1482" height="112" alt="image" src="https://github.com/user-attachments/assets/e4cd6fe4-ef5d-4cd6-85f1-ca4bcc306747" />

3. On the new page click on `Attached instances`
   * <img width="1547" height="500" alt="image" src="https://github.com/user-attachments/assets/b4397b49-0c3c-4dc3-9989-e63ef2a8b43e" />

4. Click on `Attach to instance`
   * <img width="1528" height="562" alt="image" src="https://github.com/user-attachments/assets/85e41565-bad7-41b6-a119-578b0a55d5d7" />

5. Select **_Attachment type_**
   * <img width="1476" height="281" alt="image" src="https://github.com/user-attachments/assets/9271bcbd-3984-460d-b8f2-c58ab5fa5762" />
   * `iSCSI`: Difficult to setup but provides maximum performance and compatible with **_Bare Metal_** & **_Virtual Machines_**
   * `Paravirtualized`: Easy to setup and provides good performance but only compatible with **_Virtual Machines_**

6. Select **_Access type_**
   * <img width="1463" height="277" alt="image" src="https://github.com/user-attachments/assets/80ab9e7f-bb7c-46ad-89ef-467bfdf76fb8" />

7. Select **_Instance_**
   * <img width="1042" height="560" alt="image" src="https://github.com/user-attachments/assets/d84e00f5-0c25-4f88-b261-8479de6ee31c" />
   * Choose compute compartment name from the dropdown
     * <img width="1010" height="252" alt="image" src="https://github.com/user-attachments/assets/164d5a4a-65bc-405a-b8d5-ed4ca0cc5327" />
   * Choose instance name
     * <img width="1010" height="142" alt="image" src="https://github.com/user-attachments/assets/f3d3775b-8c8b-413c-bc5c-9b099f316c43" />

8. Click `Attach` and it will ask you to run the block volume's iscsi commands.
   * <img width="358" height="102" alt="image" src="https://github.com/user-attachments/assets/c9442187-1233-4170-b9fa-39e48e3630d8" />
   * <img width="740" height="270" alt="image" src="https://github.com/user-attachments/assets/b2b44609-a53d-4545-ac11-c1e4ec236478" />

## Attach Block Volume to an Instance via PuTTY
1. Open **_PuTTY_** and check existing volumes in the server using `lsblk`(list block devices) this displays detailed information about all available storage devices
```
lsblk
```
   * <img width="792" height="283" alt="image" src="https://github.com/user-attachments/assets/b23422a5-9515-4e43-8bcb-322b5c5f8508" />
   * **_sda_** is a disk inside which there are three partitions _sda1_, _sda2_, and _sda3_

2. To attach or detach run iSCSI commands in PuTTY terminal and to view iSCSI commands locate the instance in the list of **_Attached instances_** for a volume and click on three dots actions menu in the right and click on **_iSCSI IPv4 commands & information_**
   * <img width="1572" height="60" alt="image" src="https://github.com/user-attachments/assets/fa8273f8-bb7e-421b-b233-f6e41b97132f" />
   * <img width="1492" height="402" alt="image" src="https://github.com/user-attachments/assets/dda38114-7d17-4a76-b04a-cb4e665e13c9" />
   * <img width="1486" height="420" alt="image" src="https://github.com/user-attachments/assets/6c79c125-9603-4ab8-a46c-6926c1777478" />
   * <img width="1487" height="680" alt="image" src="https://github.com/user-attachments/assets/896eb181-9f9d-488c-bdcc-525feb388b96" />

3. To attach a new block volume to an instance copy **_iSCSI attach command_** and paste into terminal and hit enter
   * <img width="1918" height="216" alt="image" src="https://github.com/user-attachments/assets/e8399085-9c11-45e9-be2b-c3f4e86b7b66" />

4. Verify attachment using `lsblk` command and also run `df -h` to check if it's mounted and you will see it's not mounted
   * <img width="773" height="252" alt="image" src="https://github.com/user-attachments/assets/40ba6d60-40a9-4a8f-aeb2-88a2417a113a" />
   * <img width="1058" height="332" alt="image" src="https://github.com/user-attachments/assets/730b09d3-4146-48d9-8b9c-b17d6bb468dc" />

## Mounting Block Volumes for Immediate Use
<img width="464" height="571" alt="image" src="https://github.com/user-attachments/assets/bd1a9096-e783-4690-b36c-884e953a2ba0" />

1. Create a new partition
   * Format the disk with `fdisk /dev/sdb` command, and type `m` for help
     ```
     sudo su root
     fdisk /dev/sdb
     ```
     - <img width="951" height="317" alt="image" src="https://github.com/user-attachments/assets/74dd26cd-7704-4931-8c94-5513156a151d" />
     - <img width="747" height="885" alt="image" src="https://github.com/user-attachments/assets/f36bb19e-e47b-4c70-8ead-89564333640e" />

   * Type `n` and hit enter to create new partition then it will ask few values leave all to default and just hit enter finaly you will see a message _Created a new partition ..._ then type `w` and hit enter
     - <img width="1163" height="432" alt="image" src="https://github.com/user-attachments/assets/185bf74d-d6a7-4cd3-8ea7-f64cb7e3930d" />

2. Create a **_Physical Volume (PV)_**
   * Create PV using `pvcreate /dev/sdb1`
     ```
     pvcreate /dev/sdb1
     ```
     - <img width="780" height="80" alt="image" src="https://github.com/user-attachments/assets/567007ec-8987-4e71-b75a-9588eda9e66c" />

   * Verify using `pvdisplay /dev/sdb1`
     ```
     pvdisplay /dev/sdb1
     ```
     - <img width="881" height="316" alt="image" src="https://github.com/user-attachments/assets/4f25cb98-1b4a-4153-8c9a-0f4a5a1b9451" />

3. Create a **_Volume Group (VG)_**
   * Create VG using `vgcreate vg_u01 /dev/sdb1`
     ```
     vgcreate vg_u01 /dev/sdb1
     ```
     - <img width="773" height="77" alt="image" src="https://github.com/user-attachments/assets/a6f2c70c-66a5-4dca-af6d-30daa5299bb1" />

   * Verify VG creation using `vgdisplay vg_u01` which also display number of **_Physical Extent (PE)_**
     ```
     vgdisplay vg_u01
     ```
     - <img width="900" height="533" alt="image" src="https://github.com/user-attachments/assets/e71109b2-9c8a-41ce-b9d0-9bd64486a0d2" />

4. Create a **_Logical Volume (LV)_** and map it to our **_Volume Group (VG)_**
   ```
   lvcreate -l 12799 -n lv_u01 vg_u01
   ```
   * `-l 12799`: Specifies the size of the logical volume in Logical Extents (LE)
   * `-n lv_u01`: The name flag
   - <img width="872" height="51" alt="image" src="https://github.com/user-attachments/assets/b657c5e1-b795-45af-86bb-be3c5a604cd2" />
   * Here the number 12799 represent the number of **_Physical Extent (PE)_** in `vg_u01`. Each extent is typically 4MB, so this coluld create a LV of approximately 49.99GB (12799 extents * 4MB per extent).
   * To check the size of created LV run `lsblk`
   - <img width="810" height="302" alt="image" src="https://github.com/user-attachments/assets/14f71b6b-8266-4a73-8108-8358384c3cfa" />
   ```
   ls -l /dev/mapper/vg_u01-lv_u01
   ```
   - <img width="1055" height="85" alt="image" src="https://github.com/user-attachments/assets/7dd14c1d-81e1-4544-83cd-fe55cef24527" />
   * Logical volume is created inside our volume group.

5. Format this LV using a file system
   ```
   mkfs.ext4 /dev/mapper/vg_u01-lv_u01
   ```
   - <img width="1111" height="333" alt="image" src="https://github.com/user-attachments/assets/3019f52b-4c16-4728-a156-ba1505fb9aa4" />

6. Create a directory and mount the ext4 file syustem LV
   ```
   mkdir /u01
   lsblk
   ```
   - <img width="773" height="332" alt="image" src="https://github.com/user-attachments/assets/54f8b275-4cf0-420e-8552-c073ebbdba77" />

   ```
   mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
   df -h
   ```
   - <img width="1061" height="382" alt="image" src="https://github.com/user-attachments/assets/4c0904c9-87c3-4ae6-a0e9-b9418b82cd62" />
   * Here we can see the LV is mounted at newly created mount point `/u01`

## Mounting Block Volumes Permanently
It is important to permanently mount a volume in `/etc/fstab` or else after server reebot the temporarily mounted volume will be unmounted
   ```
   vi /etc/fstab
   ```
   - <img width="1512" height="761" alt="image" src="https://github.com/user-attachments/assets/1b4a60aa-7e0a-4ac9-8bec-a4834fe62fb7" />

   * Here add `/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2` after the last line of `fstab` file and to write & quit type `:wq`
   ```
   /dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2
   ```
   ```
   :wq
   ```
   - <img width="1503" height="1103" alt="image" src="https://github.com/user-attachments/assets/2630112a-a7cb-40e0-a174-b6f150553604" />

   * Use `mount -a` command (or `mount --all`) to mount all filesystems defined in the system's filesystem table (`/etc/fstab`) that are not already mounted. To verify reboot the server and use `df -h` command and see if the **_BV_** is automatically mounted or not.
   - <img width="1061" height="377" alt="image" src="https://github.com/user-attachments/assets/7d2a44e9-d06c-4f23-a818-84b77c494ef3" />

# Resizing Block Volumes

In **_OCI_** we can't directly shrink or reduce the size of block volume due to which resizing block volume means expanding volume capacity. In OCI **_compute shapes_** and **_block storage_** are managed independently so it is not important to select a flex shape to be able to resize block volume. To resize a block volume first we need to do it in OCI console and then we need to update it via PuTTY terminal.

1. In OCI console navigate to the block volume which you need to resize

```
Navigation menu > Storage > Block Volumes (under Block Storage)
```
<img width="1917" height="560" alt="image" src="https://github.com/user-attachments/assets/4dbc329b-4d3f-4688-a23c-3fec594b5afb" />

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

5. Login to instance in PuTTY and paste the above commands

   <img width="1097" height="147" alt="image" src="https://github.com/user-attachments/assets/f0994bc7-2662-48dd-abe8-4ac4adea172d" />

6. Run `lsblk` command to check for modifications in logical volume and partition but you will change in only physical volume

   <img width="772" height="281" alt="image" src="https://github.com/user-attachments/assets/bb69aa52-2bd0-41d5-beee-ec4861746f5d" />

7. 
# Boot Volume

A **Boot Volume** is a storage device that contains the operating system, or image, that's used to boot a compute instance. In **_Linux_** everything is a _file_, _directory_ or _device files_ and to boot a _Linux OS_ boot volume should follow the same notion. **Filesystem Hierarchy Standard (FHS)** defines the structure of these _file_, _directory_, and _device files_ in _UNIX-like operating system_ (eg. Linux OS).

## File System Hierarchy

## Linux File System

1. `/`: This is the root directory which is considered as the top-level directory in the hierarchy because this is the main-entry point to the volume. Only **_root user_** have privilege to modify the content of this directory.

   * <img width="1527" height="77" alt="image" src="https://github.com/user-attachments/assets/7f35b5ee-1e10-4dfd-ab0a-0dc202629f95" />

2. `/root`: This is the home directory for **_root user_** which is inaccessible to non-root users.

   * <img width="1401" height="96" alt="image" src="https://github.com/user-attachments/assets/bf543c44-c61c-43ac-bb4c-6f49f655809a" />

   * <img width="618" height="100" alt="image" src="https://github.com/user-attachments/assets/2bfcfcb6-8130-4843-ac87-af8760b823df" />

   * <img width="1012" height="143" alt="image" src="https://github.com/user-attachments/assets/5e0490d5-7543-4033-9b91-aaba322f710e" />

3. `/home`: This directory is **_block volume_** which is reserved for all **_non-root users_** where for each user there is a subdirectory inside `/home` directory which is only accessible to the **_root user_** and the **_owner_** of that subdirectory.

   * <img width="507" height="81" alt="image" src="https://github.com/user-attachments/assets/be822146-f90f-4240-b1d7-41cbf820e800" />

   * <img width="602" height="186" alt="image" src="https://github.com/user-attachments/assets/b7db2f46-b8f7-4361-9d33-3167512c792b" />

   * <img width="848" height="182" alt="image" src="https://github.com/user-attachments/assets/a77c54da-27d2-4c73-9bf7-cc4145a15870" />

4. `/bin`: This stands for **_binaries_** and this directory contains executables (command binaries) that are needed to boot, repair, and recover the OS. So, it's accessible to all users.

   * <img width="1233" height="767" alt="image" src="https://github.com/user-attachments/assets/5f882101-801c-4ecc-98bc-2916f1193164" />

5. `/sbin`: This stands for **_system binaries_** and this directory contains executables (command binaries) which can only be used by root users to configure, maintain, and troubleshoot the OS.

   * <img width="1118" height="671" alt="image" src="https://github.com/user-attachments/assets/a86e5761-d589-45a7-8b60-8f8ae6d2811c" />

6. `/proc`: This stands for **_process information_** and unlike other directories it's not a real directory istead it's a **_virtual file system_** created inside RAM due to which it is volatile. **_Process_** are denoted by _process id_ and **_Hardware and Kernel Data_** are text files.
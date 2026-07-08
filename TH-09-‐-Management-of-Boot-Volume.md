# Boot Volume

A **Boot Volume** is a storage device that contains the operating system, or image, that's used to boot a compute instance. In **_Linux_** everything is a _file_, _directory_ or _device files_ and to boot a _Linux OS_, boot volume should follow the same notion. **Filesystem Hierarchy Standard (FHS)** defines the structure of these _file_, _directory_, and _device files_ in _UNIX-like operating system_ (eg. Linux OS).

## File System Hierarchy

<img width="338" height="720" alt="Linux FHS drawio" src="https://github.com/user-attachments/assets/7ae90f45-3316-4b74-b9db-24bfc75194a6" />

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

4. `/bin` (shortcut for `/usr/bin`): This stands for **_binaries_** and this directory contains executables (command binaries) that are needed to boot, repair, and recover the OS. So, it's accessible to all users.

   * <img width="1252" height="747" alt="Screenshot 2026-07-03 152849" src="https://github.com/user-attachments/assets/fbc6e4a9-8939-447d-8b32-3cf952462f0a" />

5. `/sbin` (shortcut for `/usr/sbin`): This stands for **_system binaries_** and this directory contains executables (command binaries) which can only be used by root users to configure, maintain, and troubleshoot the OS.

   * <img width="1118" height="671" alt="Screenshot 2026-07-03 153431" src="https://github.com/user-attachments/assets/2765e719-b305-456e-ad9c-b1e9eb9799d7" />

6. `/proc`: This stands for **_process information_** and unlike other directories it's not a real directory istead it's a **_virtual file system_** created inside RAM due to which it is volatile. **_Process_** are denoted by _process id_ and **_Hardware and Kernel Data_** are text files.

   * <img width="1877" height="448" alt="image" src="https://github.com/user-attachments/assets/ebb3564d-9801-4dbb-9f70-873c53317803" />

7. `/boot`: This directory is responsible for booting an OS which means it contains **_Linux Kernel, Initial RAM Filesystem, bootloader configuration_**, etc.

   - **_Linux Kernel_**: manages hardware and system resources
   - **_Initial RAM Filesystem_**: volatile compressed root filesystem that loads actual root filesystem and after mounting it vanishes from memory
   - **_bootloader configuration_**: tells the bootloader where the kernel is and what options to pass, eg. GRUB & efi

   * <img width="1530" height="227" alt="image" src="https://github.com/user-attachments/assets/97328ca5-e4e1-4955-ac38-6d8c7c486d5b" />

8. `/dev`: This directory contain **_device files_** which act as an interface between software and hardware like _hard disk, printer and audio devices_. Data is transmitted into hardware in two ways **_blocks_** (hard drive) and **_characters_** (mic & speaker).

   * <img width="1822" height="410" alt="image" src="https://github.com/user-attachments/assets/17ba0500-5d57-4a3e-99e9-82698604040b" />
   - **blocks** represented by `b`
   * <img width="822" height="108" alt="image" src="https://github.com/user-attachments/assets/50939a4a-a9f6-4275-ac0b-d464130f4aef" />
   - **characters** represented by `c`
   * <img width="832" height="102" alt="image" src="https://github.com/user-attachments/assets/665dac97-8425-48dc-8fa1-f07dd2d3340e" />

9. `/mnt`: This is **_mount directory_** where system administrator manually mount temporary filesystem like physical or virtual data storage device.

10. `/media`: This is a directory where OS dynamically mount the removal data storage device temporarily and unmount when removed.

11. `/etc`: This directory contains system-wide **_editable text configuration_** files responsible for managing the system.

   * <img width="1557" height="918" alt="image" src="https://github.com/user-attachments/assets/9e82891d-4c59-427c-bd80-9410966db12c" />
   - `/etc/passwd`: It keeps essential information(users and their default shells) about all user accounts on the system.
     * <img width="1718" height="830" alt="image" src="https://github.com/user-attachments/assets/409a54bd-ff11-48e8-a4ee-a7517e300dd7" />
   - `/etc/fstab`: The file system table is a configuration file that guides the system how to mount and integrate a physical or virtual storage device into actual **_FSH_** at boot time.
     * <img width="1516" height="738" alt="image" src="https://github.com/user-attachments/assets/128e6ae2-50ff-45fe-a62d-b8fa5a1481c4" />
   - `/etc/hosts`: This configuration file is used to map IP Addresses to hostnames which acts as a local DNS resolver and hence it's mostly used in local development.
     * <img width="1121" height="110" alt="image" src="https://github.com/user-attachments/assets/09ccd0a9-b450-4e07-85aa-1d17361d772d" />

12. `/srv`: It stands for **_service_** and this directory store **_site-specific data_** that is served by the system in simple language this directory is responsible for storing the data and files that our system (server) is actively serving to others.

   - **Web Servers**: `/srv/www` (store HTML, CSS, and PHP files)
   - **FTP Servers**: `/srv/ftp` (store files available for download via **_File Transfer Protocol_**)
   - **Version Control**: `/srv/git` (to host git repository)
   - **File Sharing**: `/srv/samba` or `/srv/nfs` (local network file sharing)

13. `/sys`: It stands for **_system_** and this directory is a virtual filesystem that provides an interface (information about connected hardware devices, their drivers, and their hierarchical relationships) to the Linux kernel by generating files dynamically in RAM by the kernel on system boot.

14. `/lib`: It stands for **_libraries_** and this directory stores **_shared library files_** that are required for binary files located in `/bin` & `/sbin` to work efficiently by avoiding duplication of code. The libraries are in `.so` extension which is short for **_Shared Object_**.

15. `/tmp`: It stands for **_temporary_** and this directory temporarily store files which are created by OS and running applications. On modern Linux distributions this temporarily created data is wiped out when rebooted. Often `/tmp` is mounted as **tmpfs** (Temporary File System) which means it is stored in RAM.

16. `/usr`: Historically it stands for **_User_** (user home directories were stored) but today it stands for **_Universal System Resources_** or **_Unix System Resources_** and its primary purpose is to store **_read-only, sharable data, programs, and libraries_** for normal users and system after booting.

   - `/usr/bin`: /bin point towards this actual directory
   - `/usr/sbin`: /sbin point towards this actual directory
   - `/usr/lib`: /lib point towards this actual directory
   - `/usr/local`: A safe playground for administrators which is essential for installing software locally (self compilled software from source code) so that any official system update never modifies these locally installed applications. It creates a separate environment for locally installed applications by mirroring the structure of rest of the system (containing `/usr/local/bin`, `/usr/local/sbin`, `/usr/local/lib`, etc) so that when system is updated it shouldn't touch this `/usr/local` directory.

17. `/var`: It stands for **_variable_** and this directory stores variable data which is expected to constantly change as the system runs. Directories like `/usr`and `/bin` are for static and read-only files (actual software programs), `/var` is where those programs write their ongoing, operational data.

   - `/var/log`: stores log file generated by OS, kernel, and various applications
   - `/var/spool`: stands for **_Simultaneous Peripheral Operations On-line_** which stores data that is queued up and waiting to be processes by a specific program and once the data is processed it gets deleted.
   - `/var/tmp`: stores temporary files that take long time to generate on the disk unlike /tmp which stores it in RAM this way the data survive reboots.

18. `/opt`: stands for **_optional_** which stores third-party pre-compilled softwares that doesn't fit into Linux hierarchy. It is different from `/usr/local` because it is for softwares which is self-compiled and follows Linux hierarchy(/lib, /bin, etc) while `/opt` is pre-compiled third-party which wants to keep its all files in single directory.

19. `/run`: It stores **_runtime state data_** for running background application's and system services in RAM and mount it as **_tmpfs_** in this directory.

## Maintenance of File System

From the above **File System** we can only do maintenance operations in below file systems:

1. `/home`
   * <img width="682" height="257" alt="image" src="https://github.com/user-attachments/assets/8457cfbe-6022-4cd8-a6b9-96968bbfe371" />

2. `/tmp`
   * <img width="1238" height="211" alt="image" src="https://github.com/user-attachments/assets/2a454148-d8ef-4ee3-a0fa-145516ab3bfb" />

3. `/var`: we only do maintenance of `log` & `tmp` file
   * <img width="1810" height="1102" alt="image" src="https://github.com/user-attachments/assets/a52abdc6-85b1-4cfe-b040-bdd2052c725e" />
   - last 10 lines of file `/var/log/secure`
      * <img width="1896" height="328" alt="image" src="https://github.com/user-attachments/assets/4d94108f-f166-41c9-8c4a-db718076aa86" />
   - last 100 lines of file `/var/log/secure`
      * <img width="1823" height="637" alt="image" src="https://github.com/user-attachments/assets/c263c114-34bd-42e4-9910-919e35ac93ae" />

(Note : In log file system we only do maintenance of old backup files in secure and messages under /var.)

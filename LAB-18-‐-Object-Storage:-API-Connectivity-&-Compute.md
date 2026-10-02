In **Oracle Cloud Infrastructure** we can add data to an _OCI Object Storage bucket_ via the **web interface** or through the **command line interface (CLI)**. While adding data to bucket via linux compute host we prefer to compress files which consume time and utilize CPU but when compressed (using gzip/bzip2 compression algorithm) it takes less storage so investing some time on higher compression ratio can save a lots of money in long-term storage.

* **Archiving vs. Compression**

  - `tar` (Tape Archive): It does not compress files on its own. Its job is to glue multiple files and directories into a single file while preserving file permissions, directory structure, and metadata.

  - `gzip`/`bzip2`: These are compression algorithms, but they can only compress one single file at a time also they don't know how to handle directories or preserve file trees.

When we run `tar -cvf`, we get a single big file that is the exact sum of the sizes of everything inside it but when we add compression flags like `-z` or `-j` then `tar` passes that single combined file through a compression tool.

* **Compression algorithms**

  - Using `gzip` (`-z`): Fast execution and lower CPU usage which is best for routine backups but results in comparatively larger output. Output file is in `.tar.gz` or `.tgz` extension.

    ```
    # Create a gzip-compressed archive
    tar -czvf destination-file_20260725.tar.gz source
    ```
    ```
    # Extract a gzip-compressed archive
    tar -xzvf source-file_20260725.tar.gz
    ```

  - Using `bzip2` (`-j`): Slower execution, higher CPU usage, and higher compression ratio which results in comparatively smaller files which is best for long-term storage wher saving disk space is more important than the extra time it takes to compress. Output file is in `.tar.bz2` or `.tbz2` extension.

    ```
    # Create a bzip2-compressed archive
    tar -cjvf destination-file_20260725.tar.bz2 source
    ```
    ```
    # Extract a bzip2-compressed archive
    tar -xjvf source-file_20260725.tar.bz2
    ```

  - **Flag Summary for Reference**:

    - `-c`: Create archive
    - `-x`: Extract archive
    - `-z`: Process through `gzip`
    - `-j`: Process through `bzip2`
    - `-v`: Verbose output (show progress)
    - `-f`: Target file name follows immediately

# Connect OCI Object Storage to Linux Compute Instance

Before moving forward we need to install and configure the **OCI Command Line Interface (CLI)**

## OCI Command Line Interface (CLI) installation

1. For installing OCI CLI first install `python` if not already installed (during installation, respond to the prompts for information)

   ```
   sudo dnf install python3
   ```

   <img width="1495" height="1007" alt="image" src="https://github.com/user-attachments/assets/9008db8a-2087-46e2-bb09-c4653ebd3525" />

2. Install `pip` which is package manager for Python (during installation, respond to the prompts for information)

   ```
   sudo dnf install python3-pip
   ```

   <img width="1896" height="700" alt="image" src="https://github.com/user-attachments/assets/1e06f1b0-4d03-4adb-bc2b-cc6f723df741" />

3. Now install `oci-cli` using `pip`

   ```
   python3 -m pip install oci-cli --upgrade
   ```

   <img width="1896" height="1102" alt="image" src="https://github.com/user-attachments/assets/8b86f0fb-086f-4799-8f70-d4cc606be288" />

4. Verify `oci-cli` package installation

   ```
   oci --version
   ```

   <img width="548" height="77" alt="image" src="https://github.com/user-attachments/assets/bbff2950-d765-4d63-a301-45a051cac18f" />

## OCI Command Line Interface (CLI) Configuration File Setup

1. To initiate `config` setup

   ```
   oci setup config
   ```

   <img width="1160" height="430" alt="image" src="https://github.com/user-attachments/assets/584de7f9-f583-437a-8776-fc6b1a6d39c4" />

2. It will ask you for the **location** to store `config` file and you will also see a default path is shown just hit enter to leave it as-is.

3. Then it will ask you for **user OCID** which you can find it in OCI console

   - Click on the profile icon which you will see in the right corner of navigation bar

     <img width="1917" height="72" alt="image" src="https://github.com/user-attachments/assets/9651bf1f-e739-4b26-af1d-1768f8a8bed0" />

   - When you click on profile icon a menu will appear click on your `email/user` shown on top of the menu

     <img width="280" height="417" alt="image" src="https://github.com/user-attachments/assets/d73b465c-dfad-4b9e-b7b4-d52665cfaa92" />

   - Now it will navigate you to your profile details page from there you will see your `OCID` copy it by clicking on copy button

     <img width="1117" height="495" alt="image" src="https://github.com/user-attachments/assets/c2180324-1311-4259-9d69-4f3612bde941" />

4. Now it will ask you for **tenancy OCID** which you will find in tenancy details page

   - Click on the profile icon which you will see in the right corner of navigation bar

     <img width="1917" height="72" alt="image" src="https://github.com/user-attachments/assets/9651bf1f-e739-4b26-af1d-1768f8a8bed0" />

   - When you click on profile icon a menu will appear click on your `Tenancy:` shown on third line of the menu

     <img width="280" height="415" alt="Screenshot 2026-07-25 181838" src="https://github.com/user-attachments/assets/e1fe9f8c-f45c-4a52-beb0-c8d9033030ec" />

   - Now it will navigate you to your tenancy details page from there you will see your `OCID` copy it by clicking on copy button

     <img width="1675" height="377" alt="Screenshot 2026-07-25 182302" src="https://github.com/user-attachments/assets/9c8cbd05-6a36-4fd1-8ab2-64806724a146" />

5. Now it will ask you for **region** and to selecct you can simply choose the number next to it or you can manually type it. To know your exact region

   - In OCI console you will see your region written in the navigation bar click on it

     <img width="1917" height="67" alt="image" src="https://github.com/user-attachments/assets/3896f839-464d-4d2f-8e1c-dcec1ee9fe18" />

   - From the dropdown click on `Manage regions`

     <img width="500" height="321" alt="image" src="https://github.com/user-attachments/assets/a91be08c-7fff-4c52-98d6-febbd162cc13" />

   - It will navigate you to the **Region management** page here you will see you exact region name

     <img width="1872" height="476" alt="image" src="https://github.com/user-attachments/assets/ff5a8f5c-923e-44ba-a1ad-ce051369f32e" />

6. Now it will ask you to generate a new API Signing RSA key pair, type `y`

7. Then it will ask you for the path where to store it leave it to default by hitting enter

8. Then it will ask you to enter name for your key leave it to default by hitting enter

9. Then it will ask you for passphrase for your private key if you don't want to create any passphrase just type `N/A` and hit enter then it will ask for repeating to confirm type `N/A` again and hit enter

10. Finally it all look like this

    <img width="1892" height="970" alt="Screenshot 2026-07-25 184754" src="https://github.com/user-attachments/assets/d1c627c1-1fec-4732-a727-e61fa1f57f43" />

11. You can view config file to verify the details you provided

    <img width="702" height="207" alt="image" src="https://github.com/user-attachments/assets/613cbaa7-789e-45d1-b0c5-40e966d72bd2" />

12. Now open your API public key in terminal and copy your key and keep it somewhere for future use

    <img width="937" height="282" alt="Screenshot 2026-07-25 185927" src="https://github.com/user-attachments/assets/166b19e7-1faf-403d-94bc-7e79a0db0db6" />

## Setting Up API Key in OCI Console

1. **Navigation**

   ```
   Profile > Identity domain: Default > User management > select user (eg. abc1234@gmail.com) > API keys
   ```

   <img width="276" height="417" alt="image" src="https://github.com/user-attachments/assets/d296b197-9226-49b9-9014-f0de8b71bdd1" />

   <img width="1572" height="590" alt="image" src="https://github.com/user-attachments/assets/42a7058f-196a-421c-99a4-2b41a5425240" />

   <img width="702" height="457" alt="image" src="https://github.com/user-attachments/assets/e6b522d8-7fc7-46a9-984d-b0fa26d29805" />

2. Click `Add API key`

   <img width="545" height="238" alt="image" src="https://github.com/user-attachments/assets/22410700-4df8-4448-903a-f23e87a4be93" />

3. Choose `Paste a public key` option

   <img width="1487" height="561" alt="image" src="https://github.com/user-attachments/assets/1664026b-33b4-44df-bdae-2b5cd9c80cdb" />

4. Now copy the public key you stored earlier and paste it here and click `Add`

   <img width="1477" height="882" alt="image" src="https://github.com/user-attachments/assets/a6438040-fd08-4b9f-8e3d-cad9efb1bc39" />

5. Now it will show you `Fingerprint` which you can match from the fingerprint you got when you created `config` file after verifying click `Close`

   <img width="1486" height="878" alt="image" src="https://github.com/user-attachments/assets/d8eea7f8-1c1c-4cae-b04b-f5f22b311097" />

Finally the bucket is successfully linked to our instance which allow us to transfer objects from the instance to the bucket.

# Add Objects to Bucket from Instance

1. First we will create directory and then we will create some script file inside finally we will archive and compress it for testing bucket transfer

   <img width="1277" height="707" alt="image" src="https://github.com/user-attachments/assets/88adc481-501c-46eb-8daa-bd855f5ecffa" />

2. Now we will run OCI CLI command for adding object to bucket

   <img width="1397" height="202" alt="image" src="https://github.com/user-attachments/assets/aa12cbef-d6dd-4f5f-962a-c7ed4efb1df7" />

   ```
   oci os object put -bn <bucket-name> --file <object-name>
   ```

3. To very the transfer check inside the particular bucket

   <img width="1897" height="907" alt="image" src="https://github.com/user-attachments/assets/121c611b-903d-4f9d-942a-e70fdda773e2" />

***

* Note: While trying to add the object inside bucket if you face lack of permission error. To resolve this error, copy the below policy that allows the user/group to manage objects in Compartment and modify it accordingly then paste it while creating the policy.

  ```
  allow service objectstorage-us-ashburn-1 to manage object-family in compartment computecomp where target.bucket.name = 'Test-bucket'
  ```
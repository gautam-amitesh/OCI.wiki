**I have a private key named `private-key.pem` on my local workstation that I use to log in to my bastion server. A copy of the same private key is stored on the bastion server and is used to connect to my application server, `ITSM_server`, from the jump host.**

**With _OCI Cloud Shell_, we can connect directly to `ITSM_server` without requiring a jump host. If Cloud Shell is configured to run within the same subnet or VCN where the application server resides, there is also no need to configure an Internet Gateway, NAT Gateway, Service Gateway, or additional route table entries for this connectivity. We only need to allow inbound _TCP port 22 (SSH)_ access from the _Cloud Shell network_ to `ITSM_server` within the `ITSM_subnet`.**

**To establish the SSH connection, we still need the `private-key.pem` file that is stored on the local workstation. OCI Cloud Shell makes this easy by providing _File Transfer (Upload/Download)_ options, allowing files to be transferred directly between the local workstation and the Cloud Shell environment.**

# Upload (1 - 5)

1. **Click the `Menu` button in the top-right corner of the _Cloud Shell window_ and select `Upload`.**

   <img width="1918" alt="image" src="https://github.com/user-attachments/assets/226072d9-bd05-4b0f-8fb3-f8a893e4d53f" />

2. **Navigate to the location of the `private-key.pem` file on your local workstation and select it.**

   <img width="677" alt="image" src="https://github.com/user-attachments/assets/c931c115-ecb7-4e17-aaa3-0e5cea0a5ed8" />

   <img width="949" alt="image" src="https://github.com/user-attachments/assets/d24ea41a-8707-485e-be9b-9d9133c2d51d" />

3. **Click `Upload` and wait until the progress status shows `Completed`. Once the upload is complete, click `Close`.**

   <img width="655" alt="image" src="https://github.com/user-attachments/assets/9bf400e8-af37-4035-91fa-0e1421c730f9" />

   <img width="791" alt="image" src="https://github.com/user-attachments/assets/80219a60-318e-489a-a5d5-50d5d09cb4ba" />

4. **To verify file transfers or clear the transfer history, navigate to the `File transfers` section from the `Menu`.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/e831ff29-9447-44e2-a35b-81fabe07bd4f" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/674a72b9-d476-4ee7-897a-1444dc6b8409" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/409779e7-6922-4619-9e53-6df8baad9e15" />

5. **You can also verify that the file was uploaded successfully using the _Cloud Shell CLI_.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/350da788-82de-4601-b372-0d601ced3c13" />

   ```
   ls -lrth
   ```

6. **Create a new directory named `.ssh-keys` in your home (~/) directory, set the directory permissions to `700`, move the imported `private-key.pem` file into `.ssh-keys`, and change the file permissions to `600`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/ebc9e9d9-63b5-498f-b224-9fe4dac4cf26" />

   ```
   mkdir -p ~/.ssh-keys && chmod 700 ~/.ssh-keys
   ```
   ```
   mv private-key.pem ~/.ssh-keys && chmod 600 ~/.ssh-keys/private-key.pem
   ```
   ```
   ls -alrth
   ```
   ```
   ls -lrth ~/.ssh-keys
   ```

7. **I have already configured _Cloud Shell_ to run within the private subnet named `ITSM_subnet`.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/763e9b7d-1117-4858-829b-ec29dc25a932" />

   <img width="1438" alt="image" src="https://github.com/user-attachments/assets/244302aa-40d4-4284-b338-2fd2e81b3f9d" />

   <img width="1441" alt="image" src="https://github.com/user-attachments/assets/52088e16-96af-4300-bbe0-d08c358c8b84" />

   <img width="1439" alt="image" src="https://github.com/user-attachments/assets/f7a683a8-c17d-4cfb-8a11-e02aec8fccb1" />

   <img width="685" alt="image" src="https://github.com/user-attachments/assets/3594efd7-050c-441f-ab7b-8a657b8f078a" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/d7778c46-ac62-4714-94dc-74120c157bee" />

8. **Add an ingress rule to `ITSM_subnet-SL` that allows inbound SSH access (`TCP port 22`) from the _Cloud Shell network_ (traffic originating from within the subnet) and permits the corresponding return traffic.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/f7bb4b36-a012-4265-b403-fcdf14cc94f8" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/3b528629-ed0b-498e-ab23-172bfcddd988" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/e6fc3ac7-a3f8-4845-b17e-afa7669724a3" />

9. **Before proceeding with the login, verify that the `ITSM_server` instance is in the `Running` state.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/aaa77411-aaa5-4d1f-930f-cb00b13977d9" />

10. **Run the SSH command to connect to `ITSM_server`. Since this is the first connection, SSH does not recognize the host and prompts you to confirm its authenticity. Type `yes` and press `Enter`. SSH then adds the host's public key fingerprint and connection details to the `~/.ssh/known_hosts` file.**

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/ddef2f8c-9745-49ad-993d-20ef1fe7004e" />

    ```
    ssh -i ~/.ssh-keys/private-key.pem opc@10.0.1.5
    ```
    ```
    yes
    ```

# Download (1 - 4)

1. **Click the `Menu` button in the top-right corner of the _Cloud Shell window_ and select `Download`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/b5e63026-763c-4b71-b1f9-b6ceda54c359" />

2. **Enter the file path relative to the home (`~/`) directory, click `Download`, and wait until the progress status shows `Completed`.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/36de7d79-1d7f-466e-b16c-c760c8357bac" />

   <img width="718" alt="image" src="https://github.com/user-attachments/assets/89e580db-2941-434b-94ea-b7ca65fb0053" />

3. **Verify the download by navigating to the `File transfers` section from the `Menu`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/b4ea857a-34cb-412c-8d2f-87184c82a1eb" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/ea651f59-9d26-496a-9924-d4adaf1ec51e" />

4. **You can also verify the downloaded file on your local workstation.**

   <img width="1304" alt="image" src="https://github.com/user-attachments/assets/51b3e053-95e4-4995-beb5-9b102559f91a" />

   ```
   ls Downloads/ | grep private-key.pem
   ```

**💡 Note: OCI Cloud Shell file transfers are useful for moving files only, not directories, such as _SSH private keys, scripts, configuration files, logs_, and _other artifacts_ between your local workstation and the Cloud Shell environment without requiring _SCP (Secure Copy Protocol), SFTP (SSH File Transfer Protocol)_, a bastion host, or additional network connectivity.**
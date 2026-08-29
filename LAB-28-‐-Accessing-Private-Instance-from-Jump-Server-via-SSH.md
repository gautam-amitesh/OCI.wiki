To access a bastion server via PuTTY, we need the `public IP`, `private key`, and `username`. In the case of a private instance, we do not have a public IP, so the process is different. I have a private instance named `amazon_server`, which has a `private IP` for local connections (e.g., connecting to the bastion server). I also have a `private key` in `PEM` format with the `.key` extension stored on my local machine, and a default `username`, which is `opc`. Let’s proceed step by step to log in.

# Step 1 - Importing Key

I need to import the private key inside my bastion server, the private key which is required must have `.pem` extension, the file permission must have restrictive access (allow only read access to only user) othewise OpenSSH will reject the key.

1. Switch to root user and create `/keys` directory inside `/root` directory

   <img width="575" height="292" alt="image" src="https://github.com/user-attachments/assets/25076d22-7c9d-4057-8917-3b6d755cdf80" />

2. Create a file `private_key.pem` inside `/keys` directory and write all contents of actual private key inside this file using `vi`

   <img width="620" height="601" alt="image" src="https://github.com/user-attachments/assets/14598fec-5e9e-430e-8d3a-f60f3712b1b3" />

   <img width="575" height="186" alt="image" src="https://github.com/user-attachments/assets/fc70d362-278d-4ee0-a7b7-46f90e44ea46" />

   <img width="782" height="1125" alt="Screenshot 2026-08-29 163743" src="https://github.com/user-attachments/assets/35a578e2-471b-4b7f-855d-306c8452aa01" />

3. Change file permission to read only for user only `400`

   <img width="658" height="270" alt="image" src="https://github.com/user-attachments/assets/6618872d-b28e-4c25-bad0-0ff2524ec7c8" />


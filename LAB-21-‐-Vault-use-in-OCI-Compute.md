# OCI KMS and Vault
In OCI, data at rest is highly secure because it is encrypted using **Oracle-managed keys**. However, for organizations with strict internal security requirements, OCI allows us to use **Customer-Managed Keys**. These keys are centrally generated, stored, and managed using the **OCI Vault service** which is a core component of **OCI Key Management Service (KMS)**. **KMS** is a cloud-based service that provides centralized management and control of encryption keys for data stored in OCI.

# MEK and Protection Modes
Inside a vault we create **Master encryption keys (MEK)** which we use to protect OCI resources. **MEK** can be configured with one of two protection modes: **(Hardware Security Module)HSM-protected** or **software-protected**. A **HSM-protected** master key is stored on an HSM where tenant share a single partition and keys can't be exported from HSM, all cryptographic operations involving the key also happens on the HSM. A **Software-protected** master key is stored on a server and can be exported from the server to perform cryptographic operations. A key's protection mode affects pricing and can't be changed after the key is created. For a dedicated, isolated partition on a physical **HSM** choose **Virtual Private Vault**.

# Symmetric Key Cryptography and Asymmetric Key Cryptography
In the world where every thing is over the internet we need to secure the data whether it is in rest or in motion. This is where cryptography comes into play, it is the science of encryption and decryption of data to prevent unauthorized access. Encryption converts data from plaintext to Ciphertext and decryption reverses the process of encryption to retrieve the original information. There are two types of cryptography **Symmetric** and **Asymmetric**, both of which have the advantages and disadvantages.

- **Symmetric Key Cryptography**: The data is encrypted and decrypted using same key due to which the process is faster and it is usefull where the large amount of data is secured but this is less secure due to single point of failure.

- **Asymmetric Key Cryptography**: The data is encrypted and decrypted using two entirely different keys (private key & public key) which are mathematically linked. The encryption and decryption process is slower and it is usefull where the security of data is more important than the time.

# Key Versions & Rotations
Each **MEK** is automatically assigned a **key version**. When we rotate a key, the **KMS** generates a new key version and can generate the _key material_(raw string of secret bits that is used by algorithms to encrypt and decrypt) for the new key version or we can import our own _key material_. When a key is rotated frequently then the amount of data signed or encrypted by one key version is comparatively less. If somehow a key is compromised so it will only expose that block of data which is signed or encrypted using that specific key. 

- After rotation older key version can't be used for encryption but can be used to decrypt any data which was earlier encrypted using same key.
- In case of rotation of asymmetric key, older public key can't be used to encrypt data but older private key can be used to decrypt the data which was encrypted using that public key.
- If we rotate a asymmetric key which was used for digital signing, we can't use the older private key to sign data but using older public key we can verify the digital signature of data which was earlier signed using the older private key.
- For symmetric keys, we don't need to track which key version was used to encrypt what data because the key's ciphertext contains the information that the service needs for decryption purposes, but in case of asymmetric key we must track which key version was used to encrypt or sign what data. 
- With AES symmetric keys, each key version counts as one key version when calculating service limits usage. However, with RSA and ECDSA asymmetric keys, each key version counts as two when calculating usage against service limits because an asymmetric key has both a public key and private key.

# Automatic Key Rotation
This is an exclusive feature of the _Virtual Private Vault_ which lets you schedule automatic key rotation for an encryption key. We configure automatic rotation by setting frequency of rotation and the start date. We can set a frequency between 60 days and 365 days. It supports automatic key rotation for both HSM and software keys , and symmetric and asymmetric keys. We can also send an event notification if a key rotation fails.

# Creating Vault

1. Navigate

   ```
   Navigation menu > Identity & Security > Key Management > Vault > Create Vault
   ```

   <img width="1917" height="711" alt="image" src="https://github.com/user-attachments/assets/05c79442-9f36-47de-82df-1bdac26a5fe8" />

2. Select `compute and storage` compartment and give a relatable name

   <img width="1573" height="306" alt="image" src="https://github.com/user-attachments/assets/3ea49048-63a3-43d5-84d1-6889e769b5b1" />

3. If you want to create a **Virtual Private Vault** click to enable and click create

   <img width="985" height="117" alt="image" src="https://github.com/user-attachments/assets/71fde279-5b16-42cb-9d67-81a7ba8d2d0d" />

## Deleting Vault

There is not any direct way to delete vault but you can schedule deletion.

1. On the vaults page click on the three dot `Actions` menu of the specific vault

   <img width="1531" height="652" alt="image" src="https://github.com/user-attachments/assets/a2ce0cae-0166-4490-ba4b-8f8989d71f83" />

2. Enter the `vault` name and select deletion `date` and `time` finally click `Delete Vault`

   <img width="1446" height="872" alt="image" src="https://github.com/user-attachments/assets/8b3f7e4e-39a7-43bb-b8b1-d6c0856cee55" />

   <img width="1497" height="107" alt="image" src="https://github.com/user-attachments/assets/08aaba8e-4289-4efa-8792-01da23884340" />

   <img width="1492" height="98" alt="image" src="https://github.com/user-attachments/assets/7dc542c9-8401-4ea4-ac98-931cfd498fa1" />

3. If you change your mind and you want to cancle deletion then you can do it under scheduled time, just click on three dot actions menu again and click `Cancel deletion`

   <img width="1547" height="752" alt="image" src="https://github.com/user-attachments/assets/31531164-5b40-46f0-af9b-48d35523f55b" />

   <img width="737" height="267" alt="image" src="https://github.com/user-attachments/assets/263ac825-a6fd-41bb-a5a2-0c9bbce6e7be" />

## Creating Master encryption key

1. Navigate to the specific vault and go to **Master encryption keys** section and click `Create key`

   <img width="1522" height="736" alt="image" src="https://github.com/user-attachments/assets/67762ab8-1152-416e-beaf-c72a3ee7470a" />

2. Select `Compartment` & `Protection Mode` and enter a `Name`

   <img width="1002" height="308" alt="image" src="https://github.com/user-attachments/assets/edee1e1c-7e40-4c33-9e5b-e1d144653eec" />

   <img width="1080" height="80" alt="image" src="https://github.com/user-attachments/assets/6085c52f-dcdd-4ccb-97d6-07f081fcd436" />

3. Select `Algorithm` and `Length` and click `Create Key`

   <img width="761" height="322" alt="image" src="https://github.com/user-attachments/assets/52b70f97-38c9-40a6-8e4c-6d6140e85937" />

   <img width="755" height="233" alt="image" src="https://github.com/user-attachments/assets/5ab0bb06-e752-40bf-af9f-4ea215e1d489" />

   <img width="1860" height="881" alt="image" src="https://github.com/user-attachments/assets/91acd07e-6908-4bd5-92a3-7d7dc69a1d9a" />

## Rotating the Key

1. Click on the the three dot `Action` menu of the particular key and click `Rotate Key`

   <img width="1886" height="730" alt="image" src="https://github.com/user-attachments/assets/ee00bc00-af09-41fc-b593-bc473863a015" />

2. On the confirmation page either you can enable `Import External key Version` and import the new key or just you can leave it as it is and click `Rotate Key`

   <img width="1466" height="877" alt="image" src="https://github.com/user-attachments/assets/e9a1e4f2-c1e2-4ed4-8d43-3bcab245b619" />

3. To see the key version click on the key name and navigate to `Version`

   <img width="1537" height="727" alt="image" src="https://github.com/user-attachments/assets/427293bf-cea9-4208-ac62-208dbe6ce157" />

   <img width="1526" height="765" alt="image" src="https://github.com/user-attachments/assets/90808d5f-a473-4e13-8592-80da9dd2bcf8" />

4. If you want you can delete older version keys

   <img width="1497" height="292" alt="image" src="https://github.com/user-attachments/assets/73ec6743-b116-4736-84a9-906a9dbd1e19" />

   <img width="1472" height="888" alt="image" src="https://github.com/user-attachments/assets/1fa0979f-d0a8-4b23-9121-649e4997bc34" />

   <img width="1512" height="542" alt="image" src="https://github.com/user-attachments/assets/4bb42f62-a60d-4075-a8e3-86a639bf83db" />

   <img width="1517" height="527" alt="image" src="https://github.com/user-attachments/assets/12b4a126-2466-4b58-b0c6-96b217f6a4fa" />
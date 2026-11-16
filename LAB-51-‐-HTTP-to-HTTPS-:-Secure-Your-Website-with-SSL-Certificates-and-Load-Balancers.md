To secure our current setup, where we are using an `HTTP` connection and the `public IP address` of the Load Balancer to access the ITSM application, we first need a **domain name**, such as `google.com`, which can be purchased from a domain registrar. I use **[GoDaddy](http://www.godaddy.com)**. Next, we need to generate a key pair (`private key` & `public key`) along with a **Certificate Signing Request (CSR)** using the `Java Keytool`. The CSR, which is essentially a request for a digital certificate, is then submitted to a **Certificate Authority (CA)**. In this example, we submit it to **[ZeroSSL](https://www.zerossl.com)**, which issues an SSL/TLS certificate after the validation process. We then import the issued certificate into the Load Balancer. This allows users to **verify the identity and certificate details** of our website, ensuring that communication between the client and the server is **encrypted and secure**. As a result, attackers cannot easily intercept or tamper with data in transit through a **Man-in-the-Middle (MITM)** attack.

**[Google](https://www.google.com)**

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/ccecae4b-43c9-46f4-9bc8-8aeaccf50e18" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/d98db461-a6d8-4053-a72b-92d706b4d4f2" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/d8403247-e846-4f89-94ea-92b1cc9d13c6" />

<img width="543" alt="image" src="https://github.com/user-attachments/assets/9d0a8eca-2674-4db7-a4e5-ac85d952b680" />

<img width="543" alt="image" src="https://github.com/user-attachments/assets/7f1e4df8-5a32-4f7b-ad80-35676a1bfe97" />

## Step 1: Generate Keypair and CSR

1. **Before running `keytool`, we first need to install `Java` on our `App Server`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/8e0489cb-8a27-490d-a02f-5c1caf97ee7d" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/b2b05f83-90fd-4ad0-970e-3ce5d5e3b529" />

   ```
   dnf install java
   ```
   ```
   java -version
   ```
2. **To explore the `commands` and `options` available in `keytool`**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/6c3587ae-7b71-49e4-87e7-adebc2419263" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/a5eaf550-427e-45ef-8b8f-17dfe53328f0" />

   ```
   keytool --help
   ```
   ```
   keytool -genkeypair --help
   ```

3. **Now we will create a dedicated directory for key storage and navigate to it. We will then run the `keytool` command to generate a key pair, which will be stored in a password-protected `keystore`. I am using the `-dname` option here to provide the Distinguished Name (DN) non-interactively. Note that `JKS` relies on older cryptographic formats and may be phased out in future releases, so it is recommended to use `PKCS12`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/38a3eca4-1997-4044-a465-9f41c59a1ecb" />

   ```
   mkdir keystore
   ```
   ```
   cd ./keystore
   ```
   ```
   keytool -genkeypair \
      -alias mykart \
      -keyalg RSA \
      -keysize 2048 \
      -validity 90 \
      -keystore mykeystore.p12 \
      -storetype pkcs12 \
      -storepass ChangeMe123 \
      -keypass ChangeMe123 \
      -dname "CN=mykart.world, OU=Ecommerce, O=Mykart, L=Begusarai, ST=Bihar, C=IN"
   ```

4. **To verify the generated key pair and view the associated certificate information**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/c19929ab-e53f-42fe-a13e-e6f6f6a740d8" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/a309bc8b-e113-4553-bbce-eff6235be6b8" />

   ```
   keytool -list -keystore mykeystore.p12
   ```
   ```
   keytool -list -keystore mykeystore.p12 -v
   ```

5. **Now we will generate a `Certificate Signing Request (CSR)` file, which will be submitted to a `Certificate Authority (CA)` to obtain a signed certificate. After generating the CSR, we will verify that it has been created successfully.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/516b0840-5c6f-44ba-a4ea-9af0a251bffe" />

   ```
   keytool -certreq \
      -alias mykart \
      -file mykart.csr \
      -keystore mykeystore.p12 \
      -storetype PKCS12 \
      -storepass ChangeMe123
   ```
   ```
   ls -lrth
   ```
   ```
   cat mykart.csr
   ```

## Step 2: Issue the Certificate and Configure GoDaddy DNS Records

1. **For testing purposes only, I will use a free Certificate Authority (CA). While free CAs are suitable for learning and testing, production environments should follow your organization's security and compliance requirements. I will use `ZeroSSL`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/55fb68b5-5e45-40e1-8967-88972653d269" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/3705a750-6194-4f49-8fe6-f99fbe785d75" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/3d4b4d3a-29cf-4b03-8bda-3c7109e91f8a" />

2. **On the `Get Started` page, click `New Certificate`. On the `New Certificate` page, enter your domain name and click `Next Step`.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/b30c4de1-b72c-49e2-8d4b-edaacbd0b20f" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/420390d9-7704-4e5d-8cd7-6a3688e6a7f8" />

3. **In the `validity` section, choose the `90-Day Certificate` option, which matches the validity period used when creating the key pair, and then click `Next Step`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/708cf9e4-4619-4f9c-8d33-e01df0981771" />

4. **In the `Add-Ons` section, `ZeroSSL Protect` is enabled by default and prompts you to upgrade to a paid plan. Toggle it off and click `Next Step`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/f29ef72e-e437-492e-b3ae-19fa5693a0f9" />

5. **In the `CSR & Contact` section, disable `Auto-Generate CSR` and enable `Paste Existing CSR`. Copy the CSR created earlier and paste it into the text box, then click `Next Step`.**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/1d4a5693-3d83-4f6a-89ef-411e0c1b93d7" />

6. **In the `Encryption Algorithm` section, verify that the displayed key algorithm and key size match the values used when generating the key pair, then click `Next Step`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/27d4bfce-3446-4bb3-9db1-6cb35e95c961" />

7. **In the `Finalize Your Order` section, no plan selection is required for this example. Simply click `Next Step`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/baa2da7f-ceff-41b1-bf2e-af4efcaa0b1e" />

8. **On the `Verify Domain` page, select the `DNS (CNAME)` option. ZeroSSL will provide the DNS records required for domain ownership verification.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/d89d63cc-b126-4b41-85c0-074ba921b502" />

9. **Log in to `GoDaddy` → Navigate to `My Products` → Click `DNS` next to your domain → Click `Manage DNS` → Click `Add New Record` → Enter the CNAME record details provided by ZeroSSL → Click `Save`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/9b749806-4799-4cdd-baa9-b348ab09fb8e" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/66a5bcc4-2d21-40eb-8c21-145fb96f3ae9" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/9877fdd1-a8db-49da-adb2-2dcdf3678e74" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/b944e0ce-180e-488c-9e86-63d4823b5c31" />
   
   <img width="1162" alt="image" src="https://github.com/user-attachments/assets/e1495a46-1e2a-4ea2-8694-71d483adbaa2" />

10. **Add an `A` record that points your domain to the OCI Load Balancer's public IP address. An `A` record (`Address Record`) maps a human-readable domain name (such as `yourdomain.com` or `itsm.yourdomain.com`) to an IPv4 address. Use `@` for the root domain (`yourdomain.com`) or specify a hostname such as `itsm` for `itsm.yourdomain.com`.**

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/384e816a-d876-4814-bfb1-1895bc258514" />

11. **Return to `ZeroSSL` → Click `Next Step` → Click `Verify Domain`. Once the domain verification is successful, click `Download Certificate`.**

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/5f82522e-7d17-4caa-a252-190f9d120266" />

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/3e0a03f2-4a62-46db-b22d-3cb5040712e9" />

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/29e51014-49ad-41ec-b3dd-4bf6c65c350d" />

12. **Extract the downloaded `.zip` archive to access the certificate files.**
    
    <img width="1919" alt="image" src="https://github.com/user-attachments/assets/52a8387c-ef11-47d5-834f-c6f598f808bc" />

## Step 3: Extract the Private Key in PEM Format for OCI

OCI Load Balancers accept PEM-encoded private keys, whereas `keytool` stores the private key inside the `PKCS12` keystore file (`mykeystore.p12`). Use `OpenSSL` to extract the private key from the keystore.

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/611144d7-9855-44f5-8e1b-1e5ab944f57c" />

<img width="944" alt="image" src="https://github.com/user-attachments/assets/083b348f-0ad3-4fd0-b053-d48a07ce55fd" />

```
openssl pkcs12 -in mykeystore.p12 \
   -passin pass:ChangeMe123 \
   -nocerts \
   -nodes \
   -out private.key
```

## Step 4: Update the Security List of WEB-SUBNET in SPOKE-VCN

1. **Currently, ingress traffic is allowed only on `port 80 (HTTP)`.**

   <img width="1644" alt="image" src="https://github.com/user-attachments/assets/2a465795-7403-4298-9bf8-c30f3228dcc3" />

2. **Click `Add Ingress Rules` and allow inbound `HTTPS` traffic (`TCP port 443`) from any source. Since OCI Security Lists are stateful by default, the corresponding return traffic is automatically allowed.**

   <img width="1644" alt="image" src="https://github.com/user-attachments/assets/e6ca4f9e-d760-45b7-8cac-c96d790a99f2" />

## Step 5: Import the Certificate and Configure an HTTPS Listener in OCI

1. **Navigate to the `Load Balancer`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/2e710538-3d88-4f06-88e8-f6ad85a938cc" />

2. **Navigate to `Certificates and Ciphers` and click `Add Certificate`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/819170b6-d899-4784-adcc-80003bd3eeab" />

3. **Provide a `Certificate name`**

   <img width="1100" alt="image" src="https://github.com/user-attachments/assets/3c9c414f-a770-4835-8dd1-354df8d788ed" />

4. **Paste the contents of `certificate.crt` or upload the file.**

   <img width="1100" alt="image" src="https://github.com/user-attachments/assets/52f51115-94c0-4dee-84d8-91fcee741c29" />

5. **Paste the contents of `ca_bundle.crt` or upload the file.**

   <img width="1100" alt="image" src="https://github.com/user-attachments/assets/8d7626ee-cd8b-430c-954a-08979282d1b7" />

6. **Paste the contents of `private.key` or upload the file. Leave the passphrase field blank because the extracted private key is unencrypted.**

   <img width="1100" alt="image" src="https://github.com/user-attachments/assets/4c386ce4-7585-47dd-ba09-bdf8650fc836" />

7. **Click `Add Certificate`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/adad4067-8daf-4db7-9c1c-f5f3d8d84ffe" />

8. **Immediately after adding the certificate, its status will appear as `Accepted`. Wait a few seconds for OCI to validate and import it. Once validation completes, the status should change to `Succeeded`. In my case, it took approximately `5 seconds`.**

   <img width="1535" alt="image" src="https://github.com/user-attachments/assets/56f1f8a6-26af-4940-9506-fc6f8b6e111c" />

   <img width="1534" alt="image" src="https://github.com/user-attachments/assets/164bcbbd-9dde-4fa2-9dbf-bdb3330e2837" />

9. **Click `Close`, navigate to `Listeners`, and click `Create Listener`.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/bd1f6834-c397-4e63-b803-8051dd2a23d6" />

10. **Provide a `Listener Name`, select the `HTTPS` protocol with the default port `443`, enable `Use SSL` if it is not already enabled, select `Load Balancer Managed Certificate` as the certificate resource type, choose the certificate you imported earlier, leave `Verify Peer Certificate` disabled, and enable `Session Resumption`.**

    <img width="1100" alt="image" src="https://github.com/user-attachments/assets/a6e20ace-c643-4ae3-845f-97ab2bf25640" />

11. **Select the appropriate `Backend Set`. Expand `Advanced Options`, enable both `TLS 1.2` and `TLS 1.3` for strong security and broad compatibility, and select the latest cipher suite that supports both versions, such as `oci-tls-12-13-ssl-cipher-suite-v3`. Enable `Server Order Preference` to ensure that the Load Balancer enforces its strongest supported ciphers instead of allowing older clients to negotiate weaker ones. Then click `Create Listener`.**

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/764ced7a-4825-4718-a1b1-88b000c9f1e6" />

12. **After verifying that `HTTPS` is functioning correctly, you can remove the `HTTP listener` and delete the ingress security rule that allows `HTTP` traffic on `port 80` from the `WEB-SUBNET` Security List.**

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/0a1f9583-cd54-4643-943f-c79851dae362" />

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/30d5ab69-037b-46c5-8a84-23aae7f4d6fb" />

## Testing

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/732e0177-415a-47d3-a0e9-796f7ba816c3" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/09231ece-bb4e-4965-bb40-af1fa2868b3b" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/40066aee-3227-4980-9808-3395b932cf5b" />

<img width="546" alt="image" src="https://github.com/user-attachments/assets/6c46bc03-6618-452b-8762-33270ab7a97b" />

<img width="544" alt="image" src="https://github.com/user-attachments/assets/1bb5748a-bd7a-43d5-87a1-8306d5632213" />

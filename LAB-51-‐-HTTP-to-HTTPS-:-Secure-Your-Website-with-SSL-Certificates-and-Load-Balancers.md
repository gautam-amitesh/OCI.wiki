To secure our current setup, where we are using an `HTTP` connection and the `public IP address` of the Load Balancer to access the ITSM application, we first need a **domain name**, such as `google.com`, which can be purchased from a domain registrar. I use **[GoDaddy](http://www.godaddy.com)**. Next, we need to generate a key pair (`private key` & `public key`) along with a **Certificate Signing Request (CSR)** using the `Java Keytool`. The CSR, which is essentially a request for a digital certificate, is then submitted to a **Certificate Authority (CA)**. In this example, we submit it to **[ZeroSSL](https://www.zerossl.com)**, which issues an SSL/TLS certificate after the validation process. We then import the issued certificate into the Load Balancer. This allows users to **verify the identity and certificate details** of our website, ensuring that communication between the client and the server is **encrypted and secure**. As a result, attackers cannot easily intercept or tamper with data in transit through a **Man-in-the-Middle (MITM)** attack.

**[Google](https://www.google.com)**

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/ccecae4b-43c9-46f4-9bc8-8aeaccf50e18" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/d98db461-a6d8-4053-a72b-92d706b4d4f2" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/d8403247-e846-4f89-94ea-92b1cc9d13c6" />

<img width="543" alt="image" src="https://github.com/user-attachments/assets/9d0a8eca-2674-4db7-a4e5-ac85d952b680" />

<img width="543" alt="image" src="https://github.com/user-attachments/assets/7f1e4df8-5a32-4f7b-ad80-35676a1bfe97" />

## Step 1: Generate Keypair and CSR

1. **Before we run `keytool` we first need to install `Java` in our `App Server`**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/8e0489cb-8a27-490d-a02f-5c1caf97ee7d" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/b2b05f83-90fd-4ad0-970e-3ce5d5e3b529" />

   ```
   dnf install java
   ```
   ```
   java -version
   ```
2. **To explore `commands & options` available in `keytool`**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/6c3587ae-7b71-49e4-87e7-adebc2419263" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/a5eaf550-427e-45ef-8b8f-17dfe53328f0" />

   ```
   keytool --help
   ```
   ```
   keytool -genkeypair --help
   ```

3. **Now we will create a directory specific for key storage and then we will navigate to that directory where we will run the `keytool` command for generating key pair and it will store our keys in a password protected keystore. I am running the provided command without the `-dname` option which will ask me to input the distinguished name. Remember that `JKS` uses outdated cryptographic algorithms and will be removed in a future release so migrate to `PKCS12`**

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

4. **To verify the generated key and the underlying information**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/c19929ab-e53f-42fe-a13e-e6f6f6a740d8" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/a309bc8b-e113-4553-bbce-eff6235be6b8" />

   ```
   keytool -list -keystore mykeystore.p12
   ```
   ```
   keytool -list -keystore mykeystore.p12 -v
   ```

5. **Now we will extract a `Certificate Signing Request (CSR)` file which we will submit to the CA to get a certificate and after extracting we will also verify the extraction**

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

## Step 2: Issue Certificate and Configure GoDaddy DNS Records

1. **For testing purpose only I am going to use a free certificate authority but it is not recommended to use this CA in production environment. I will signup on ZeroSSL**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/55fb68b5-5e45-40e1-8967-88972653d269" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/3705a750-6194-4f49-8fe6-f99fbe785d75" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/3d4b4d3a-29cf-4b03-8bda-3c7109e91f8a" />

2. **On the Get Started page click on `New Certificate` then in the New Certificate page enter `Domain` and click on `Next Step`**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/b30c4de1-b72c-49e2-8d4b-edaacbd0b20f" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/420390d9-7704-4e5d-8cd7-6a3688e6a7f8" />

3. **In validity choose `90-Day Certificate` option which we also entered while creating a keypair and click on `Next Step`**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/708cf9e4-4619-4f9c-8d33-e01df0981771" />

4. **In `Add-Ons` by default `ZeroSSL Protect` is turned on, which prompts you to upgrade to a paid plan so toggle it off and click on `Next Step`**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/f29ef72e-e437-492e-b3ae-19fa5693a0f9" />

5. **In `CSR & Contact` toggle off `Auto-Generate CSR` and togle on `Paste Existing CSR` then copy the CSR we created earlier and paste it it in the text box then click on `Next Step`**

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/1d4a5693-3d83-4f6a-89ef-411e0c1b93d7" />

6. **In Encryption Algorithm section you can see the exact same key algorithm and the key size which you choose while creating key pair. Click `Next Step`**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/27d4bfce-3446-4bb3-9db1-6cb35e95c961" />

7. **In Finalize Your Order section you don't need to select any plan just click `Next Step`**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/baa2da7f-ceff-41b1-bf2e-af4efcaa0b1e" />

8. **Now we are on the Verify Domain page here select `DNS (CNAME)` option it will guide you to verify**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/d89d63cc-b126-4b41-85c0-074ba921b502" />

9. **Log in to GoDaddy → navigate to My Products → click DNS next to your domain → click Manage DNS records → click Add New Record and enter the details provided by ZeroSSL → click Save → click Save again.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/9b749806-4799-4cdd-baa9-b348ab09fb8e" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/66a5bcc4-2d21-40eb-8c21-145fb96f3ae9" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/9877fdd1-a8db-49da-adb2-2dcdf3678e74" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/b944e0ce-180e-488c-9e86-63d4823b5c31" />
   
   <img width="1162" alt="image" src="https://github.com/user-attachments/assets/e1495a46-1e2a-4ea2-8694-71d483adbaa2" />

10. **Add the A record for the OCI Load Balancer. An A record (Address record) is a standard DNS record that maps a human-readable domain name (such as yourdomain.com or itsm.yourdomain.com) directly to the IPv4 public IP address of your OCI Load Balancer. Use @ if you want the root domain (yourdomain.com), or type itsm for itsm.yourdomain.com.**

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/384e816a-d876-4814-bfb1-1895bc258514" />

11. **Come back to ZeroSSL → click Next Step → click Verify Domain → click Download Certificate**

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/5f82522e-7d17-4caa-a252-190f9d120266" />

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/3e0a03f2-4a62-46db-b22d-3cb5040712e9" />

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/29e51014-49ad-41ec-b3dd-4bf6c65c350d" />

12. **Extract the .zip archive**
    
    <img width="1919" alt="image" src="https://github.com/user-attachments/assets/52a8387c-ef11-47d5-834f-c6f598f808bc" />

## Step 3: Extract Private Key to PEM for OCI

OCI Load Balancers accept standard PEM-encoded private keys, whereas keytool holds the private key locked inside the PKCS12 keystore file (mykeystore.p12). Extract the private key using OpenSSL:

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/611144d7-9855-44f5-8e1b-1e5ab944f57c" />

<img width="944" alt="image" src="https://github.com/user-attachments/assets/083b348f-0ad3-4fd0-b053-d48a07ce55fd" />

```
openssl pkcs12 -in mykeystore.p12 -passin pass:ChangeMe123 -nocerts -nodes -out private.key
```

## Step 4: Update Security List of WEB-SUBNET in SPOKE-VCN

1. **Currently I have allowed ingress traffic on only port 80**

   <img width="1644" alt="image" src="https://github.com/user-attachments/assets/2a465795-7403-4298-9bf8-c30f3228dcc3" />

2. **Click Add Ingress Rules → allow inbound HTTPS connections from any source, and permit the corresponding return traffic.**

   <img width="1644" alt="image" src="https://github.com/user-attachments/assets/e6ca4f9e-d760-45b7-8cac-c96d790a99f2" />

## Step 5: Import Certificate and Configure HTTPS Listener in OCI

1. **Navigate to Load Balancer**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/2e710538-3d88-4f06-88e8-f6ad85a938cc" />

2. **Navigate to Certificates and ciphers and click Add certificate**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/819170b6-d899-4784-adcc-80003bd3eeab" />

3. **Provide Certificate name**

   <img width="1100" alt="image" src="https://github.com/user-attachments/assets/3c9c414f-a770-4835-8dd1-354df8d788ed" />

4. **Paste the contents of certificate.crt or upload the file.**

   <img width="1100" alt="image" src="https://github.com/user-attachments/assets/52f51115-94c0-4dee-84d8-91fcee741c29" />

5. **Paste the contents of ca_bundle.crt or upload the file.**

   <img width="1100" alt="image" src="https://github.com/user-attachments/assets/8d7626ee-cd8b-430c-954a-08979282d1b7" />

6. **Paste the contents of private.key or upload the file. Leave passphrase blank (the extracted key is unencrypted).**

   <img width="1100" alt="image" src="https://github.com/user-attachments/assets/4c386ce4-7585-47dd-ba09-bdf8650fc836" />

7. **Click Add Certificate.**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/adad4067-8daf-4db7-9c1c-f5f3d8d84ffe" />

8. **Just after adding a certificate it will show Status as Accepted but wait for few seconds it will show you Succeeded like in my case it took around 5 seconds**

   <img width="1535" alt="image" src="https://github.com/user-attachments/assets/56f1f8a6-26af-4940-9506-fc6f8b6e111c" />

   <img width="1534" alt="image" src="https://github.com/user-attachments/assets/164bcbbd-9dde-4fa2-9dbf-bdb3330e2837" />

9. **Click Close and navigate to Listeners and click Create listener**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/bd1f6834-c397-4e63-b803-8051dd2a23d6" />

10. **Provide Listener Name, select HTTPS protocol default port 443, enable Use SSL if not already enabled, in Certificate resource select Load balancer managed certificate, in Certificate name select the certificate you added, leave Verify peer certificate to be disabled, and enable session resumption.**

    <img width="1100" alt="image" src="https://github.com/user-attachments/assets/a6e20ace-c643-4ae3-845f-97ab2bf25640" />

11. **Select your backend set, expand Advanced options, select TLS versions 1.2 and 1.3 both for fast, secure, and compatability, select that cipher suite which is of latest version and supports both version of TLS `oci-tls-12-13-ssl-cipher-suite-v3`, enable Server order preference to ensure your Load Balancer enforces its strongest V3 ciphers rather than letting an older client negotiate a weaker one, and click Create listener**

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/764ced7a-4825-4718-a1b1-88b000c9f1e6" />

12. **Now you can delete listener and web-subnet ingress security rule for HTTP**

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/0a1f9583-cd54-4643-943f-c79851dae362" />

    <img width="1920" alt="image" src="https://github.com/user-attachments/assets/30d5ab69-037b-46c5-8a84-23aae7f4d6fb" />

## Testing

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/732e0177-415a-47d3-a0e9-796f7ba816c3" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/09231ece-bb4e-4965-bb40-af1fa2868b3b" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/40066aee-3227-4980-9808-3395b932cf5b" />

<img width="546" alt="image" src="https://github.com/user-attachments/assets/6c46bc03-6618-452b-8762-33270ab7a97b" />

<img width="544" alt="image" src="https://github.com/user-attachments/assets/1bb5748a-bd7a-43d5-87a1-8306d5632213" />

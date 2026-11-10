To secure our current setup, where we are using an `HTTP` connection and the `public IP address` of the Load Balancer to access the ITSM application, we first need a **domain name**, such as `google.com`, which can be purchased from a domain registrar. I use **[GoDaddy](http://www.godaddy.com)**. Next, we need to generate a key pair (`private key` & `public key`) along with a **Certificate Signing Request (CSR)** using the `Java Keytool`. The CSR, which is essentially a request for a digital certificate, is then submitted to a **Certificate Authority (CA)**. In this example, we submit it to **[ZeroSSL](https://www.zerossl.com)**, which issues an SSL/TLS certificate after the validation process. We then import the issued certificate into the Load Balancer. This allows users to **verify the identity and certificate details** of our website, ensuring that communication between the client and the server is **encrypted and secure**. As a result, attackers cannot easily intercept or tamper with data in transit through a **Man-in-the-Middle (MITM)** attack.

**[Google](https://www.google.com)**

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/ccecae4b-43c9-46f4-9bc8-8aeaccf50e18" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/d98db461-a6d8-4053-a72b-92d706b4d4f2" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/d8403247-e846-4f89-94ea-92b1cc9d13c6" />

<img width="543" alt="image" src="https://github.com/user-attachments/assets/9d0a8eca-2674-4db7-a4e5-ac85d952b680" />

<img width="543" alt="image" src="https://github.com/user-attachments/assets/7f1e4df8-5a32-4f7b-ad80-35676a1bfe97" />

# Step 1: Generate Keypair and CSR

1. **Before we run `keytool` we first need to install `Java` in our `App Server`**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/8e0489cb-8a27-490d-a02f-5c1caf97ee7d" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/b2b05f83-90fd-4ad0-970e-3ce5d5e3b529" />

   ```
   dnf install java
   ```
   ```
   java -version
   ```

To connect to an **_Oracle Cloud Infrastructure (OCI)_** instance using **_PuTTY_** we need three things:
1. **_Public IP_** of the instance
2. _**PuTTY Private Key (.ppk)**_ we created using **_PuTTYgen_**
3. **_Username_**

# Connect to instance using PuTTY

* Open PuTTY

  <img width="587" height="532" alt="image" src="https://github.com/user-attachments/assets/7440b1a2-7760-4ae1-be3d-328f24352639" />

* On the **_PuTTY Configuration_** page type the **_Public IP_** of your instance in `Host Name (or IP address)`

  <img width="1588" height="490" alt="image" src="https://github.com/user-attachments/assets/b55a42e5-755d-4032-b5d9-ac1be66b68a2" />

  <img width="396" height="155" alt="image" src="https://github.com/user-attachments/assets/48143edd-d46b-451b-8a20-99e7de2afe92" />

* Click `+` icon which is on the left side of `SSH`

  <img width="192" height="387" alt="image" src="https://github.com/user-attachments/assets/32abff21-2623-4044-b965-8f36e94494aa" />

* In the `SSH` expanded menu click `+` icon which is on the left side of `Auth`

  <img width="180" height="366" alt="image" src="https://github.com/user-attachments/assets/6e6fdf67-1040-4388-8bfb-04167f995e69" />

* In the `Auth` expanded menu click `Credentials`

  <img width="180" height="328" alt="image" src="https://github.com/user-attachments/assets/dfe1da9b-f8e9-434b-96c4-d706094bfc19" />

* Click `Browse...` to open **_Private key file for authentication_**

  <img width="587" height="530" alt="image" src="https://github.com/user-attachments/assets/43b823cf-a356-4de8-ac70-d086fa7273d2" />

* Navigate to where you stored your `.ppk` format private key, select and click `Open`

  <img width="250" height="297" alt="image" src="https://github.com/user-attachments/assets/71eed105-794f-4d8e-98ee-11646b796039" />

* Now path to the `.ppk` file will show up in `Browse` input

  <img width="592" height="532" alt="image" src="https://github.com/user-attachments/assets/c48aa1ef-d511-49fe-acdd-b7d1b54f298c" />

* If you want to `Save` the session so that next time you just `Load` and `Open`

  - Go to `Session`
    
    <img width="591" height="467" alt="image" src="https://github.com/user-attachments/assets/ec4bcd7e-c60f-418e-985b-135491d07d34" />

  - Click on input tab just below `Saved Sessions` and write your `instance name` and click `Save`

    <img width="586" height="531" alt="image" src="https://github.com/user-attachments/assets/43843814-51bb-4552-a7db-7a97f5095f01" />

  - Next time to login select your instance from `Saved Sessions` and click `Load` and then click `Open` or just double click on your `Saved Session`

    <img width="591" height="535" alt="image" src="https://github.com/user-attachments/assets/b84e8dc1-2e23-44ad-9dce-de2198d6b824" />

  - Click `Accept` and proceed

    <img width="815" height="592" alt="image" src="https://github.com/user-attachments/assets/2f242fa9-a86f-4816-a19b-d4e966fcc47b" />

  - Find your `Username` in `instance details` and enter your `Username` in PuTTY and hit `Enter` (we can change Username)

    <img width="800" height="918" alt="image" src="https://github.com/user-attachments/assets/c3e25036-505d-4805-93a6-d5a00506b9dd" />

    <img width="837" height="237" alt="image" src="https://github.com/user-attachments/assets/5c7152ea-9111-4a4b-9a8f-e984142d48d3" />

  - Now you can give commands

    <img width="480" height="270" alt="image" src="https://github.com/user-attachments/assets/1b6a8b38-0cc4-429f-9dce-05f7d93a82a6" />

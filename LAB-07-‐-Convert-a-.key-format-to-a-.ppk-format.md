When we download a **_private SSH key_** it gets downloaded in the `.key` **_(PEM)_** format but for authentication to login to our instance using **_PuTTY_** we need private key in the `.ppk` **_(PuTTY Private Key)_** format. To change private key format to use with PuTTY we need **_PuTTYgen_** which is PuTTY Key Generator application.

# Download PuTTY Package file
[PuTTY Package file](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) comes with bundle of applications which includes **_PuTTYgen_** (for key generation), **_PuTTY_** (for connecting to the instance) and other utility applications.

<img width="762" height="371" alt="image" src="https://github.com/user-attachments/assets/4b7be2b8-f87b-4ff9-a140-c84796ec5134" />

# Use PuTTYgen for private key format conversion

* From the `Start` menu search `PuTTYgen` and open it

  <img width="943" height="972" alt="image" src="https://github.com/user-attachments/assets/5cb2a2ce-8519-4999-ad5a-b37f4c98a6c5" />

* On the PuTTYgen application home page click on `Load`

  <img width="792" height="568" alt="image" src="https://github.com/user-attachments/assets/80234c15-e6a6-4014-83a7-ae3562eb55b6" />

* Select file type as `All Files (*.*)` and select path to the private key

  <img width="258" height="107" alt="image" src="https://github.com/user-attachments/assets/112361bb-4b20-41a0-b26d-f7e988f9396c" />

* Select the private key which is shown in `.key` extension and click open

  <img width="305" height="312" alt="image" src="https://github.com/user-attachments/assets/43901510-8d76-402c-962e-a097a53df875" />

* A `Notice` pop-up will appear click `OK`

  <img width="401" height="256" alt="image" src="https://github.com/user-attachments/assets/ce6b3bfe-b023-4cc7-877e-fa050d44af21" />

* In action pannel click on `Save private key`

  <img width="780" height="128" alt="image" src="https://github.com/user-attachments/assets/1d498880-4455-4680-9548-8a98ec629c0f" />

* A `Warning` pop-up will appear click `Yes`

  <img width="352" height="197" alt="image" src="https://github.com/user-attachments/assets/778cb430-8cbc-45fd-88ad-0fc7bb9e2bd7" />

* To save enter file name without extension and click `Save`

  <img width="892" height="187" alt="image" src="https://github.com/user-attachments/assets/1607bede-2dc1-4c85-9f68-60692c1c758a" />

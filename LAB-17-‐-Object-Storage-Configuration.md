There are two types of data [Structured Data](https://www.oracle.com/in/big-data/structured-vs-unstructured-data/#structured-data) and [Unstructured Data](https://www.oracle.com/in/big-data/structured-vs-unstructured-data/#unstructured-data). **Structured data** uses a predefined and expected format which means the fields are fixed. Some common usecases include _CRM (Customer Relationship Management) forms, online transactions, and stock data_. **Unstructured data** lacks definition which come in many forms to be stored as objects: _images, audio, video, document files_, and other file formats.  Unlike _Structured data_ we can't search for a specific file based on its actual content in the database. It's not surprising that this type typically makes up about 80% of an organization's data. Storing these two distinct data types in block storage will be expensive so there is a popular method of cloud storage which is often used for storing unstructured data called [Object Storage](https://www.oracle.com/cloud/storage/object-storage/what-is-object-storage/) also called **object-based storage**, this method is _scalable (elastic storage) and efficient (store infinite amount of data at comparitively lower cost without performance degradation)_. It is used particularly for _backup, archiving, or any instances where data does not have to be dynamically updated_ (eg. data of ex-patients which might be used in future for study purpose which is currently of no use). Unlike **Block Storage** where data is stored in _fixed-size blocks_ in **Object Storage** data is stored as _objects_ in _buckets_. Containers holding data are known as buckets.

* **Cost efficient** (Block volume vs Object storage)

  - **Block Volume** (200GB + Ultra high performance)

    <img width="1791" height="205" alt="image" src="https://github.com/user-attachments/assets/21bc2d7e-d44d-47a5-aa33-cd16f5522bd3" />

  - **Object Storage** (Archive + 200GB)

    <img width="1786" height="247" alt="image" src="https://github.com/user-attachments/assets/f4b6b85a-8e27-43c9-bd28-f1ab856014fc" />

  - **Object Storage** (Infrequent access + 200GB)

    <img width="1791" height="445" alt="image" src="https://github.com/user-attachments/assets/98b8add4-312f-4f72-aa46-74e09d7d2481" />

  - **Object Storage** (Standard + 200GB)

    <img width="1797" height="385" alt="image" src="https://github.com/user-attachments/assets/5e998f78-a0b9-4d5b-8c6a-99ca4090a789" />

# Bucket Creation

1. **Navigation**

   ```
   Navigation menu > Storage > Object Storage & Archive Storage > Buckets
   ```

   <img width="1918" height="548" alt="image" src="https://github.com/user-attachments/assets/5b3c4a76-04b8-49f1-9967-b5a0359582bc" />

2. Click `Create bucket`

   <img width="657" height="387" alt="image" src="https://github.com/user-attachments/assets/ad5219aa-b114-4bac-9720-8aded54376b9" />

3. On **Create bucket** page fill _Bucket name_

   <img width="1020" height="187" alt="image" src="https://github.com/user-attachments/assets/141a5d08-731a-40e7-b5eb-2dea309bef9a" />

4. Select _Bucket scope_ (Scope in which the bucket is unique)

   <img width="1006" height="287" alt="image" src="https://github.com/user-attachments/assets/e1610e94-02c0-4a10-9cc5-8e5ff04d8cdf" />

   - `Namespace`: Default value is _NAMESPACE_. Bucket scope as _NAMESPACE_ means that the bucket is unique only in the owning namespace/tenancy. Other tenancies can have a bucket with same name in their namespace. To find your namespace navigate to tenancy details and find **Object storage namespace**.
   - `Region`: Bucket scope as _REGION_ means that the bucket is regionally unique. No other tenancy can have a bucket with same name and scope _REGION_.

5. Select _Default storage tier_

   <img width="1008" height="250" alt="image" src="https://github.com/user-attachments/assets/4094023e-7c4b-47d9-8274-bb82abd1f340" />

   - `Standard`: The Standard storage tier is "hot" storage used for data that you need to access quickly, immediately, and frequently.
   - `Archive`: The Archive Storage tier is "cold" storage used for rarely access, but that must be retained and preserved for long periods of time.

6. If `Standard` is selected in _Default storage tier_ then _Enable auto-tiering_ option appears enable that for automatically moving infrequently accessed objects from the Standard tier to less expensive storage.

   <img width="1047" height="198" alt="image" src="https://github.com/user-attachments/assets/bf329fb1-41c9-4978-bc3a-fb132d3f6ab9" />

   <img width="1055" height="202" alt="image" src="https://github.com/user-attachments/assets/15b1a228-58c5-460e-9033-779358256550" />

7. _Enable object versioning_ for creating an object version when a new object is uploaded, an existing object is overwritten, or when an object is deleted.

   <img width="906" height="108" alt="image" src="https://github.com/user-attachments/assets/f5e8d343-8864-4678-a83b-45e48c3242ba" />

8. Enable _Emit object events_ for creating automation based on object state changes using the [Events Service.](https://docs.cloud.oracle.com/iaas/Content/Events/Concepts/eventsoverview.htm)

   <img width="542" height="100" alt="image" src="https://github.com/user-attachments/assets/24890ed4-30c3-4de5-a21f-f4139bfa951a" />

9. Enable _Uncommitted multipart uploads cleanup_ for creating a lifecycle rule to automatically delete uncommitted multipart uploads (uploading large files in chunks) older than 7 days

   <img width="750" height="111" alt="image" src="https://github.com/user-attachments/assets/35e9f490-9d1f-4ef1-b67a-439f33a2fadc" />

10. Select _Encryption_

    <img width="1021" height="148" alt="image" src="https://github.com/user-attachments/assets/219feea7-40cd-471c-af55-234fde236968" />

11. Click `Create bucket` at the bottom right

    <img width="376" height="87" alt="image" src="https://github.com/user-attachments/assets/077f6309-79f5-483e-84f4-cf3ed2e089fe" />

12. You will see that bucket is successfully created

    <img width="1506" height="203" alt="image" src="https://github.com/user-attachments/assets/8a26b3d4-4396-4d5b-8c0b-17b0c925fbb5" />

# Uploading Objects

1. **Navigation**

   ```
   Bucket details (bucket-20260724-0945) > Objects
   ```

   <img width="1546" height="665" alt="image" src="https://github.com/user-attachments/assets/1ac05c1f-c81c-48c6-9000-30b1bc7be2d4" />

2. Click `Upload objects`

   <img width="455" height="222" alt="image" src="https://github.com/user-attachments/assets/65db040f-71bb-447b-b9e4-bd4e6e7c2a6a" />

3. On **Upload objects** page provide _Object name prefix_ for more accessibility but this field is not required

   <img width="1088" height="297" alt="image" src="https://github.com/user-attachments/assets/a631a943-ffdb-4349-a616-f479d12a68af" />

4. Select _Storage tier_

   <img width="1003" height="245" alt="image" src="https://github.com/user-attachments/assets/4837eeb0-a925-4689-9b4c-fff258bcc5b9" />

   - `Standard`: "hot" storage used for data that you need to access quickly, immediately, and frequently.
   - `Infrequent access`: "cool" storage used for data that you access infrequently, but that must be available immediately when needed.
   - `Archive`: "cold" storage used for data seldom or rarely access, but that must be retained and preserved for long periods of time.

5. Choose Files from your Computer (you can choose multiple files) and click `Next`

   <img width="1035" height="367" alt="image" src="https://github.com/user-attachments/assets/a05936a7-c3d1-4476-bddf-36dc8ca03238" />

   <img width="1882" height="90" alt="image" src="https://github.com/user-attachments/assets/6b30f338-dd20-4bd0-9b91-b06b72d7afe1" />

6. Review your inputs and click `Upload objects`

   <img width="1872" height="905" alt="image" src="https://github.com/user-attachments/assets/d8c4246d-30b5-4548-88e3-6ac9b510dbaf" />

7. Once you see your files are done uploading click `Close`

   <img width="1882" height="695" alt="image" src="https://github.com/user-attachments/assets/77ef4c5a-e5ea-4762-8c2f-ad9e6ca2e94d" />

8. Now you will be able to see your uploads inside the bucket also you can notice the `prefix` is added before the object name

   <img width="1558" height="745" alt="image" src="https://github.com/user-attachments/assets/0d09cb00-fc75-4fa3-a696-2866a1ca8ebd" />

# Sharing Objects

There are two ways to share objects:
1. Change **Visibility** from `Private` to `Public` but enabling public visibility will let anonymous and unauthenticated users access data stored in the bucket.
2. Create **Pre-authenticated requests** (PAR)

To enable public visibility head over to **bucket details** page from there click on `Actions` dropdown then click on `Edit visibility` and select `Public` and click `Update`.

## Creating pre-authenticated request

1. **Navigation**

   From bucket details page switch to **Management** section

   <img width="1517" height="676" alt="image" src="https://github.com/user-attachments/assets/b4049832-6546-4f58-aa22-510a21a4f1b4" />

2. Click `Create pre-authenticated request`

   <img width="617" height="222" alt="image" src="https://github.com/user-attachments/assets/a006a613-8611-43b2-9c5c-c6294db2c18d" />

3. On **Create pre-authenticated request** page fill the _Name_

   <img width="1038" height="188" alt="image" src="https://github.com/user-attachments/assets/da4e3e3e-69dd-474e-b237-51cc48e361dd" />

4. Select **Pre-authenticated request target** if you select `Object` it will ask you to provide the particular object name 

   <img width="1572" height="288" alt="image" src="https://github.com/user-attachments/assets/345d225b-9845-470e-b524-e5965058fd51" />

5. Select _Access type_ and _Expiration_

   <img width="1028" height="257" alt="image" src="https://github.com/user-attachments/assets/12e9afd8-e328-43f7-ad29-cfe537013194" />

6. Click `Create pre-authenticated request`

   <img width="532" height="83" alt="image" src="https://github.com/user-attachments/assets/b6c970a5-c0e6-45f1-a64c-9b043f84a6fe" />

7. **Pre-authenticated request details** page will now show up from there copy **Pre-authenticated request URL** for your records. It will not be shown again and click `Close`

   <img width="1481" height="882" alt="image" src="https://github.com/user-attachments/assets/c6346d74-9511-41dd-925c-75b36fa1998e" />

8. Now you can paste that URL in browser and it will open that object

   <img width="1643" height="1072" alt="image" src="https://github.com/user-attachments/assets/50792119-87c4-4260-b2d2-a72a11cb324e" />

# Creating Lifecycle Policy Rules

1. **Navigation**

   From bucket details page switch to **Policies** section

   <img width="1493" height="688" alt="image" src="https://github.com/user-attachments/assets/caf4b703-c235-41a6-99d8-bef9e3d3d809" />

2. Under Lifecycle policy rules click `Create rule`

   <img width="572" height="240" alt="image" src="https://github.com/user-attachments/assets/4d0f6bab-3204-43ef-bd8d-de5b159aa9c3" />

3. On the **Create lifecycle rule** page scroll down if you get an alert saying "Are you missing IAM policy statements in your tenancy?" then click `Try to add statements` or `Copy statements to clipboard` and manually add it. For me it was throwing **ERROR** so I manually added it by modifying the policy statement and selected `root compartment`

   ```
   Allow service objectstorage-us-ashburn-1 to manage object-family in tenancy
   ```

   <img width="1012" height="416" alt="image" src="https://github.com/user-attachments/assets/2d2ea030-904a-4581-8da2-9c2833da8a4b" />

   <img width="1866" height="883" alt="image" src="https://github.com/user-attachments/assets/15cf8ffd-b8b2-42d0-90d2-38760c48ee9e" />

4. After you add IAM policy you will not get that alert to verify go back and try creating lifecycle rule again

   <img width="1606" height="781" alt="image" src="https://github.com/user-attachments/assets/845ae7e3-7330-4b7a-a2d9-32ceab84bc91" />

5. Type the _Name_ for rule

   <img width="1017" height="185" alt="image" src="https://github.com/user-attachments/assets/1ed09398-e18b-4756-94d5-d88a2a7c81ab" />

6. Select _Target_

   <img width="1612" height="303" alt="image" src="https://github.com/user-attachments/assets/d8a886f8-5668-4a7c-8aed-817580d16c16" />

7. Select _Lifecycle action_

   <img width="1011" height="198" alt="image" src="https://github.com/user-attachments/assets/eca4f518-a6ce-4fc7-b578-1d2ecf4e6d8d" />

8. Type _Number of days_ and click `Create rule`

   <img width="1831" height="287" alt="image" src="https://github.com/user-attachments/assets/c7a7c097-90f2-4f2b-b28b-2be28a202831" />

9. Later if you want to edit/disable/delete rule you can do it by clicking on `Actions`/three dot and then `Edit rule`

   <img width="1451" height="270" alt="image" src="https://github.com/user-attachments/assets/1de67856-d501-4ab2-af69-ba7b3f9b0ca8" />

# Creating Retention Rules

If you have active retention rules, you can’t _update, overwrite, or delete objects and their metadata, or delete buckets_, until the retention duration expires, or the retention rule is deleted.

Note: If bucket has versioning enabled (BucketVersioningEnabled) you cannot create retention rule. To suspend **Object versioning** head over to bucket details page and click on `Suspend`. If you need you can re-enable it from the same place.

<img width="963" height="77" alt="image" src="https://github.com/user-attachments/assets/280a301c-40d8-48bf-aa50-1a9d23a3b3b5" />

<img width="1608" height="731" alt="image" src="https://github.com/user-attachments/assets/67e44411-6447-49ac-9fdc-611bfc1b7cb7" />

1. **Navigation**

   From bucket details page switch to **Policies** section

   <img width="1522" height="883" alt="image" src="https://github.com/user-attachments/assets/16ac7306-bcde-4ded-be06-463d0fcc0cf3" />

2. Scroll down and under **Retention rules** click `Create rule`

   <img width="511" height="275" alt="image" src="https://github.com/user-attachments/assets/598b2e9b-b4db-4634-a174-daa3bf9ef1db" />

3. On the **Create retention rule** page type _Name_

   <img width="1067" height="196" alt="image" src="https://github.com/user-attachments/assets/3a4ca46a-eb43-4b45-a5ec-f7c560f3cb30" />

4. Select _Retention rule type_

   <img width="1588" height="190" alt="image" src="https://github.com/user-attachments/assets/eb0176c0-a1e7-4535-95d8-a3b8c5e2d577" />

   - **Time-bound**: Object modification is prevented for the retention duration you specify.
   - **Indefinite**: Object modification is prevented until you delete the retention rule.

5. If selected _Time-bound_ then specify _Retention duration_ (Days/Years)

   <img width="1035" height="311" alt="image" src="https://github.com/user-attachments/assets/f73362c2-a667-4743-ac4b-df86a1d32761" />

6. While enabling _retention rule lock_ be very carefull because when a rule is locked, only an increase in the retention duration is allowed and the rule can only be deleted by deleting the bucket. A bucket must be empty to be deleted. And to empty a bucket you will need to wait untill the retention period expires.

   <img width="1017" height="128" alt="image" src="https://github.com/user-attachments/assets/67000653-ff3f-4826-9d26-c6f23067e28c" />

7. Click `Create rule`

   <img width="323" height="83" alt="image" src="https://github.com/user-attachments/assets/a81cee12-5992-49f3-8dd1-c58b6aedcfcf" />
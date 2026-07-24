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


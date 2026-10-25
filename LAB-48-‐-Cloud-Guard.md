**OCI Cloud Guard acts as an automated, continuous security monitoring and response service (Cloud Security Posture Management, or CSPM). We need to grant different levels of access policies for various services (inspect/read/use/manage) to Cloud Guard. Once configured, it continuously inspects cloud resources, identifies misconfigurations, flags suspicious activities, and can automatically remediate security issues.**

**There are several important industry use cases, such as preventing accidental data leaks by alerting on or automatically blocking Object Storage buckets, database backups, or file systems that are mistakenly exposed to the public. It helps prevent network exposure and unintended open ports by scanning Security Lists and Network Security Groups (NSGs) for overly permissive rules. It can detect compromised credentials by identifying suspicious user activity, such as logins from unexpected geolocations, privilege escalation attempts, or API calls made outside standard operating hours. Cloud Guard continuously evaluates cloud configurations against industry benchmarks, such as the CIS OCI Benchmark, and provides a consolidated Security Score (abaove 89 is industry standard). It can also automatically remediate threats using responder recipes to shut down VMs, detach unauthorized public IP addresses, or revoke misconfigured firewall rules as soon as they are created.**

**To enable Cloud Guard follow step-by-step guide below**

1. **Search Cloud Guard in search box and click the Cloud Guard option appearing under Services**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/0072c765-7f97-416d-9471-c0e22dd9673b" />

2. **Click `Enable Cloud Guard`**

   <img width="1506" alt="image" src="https://github.com/user-attachments/assets/fdf75aec-37c7-40c0-a151-cce9fe128f8c" />

3. **Click `Create Policy`**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/1ff59d56-f8c1-4265-a098-ceb58a3da9b3" />

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/bacfc264-f2ec-482c-beeb-00cb86f94574" />

```
   allow service cloudguard to manage cloudevents-rules in tenancy where target.rule.type='managed'
   allow service cloudguard to read vaults in tenancy
   allow service cloudguard to read keys in tenancy
   allow service cloudguard to read compartments in tenancy
   allow service cloudguard to read tenancies in tenancy
   allow service cloudguard to read audit-events in tenancy
   allow service cloudguard to read compute-management-family in tenancy
   allow service cloudguard to read instance-family in tenancy
   allow service cloudguard to read virtual-network-family in tenancy
   allow service cloudguard to read volume-family in tenancy
   allow service cloudguard to read database-family in tenancy
   allow service cloudguard to read object-family in tenancy
   allow service cloudguard to read load-balancers in tenancy
   allow service cloudguard to read users in tenancy
   allow service cloudguard to read groups in tenancy
   allow service cloudguard to read policies in tenancy
   allow service cloudguard to read dynamic-groups in tenancy
   allow service cloudguard to read authentication-policies in tenancy
   allow service cloudguard to use network-security-groups in tenancy
   allow service cloudguard to read data-safe-family in tenancy
   allow service cloudguard to read autonomous-database-family in tenancy
   allow service cloudguard to read clusters in tenancy
   allow service cloudguard to read cluster-node-pools in tenancy
   allow service cloudguard to read mysql-instances in tenancy
   allow service cloudguard to inspect nosql-tables in tenancy
   allow service cloudguard to read postgres-db-systems in tenancy
   allow service cloudguard to read quotas in tenancy
   allow service cloudguard to read log-groups in tenancy
   Allow any-user to { WLP_BOM_READ } in tenancy where all { request.principal.id = target.agent.id, request.principal.type = 'workloadprotectionagent'}
   Allow any-user to { WLP_CONFIG_READ } in tenancy where all { request.principal.id = target.agent.id, request.principal.type = 'workloadprotectionagent'}
   Endorse any-user to { WLP_LOG_CREATE } in any-tenancy where all { request.principal.id = target.agent.id, request.principal.type = 'workloadprotectionagent' }
   Endorse any-user to { WLP_METRICS_CREATE } in any-tenancy where all { request.principal.id = target.agent.id, request.principal.type = 'workloadprotectionagent' }
   Endorse any-user to { WLP_ADHOC_QUERY_READ } in any-tenancy where all { request.principal.id = target.agent.id, request.principal.type = 'workloadprotectionagent' }
   Endorse any-user to { WLP_ADHOC_RESULTS_CREATE } in any-tenancy where all { request.principal.id = target.agent.id, request.principal.type = 'workloadprotectionagent'}
   ```
4. **Select your region, select `All` in compartments, select `OCI Configuration Detector Recipe (Oracle managed)` in `Configuration detector recipe`, and in `Activity detector recipe` select `OCI Activity Detector Recipe (Oracle managed)`**

   <img width="1920" alt="image" src="https://github.com/user-attachments/assets/a7282257-46b9-49f1-a866-ad54a7f46e6f" />

5. **After you finish Cloud Guard setup you see `Go to Cloud Guard` option instead of `Enable Cloud Guard` option click on `Go to Cloud  Guard`**

   <img width="1505" alt="image" src="https://github.com/user-attachments/assets/e3ce5d5a-0647-459a-ab27-2943bda2d23c" />

   <img width="1919" alt="image" src="https://github.com/user-attachments/assets/703542f6-3503-4c8a-a0c3-78a76ed8d555" />

6. 

<img width="1611" height="287" alt="image" src="https://github.com/user-attachments/assets/981a794d-a3c8-445e-9a7a-cc4fdee8febb" />

<img width="1919" height="807" alt="image" src="https://github.com/user-attachments/assets/038a9d8a-b484-4c5c-989d-d2a223f6001f" />

<img width="1920" height="425" alt="image" src="https://github.com/user-attachments/assets/25c3a288-f0d4-4138-a576-384464eb0661" />

<img width="1920" height="430" alt="image" src="https://github.com/user-attachments/assets/b38b0632-3832-48a0-bdc0-70992bb2ee15" />

<img width="1920" height="428" alt="image" src="https://github.com/user-attachments/assets/5c9f927a-bfe9-4b71-9d09-ae8a2885de40" />

<img width="1919" height="406" alt="image" src="https://github.com/user-attachments/assets/d9c9d561-c4f8-4a97-9b5a-ee340d1c3ffd" />

<img width="1919" height="413" alt="image" src="https://github.com/user-attachments/assets/741650b9-07bf-4dc4-a10a-d47546968b2c" />

<img width="321" height="461" alt="image" src="https://github.com/user-attachments/assets/08a57b5e-39d8-4930-b14c-b84bb8d62e86" />

<img width="1919" height="797" alt="image" src="https://github.com/user-attachments/assets/384a57a6-f006-44b6-a40a-5530c8afb320" />

<img width="1919" height="462" alt="image" src="https://github.com/user-attachments/assets/9935da73-73c1-4ebc-a3f9-3403b4d565b2" />

<img width="321" height="461" alt="image" src="https://github.com/user-attachments/assets/7d69050b-35bd-4fa5-80eb-868d44c07e55" />

<img width="1920" height="732" alt="image" src="https://github.com/user-attachments/assets/62881556-19e9-4960-9b79-56e36cca8dd0" />

<img width="1920" height="734" alt="image" src="https://github.com/user-attachments/assets/b98ae1c0-ff24-4e3e-9f50-f7b0fcc49fd1" />

<img width="1919" height="630" alt="image" src="https://github.com/user-attachments/assets/99cbfa23-9b25-449e-9b1e-2c0a88a01a7e" />

<img width="1920" height="421" alt="image" src="https://github.com/user-attachments/assets/383eadf5-051e-48b8-bee6-817634c0a4d9" />

<img width="321" height="461" alt="image" src="https://github.com/user-attachments/assets/450de048-9696-4db4-802c-1f856db8562d" />

<img width="1919" height="468" alt="image" src="https://github.com/user-attachments/assets/cff4f2a7-d54c-460f-9b59-a7c92ffdedb4" />

<img width="1920" height="474" alt="image" src="https://github.com/user-attachments/assets/a456e4d5-f2c8-497f-8587-1d000c13a051" />

<img width="321" height="461" alt="image" src="https://github.com/user-attachments/assets/2d61b0de-1cc3-44e0-bbc0-f2ed332fcc8c" />

<img width="1919" height="966" alt="image" src="https://github.com/user-attachments/assets/8e6ca020-5166-4de9-a6df-cb7130f4228b" />
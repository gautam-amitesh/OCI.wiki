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

5. **After you finish Cloud Guard setup you see `Go to Cloud Guard` option instead of `Enable Cloud Guard` option**
<img width="1505" alt="image" src="https://github.com/user-attachments/assets/e3ce5d5a-0647-459a-ab27-2943bda2d23c" />

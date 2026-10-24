<img width="1920" alt="image" src="https://github.com/user-attachments/assets/0072c765-7f97-416d-9471-c0e22dd9673b" />

<img width="1506" alt="image" src="https://github.com/user-attachments/assets/fdf75aec-37c7-40c0-a151-cce9fe128f8c" />

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/1ff59d56-f8c1-4265-a098-ceb58a3da9b3" />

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

<img width="1920" height="412" alt="image" src="https://github.com/user-attachments/assets/bacfc264-f2ec-482c-beeb-00cb86f94574" />

<img width="1920" height="492" alt="image" src="https://github.com/user-attachments/assets/a7282257-46b9-49f1-a866-ad54a7f46e6f" />

<img width="1505" height="282" alt="image" src="https://github.com/user-attachments/assets/e3ce5d5a-0647-459a-ab27-2943bda2d23c" />

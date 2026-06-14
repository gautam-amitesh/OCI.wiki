# Policy Creation
While creating policies, keep in mind that policies are inherited from parent to child compartments, but the reverse is not true. For example, if I grant the inspect policy to `Compartment A`, then its child compartments `Compartment A1` and `Compartment A2` will inherit it. However, if I grant the inspect policy to `Compartment A1` or `Compartment A2`, `Compartment A` will not inherit it.

* Navigate to `Policies`
```
Navigation menu > Identity & Security > Policies
```

***

* On the policies page click `Create Policy`

<img width="443" height="287" alt="image" src="https://github.com/user-attachments/assets/6b164c73-a8bf-403b-9a1b-33e5c5c228cd" />

***

## Compartment level 

### Providing the `inspect` policy to the `hub-group` for the `hub_compartment`

* Provide `Name` and `Description` and select `hub_compartment` from `Compartment` list

<img width="1042" height="426" alt="image" src="https://github.com/user-attachments/assets/59baee35-9b04-4a9f-8a13-7b93bc766fd8" />

***

* Write policies inside `Policy Builder` and click `Create`

<img width="1848" height="548" alt="image" src="https://github.com/user-attachments/assets/c35916f9-7686-4395-96f6-7e983c393137" />

***

### Providing the `read` policy to the `hub-group` for the `hub_compartment`
First, I removed the `inspect` policy for the `hub-group` because `read` is higher in the hierarchy, so it includes both `inspect` and `read` policies.

* Provide `Name` and `Description` and select `hub_compartment` from `Compartment` list

<img width="1102" height="420" alt="image" src="https://github.com/user-attachments/assets/7143d0cb-1bb8-4bde-8e47-1c645219a4d0" />

***

* Write policies inside `Policy Builder` and click `Create`

<img width="1877" height="533" alt="image" src="https://github.com/user-attachments/assets/36a8e5a7-fbde-4f6e-9b6e-6c3f3a2eefed" />

***

### Providing the `use` policy to the `hub-group` for the `hub_compute_storage_compartment`

* Provide `Name` and `Description` and select `hub_compute_storage_compartment` from `Compartment` list

<img width="1107" height="431" alt="image" src="https://github.com/user-attachments/assets/bd35dfc0-8d7d-4389-af42-56becdcea22b" />

***

* Write policies inside `Policy Builder` and click `Create`

<img width="1877" height="530" alt="image" src="https://github.com/user-attachments/assets/c45fe26f-ddfc-46bb-8565-685586be8eec" />

***

### Providing the `manage` policy to the `hub-group` for the `hub_compute_storage_compartment`
First, I removed the `use` policy for the `hub-group` because `manage` is highest in the hierarchy, so it includes all `inspect`, `read`, and `use` policies.

* Provide `Name` and `Description` and select `hub_compute_storage_compartment` from `Compartment` list

<img width="1107" height="431" alt="image" src="https://github.com/user-attachments/assets/c4bf4c3a-0a1c-47af-b2d5-f98596a3b440" />

***

* Write policies inside `Policy Builder` and click `Create`

<img width="1878" height="540" alt="image" src="https://github.com/user-attachments/assets/0505c535-465a-448e-b87c-719adc4911df" />

***

## Tenancy level
`Administrators` is the group where `tenancy` owners reside, and they require the highest level of policy to manage all resources in the tenancy. There is already a policy named `Tenant Admin Policy` that provides the privilege to manage all resources. To review this policy, head over to the `Policy` page and follow the instructions below.

* Change the Applied filters to `root` in my case it's `devoncloud01 (root)`

<img width="1591" height="570" alt="image" src="https://github.com/user-attachments/assets/5843a9bb-1f23-41bc-9859-4e77b92fb4b4" />

* Click `Tenant Admin Policy`

<img width="1482" height="142" alt="image" src="https://github.com/user-attachments/assets/2a3dd238-1099-495b-a47e-e92d5d051369" />

* Head over to `Statements` section

<img width="1590" height="52" alt="image" src="https://github.com/user-attachments/assets/fbad0c9f-a7a6-4138-aed6-59e023f69177" />

* Here you can see the policy statement written

<img width="1528" height="423" alt="image" src="https://github.com/user-attachments/assets/cabc4434-6303-4be7-b3bd-5643a40799a1" />

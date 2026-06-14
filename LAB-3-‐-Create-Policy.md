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

## Providing the `inspect` policy for the `hub-group` to the `hub_compartment`

* Provide `Name` and `Description` and select `hub_compartment` from `Compartment` list

<img width="1042" height="426" alt="image" src="https://github.com/user-attachments/assets/59baee35-9b04-4a9f-8a13-7b93bc766fd8" />

***

* Write policies inside `Policy Builder` and click `Create`

<img width="1848" height="548" alt="image" src="https://github.com/user-attachments/assets/c35916f9-7686-4395-96f6-7e983c393137" />

***

## Providing the `read` policy for the `hub-group` to the `hub_compartment`
First, I removed the `inspect` policy for the `hub-group` because `read` is higher in the hierarchy, so it includes both `inspect` and `read` policies.

* Provide `Name` and `Description` and select `hub_compartment` from `Compartment` list

<img width="1102" height="420" alt="image" src="https://github.com/user-attachments/assets/7143d0cb-1bb8-4bde-8e47-1c645219a4d0" />

***

* Write policies inside `Policy Builder` and click `Create`

<img width="1877" height="533" alt="image" src="https://github.com/user-attachments/assets/36a8e5a7-fbde-4f6e-9b6e-6c3f3a2eefed" />

***

## Providing the `use` policy for the `hub-group` to the `hub_compute_storage_compartment`

* Provide `Name` and `Description` and select `hub_compute_storage_compartment` from `Compartment` list

<img width="1107" height="431" alt="image" src="https://github.com/user-attachments/assets/bd35dfc0-8d7d-4389-af42-56becdcea22b" />

***

* Write policies inside `Policy Builder` and click `Create`

<img width="1877" height="530" alt="image" src="https://github.com/user-attachments/assets/c45fe26f-ddfc-46bb-8565-685586be8eec" />

***

## Providing the `manage` policy for the `hub-group` to the `hub_compute_storage_compartment`
First, I removed the `use` policy for the `hub-group` because `manage` is highest in the hierarchy, so it includes all `inspect`, `read`, and `use` policies.

* Provide `Name` and `Description` and select `hub_compute_storage_compartment` from `Compartment` list

<img width="1107" height="431" alt="image" src="https://github.com/user-attachments/assets/c4bf4c3a-0a1c-47af-b2d5-f98596a3b440" />

***

* Write policies inside `Policy Builder` and click `Create`

<img width="1878" height="540" alt="image" src="https://github.com/user-attachments/assets/0505c535-465a-448e-b87c-719adc4911df" />
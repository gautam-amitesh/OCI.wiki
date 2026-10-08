# Network Path Analyzer

Where **Network Visualizer** focuses on what exists, where it resides, and how gateways and subnets are linked at the infrastructure layer, **Network Path Analyzer** is a simulation tool that tests whether a packet with a specific `source IP`, `destination IP`, `protocol`, and `port` can successfully pass through **_security lists, NSGs, route tables,_** and **_firewalls_**. Its primary use cases include **_silent drop troubleshooting, pre-deployment verification, and security and compliance inspection_**.

**Navigation**

```
Navigation menu > Networking > Network Command Center > Network Visualizer
```

<img width="1919" alt="image" src="https://github.com/user-attachments/assets/2fa38ec7-3cfc-4d6a-bb76-ef598bd86c71" />

- **Set up Network Path Analyzer policies**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/ffaabc4e-835e-4ebe-bad2-9d26865505f0" />

- **Click `Set up Network Path Analyzer policies`**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/c2a650f8-5bc5-41ec-a2cc-2c906383560a" />

- **Click `Close` when process shows 100% done**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/911e2c56-4516-4289-a6e0-2bf52b42568d" />

- **If you are unable to access Network path analyzer, please contact your tenancy-admin for configuration of user policy.**

  <img width="1655" alt="image" src="https://github.com/user-attachments/assets/5eee87de-6dca-4518-89f1-d15e7dba4a8f" />

  <img width="1534" alt="image" src="https://github.com/user-attachments/assets/efc1e13a-41a2-4af3-adea-762f1fbf8a02" />

- **When you are all set to go click `Create path analysis`**

  <img width="1655" alt="image" src="https://github.com/user-attachments/assets/e785c404-0e89-4cc4-819e-c9e8e009578c" />

## Local Computer to Bastion Server

- **Configure Analysis**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/e7a46ea4-2704-4f6b-9da0-5ec75c2d7533" />

- **Source**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/aaaa4559-69dd-4630-a283-ae515280d9f6" />

- **Destination and Direction (typically Bi-directional when we are using TCP 3-way handshake)**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/75e70e6a-cca2-4399-87f0-8470ae15898d" />

- **Click `Run analysis`**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/30b29026-60fc-4c0e-897f-a3aa1e1caeee" />

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/8fc07cd2-b344-455d-9d55-2e7d7f54793d" />

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/b0b4312e-c27f-4e7b-8e8d-d0aab4df16ed" />

- **It shows unreachable lets check why**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/fc77bcab-ff4d-408a-80c6-745f944610d9" />

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/8ed958e0-a4f9-4a74-89de-df90c1c8c9f8" />

- **We need to check ingress SL for public subnet of hub vcn**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/b0fb0ba3-0087-4159-938c-636b27f130de" />

- **We can see that the source IP is wrong lets update SL with local computer's IP address**

  <img width="1655" alt="image" src="https://github.com/user-attachments/assets/8a6db7de-3ae1-4f97-ad65-9759df4d2690" />

- **Analyze again**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/073c7da4-9b9b-44e4-ba2f-f85fbb8a9ea6" />

  <img width="1920" alt="image" src="https://github.com/user-attachments/assets/74624092-6b48-48aa-a228-2f857f59beca" />

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/d6ff7964-d7b7-4966-9e1d-6b3a56efded6" />

## Bastion Server to Application Server

- **Configure Analysis**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/dcda8ffa-f4a9-4345-b086-0206198b8968" />

- **Source**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/bf9d5f05-1551-4cd9-ac11-6a84dd7f6006" />

- **Destination and Direction (typically Bi-directional when we are using TCP 3-way handshake)**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/2eb7478e-5065-48f1-a3f3-95ab18984ca0" />

- **Click `Run analysis`**

  <img width="1918" alt="image" src="https://github.com/user-attachments/assets/dd07b9ae-4947-448c-a060-dafbfc28134e" />

- **Result `Reachable`**

  <img width="1919" alt="image" src="https://github.com/user-attachments/assets/11c1816d-1c9e-4b57-b8aa-e1067202f0d2" />

## Conclusion

Currently, when I was performing those tests, my instances were stopped, but they still showed as reachable because the tool only simulates the operation and checks the path it does not verify whether a server is running or stopped. Therefore, while it is better to use these tools, it is also important to troubleshoot networks manually by actually attempting a connection.

<img width="1919" alt="image" src="https://github.com/user-attachments/assets/47807c5b-1818-4d64-91be-e475ddff60a6" />
# Network Visualizer

In industries where there are multiple **_VCNs and their connections_**, it becomes difficult to visualize the **_virtual networking topology_** mentally without noting it down or drawing a diagram by manually inspecting all network configurations. To address this challenge, OCI provides a **_native, console-based diagnostic and visualization tool_** that offers an **_interactive, graphical representation_**. Instead of manually inspecting individual route tables, subnets, and gateways across compartments, **Network Visualizer** automatically renders the `parent-child` relationships and `connectivity paths` between network resources.

**Navigation**

```
Navigation menu > Networking > Network Command Center > Network Visualizer
```

<img width="1918" height="678" alt="image" src="https://github.com/user-attachments/assets/e901f74d-9b95-499a-b96e-4d42275c714b" />

***

- **Click `Change compartment` to switch to desired root(tenancy)/application/service compartment**

  <img width="1919" height="991" alt="image" src="https://github.com/user-attachments/assets/adcfe160-1662-43bd-8ec0-d270aa36a797" />

  <img width="1917" height="988" alt="image" src="https://github.com/user-attachments/assets/2d677405-40f0-4d7d-bca3-8092d3c27160" />

- **To view child compartment resources together click `Include child compartments`**

  <img width="1916" height="988" alt="image" src="https://github.com/user-attachments/assets/d17a4fb8-524b-4713-95cd-93c2deee4eae" />

  <img width="1912" height="994" alt="image" src="https://github.com/user-attachments/assets/cc93b69b-a266-4772-8670-00d4ac8017ac" />

- **To view more information about a resource click `on that resource icon`**

  <img width="1918" height="987" alt="image" src="https://github.com/user-attachments/assets/180859c1-d755-491a-99cf-db5ad281cf94" />

  <img width="1841" height="850" alt="image" src="https://github.com/user-attachments/assets/46200d92-45f5-4659-8179-63f3b23adbf8" />

  <img width="1840" height="850" alt="image" src="https://github.com/user-attachments/assets/68a6ca1a-2910-49d9-936b-6b8ed4db0ec1" />

  <img width="1839" height="850" alt="image" src="https://github.com/user-attachments/assets/a19ac6f9-3fc2-43b1-94ff-95dcf873ae51" />

  <img width="1845" height="863" alt="image" src="https://github.com/user-attachments/assets/36a3dcc9-d079-432f-b59e-c3a484003f1c" />

***

# Network Path Analyzer

Where **Network Visualizer** focuses on what exists, where it resides, and how gateways and subnets are linked at the infrastructure layer, **Network Path Analyzer** is a simulation tool that tests whether a packet with a specific `source IP`, `destination IP`, `protocol`, and `port` can successfully pass through **_security lists, NSGs, route tables,_** and **_firewalls_**. Its primary use cases include **_silent drop troubleshooting, pre-deployment verification, and security and compliance inspection_**.

**Navigation**

```
Navigation menu > Networking > Network Command Center > Network Visualizer
```

<img width="1919" height="682" alt="image" src="https://github.com/user-attachments/assets/2fa38ec7-3cfc-4d6a-bb76-ef598bd86c71" />

- **Set up Network Path Analyzer policies**

  <img width="1919" height="584" alt="image" src="https://github.com/user-attachments/assets/ffaabc4e-835e-4ebe-bad2-9d26865505f0" />

- **Click `Set up Network Path Analyzer policies`**

  <img width="1919" height="987" alt="image" src="https://github.com/user-attachments/assets/c2a650f8-5bc5-41ec-a2cc-2c906383560a" />

- **Click `Close` when process shows 100% done**

  <img width="1919" height="992" alt="image" src="https://github.com/user-attachments/assets/911e2c56-4516-4289-a6e0-2bf52b42568d" />

- **If you are unable to access Network path analyzer, please contact your tenancy-admin for configuration of user policy.**

  <img width="1655" height="584" alt="image" src="https://github.com/user-attachments/assets/5eee87de-6dca-4518-89f1-d15e7dba4a8f" />

  <img width="1534" height="990" alt="image" src="https://github.com/user-attachments/assets/efc1e13a-41a2-4af3-adea-762f1fbf8a02" />

- **When you are all set to go click `Create path analysis`**

  <img width="1655" height="585" alt="image" src="https://github.com/user-attachments/assets/e785c404-0e89-4cc4-819e-c9e8e009578c" />

## Local Computer to Bastion Server

- **Configure Analysis**

  <img width="1919" height="514" alt="image" src="https://github.com/user-attachments/assets/e7a46ea4-2704-4f6b-9da0-5ec75c2d7533" />

- **Source**

  <img width="1919" height="606" alt="image" src="https://github.com/user-attachments/assets/aaaa4559-69dd-4630-a283-ae515280d9f6" />

- **Destination and Direction (typically Bi-directional when we are using TCP 3-way handshake)**

  <img width="1919" height="676" alt="image" src="https://github.com/user-attachments/assets/75e70e6a-cca2-4399-87f0-8470ae15898d" />

- **Click `Run analysis`**

  <img width="1919" height="989" alt="image" src="https://github.com/user-attachments/assets/30b29026-60fc-4c0e-897f-a3aa1e1caeee" />

  <img width="1919" height="986" alt="image" src="https://github.com/user-attachments/assets/8fc07cd2-b344-455d-9d55-2e7d7f54793d" />

  <img width="1919" height="986" alt="image" src="https://github.com/user-attachments/assets/b0b4312e-c27f-4e7b-8e8d-d0aab4df16ed" />

- **It shows unreachable lets check why**

  <img width="1919" height="360" alt="image" src="https://github.com/user-attachments/assets/fc77bcab-ff4d-408a-80c6-745f944610d9" />

  <img width="1919" height="983" alt="image" src="https://github.com/user-attachments/assets/8ed958e0-a4f9-4a74-89de-df90c1c8c9f8" />

- **We need to check ingress SL for public subnet of hub vcn**

  <img width="1919" height="678" alt="image" src="https://github.com/user-attachments/assets/b0fb0ba3-0087-4159-938c-636b27f130de" />

- **We can see that the source IP is wrong lets update SL with local computer's IP address**

  <img width="1655" height="619" alt="image" src="https://github.com/user-attachments/assets/8a6db7de-3ae1-4f97-ad65-9759df4d2690" />

- **Analyze again**

  <img width="1919" height="992" alt="image" src="https://github.com/user-attachments/assets/073c7da4-9b9b-44e4-ba2f-f85fbb8a9ea6" />

  <img width="1920" height="663" alt="image" src="https://github.com/user-attachments/assets/74624092-6b48-48aa-a228-2f857f59beca" />

  <img width="1919" height="987" alt="image" src="https://github.com/user-attachments/assets/d6ff7964-d7b7-4966-9e1d-6b3a56efded6" />

## Bastion Server to Application Server

- **Configure Analysis**

  <img width="1919" height="512" alt="image" src="https://github.com/user-attachments/assets/dcda8ffa-f4a9-4345-b086-0206198b8968" />

- **Source**

  <img width="1919" height="577" alt="image" src="https://github.com/user-attachments/assets/bf9d5f05-1551-4cd9-ac11-6a84dd7f6006" />

- **Destination and Direction (typically Bi-directional when we are using TCP 3-way handshake)**

  <img width="1919" height="794" alt="image" src="https://github.com/user-attachments/assets/2eb7478e-5065-48f1-a3f3-95ab18984ca0" />

- **Click `Run analysis`**

  <img width="1918" height="984" alt="image" src="https://github.com/user-attachments/assets/dd07b9ae-4947-448c-a060-dafbfc28134e" />

- **Result `Reachable`**

  <img width="1919" height="983" alt="image" src="https://github.com/user-attachments/assets/11c1816d-1c9e-4b57-b8aa-e1067202f0d2" />

## Conclusion

Currently, when I was performing those tests, my instances were stopped, but they still showed as reachable because the tool only simulates the operation and checks the path it does not verify whether a server is running or stopped. Therefore, while it is better to use these tools, it is also important to troubleshoot networks manually by actually attempting a connection.

<img width="1919" height="504" alt="image" src="https://github.com/user-attachments/assets/47807c5b-1818-4d64-91be-e475ddff60a6" />
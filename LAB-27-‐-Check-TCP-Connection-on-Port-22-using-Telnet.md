I have an instance named `bastion_server-01` in the public subnet `public subnet-hub-vcn` of VCN `hub-vcn`. Now, I am going to create another instance named `amazon_server` in the private subnet `private subnet-hub-vcn` of VCN `hub-vcn` to test `TCP` connectivity on `Port 22` of this instance from `bastion_server-01` using **Telnet**.

# Creating Instance in Private Subnet

While creating an instance in a private subnet, I prefer to name it after the associated application. For example, if I am creating a server for the Amazon application, I will name it `amazon_server`. I am choosing the same public key for instance creation that I created earlier and used for `bastion_server-01`; however, you can create a new one based on specific requirements. In the snapshot below, you will see two servers `bastion_server-01` and `amazon_server` where `amazon_server` does not have any public IP because it was created inside a private subnet.

<img width="1681" height="448" alt="image" src="https://github.com/user-attachments/assets/e6bf8057-d37a-4802-84d2-4b0bffe60042" />

# Allow Required Protocols in SL

Before we start testing connectivity for the `TCP` protocol on a specific port using `telnet`, we first need to ensure basic connectivity with the `ping` command. However, before that, we must check the rules in the security lists of the public and private subnets to verify whether they allow the required `protocols`, `ports`, and `IPs`.

## Allow Login

I have already allowed log in for `bastion_server-01` and for allowing log in to `amazon_server` I need to allow incoming traffic on `Port 22` from private IP of `bastion_server-01` using `TCP` protocol

<img width="1200" height="459" alt="image" src="https://github.com/user-attachments/assets/00ccc9d6-8980-49c6-afc2-ab752853da13" />

## Allow Basic Connectivity

For allowing basic connectivity between `amazon_server` and `bastion_server-01` I need to allow outgoing traffic from `bastion_server-01` to private IP of `amazon_server` using `ICMP` protocol also I need to allow incoming traffic from private IP of `bastion_server-01` to `amazon_server`.

1. Public Subnet's SL

   <img width="1200" height="453" alt="image" src="https://github.com/user-attachments/assets/c819de6f-23b8-4b7f-a06f-1aed7aed373e" />

   <img width="1676" height="868" alt="image" src="https://github.com/user-attachments/assets/82eadc3b-5b96-4760-aed8-1f6d21f18b13" />

2. Private Subnet's SL

   <img width="1192" height="467" alt="image" src="https://github.com/user-attachments/assets/04a77918-0c5c-4e96-b771-303e0a161059" />

   <img width="1681" height="917" alt="image" src="https://github.com/user-attachments/assets/25fa1dbf-3632-4d57-8175-f8359901e687" />

## Allow Internet Connectivity on Public Subnet

`ping` is a fundamental network diagnostic tool included with our OS but `telnet` is an older and insecure tool disabled by default so we need to install  Telnet separately from OS's package manager. For downloading any package from package manager we need to connect to the internet and in this case we mostly don't know the port, protocol, and IP address so I need to allow outgoing traffic from `bastion_server-01` to `0.0.0.0/0` using all protocols.

<img width="1198" height="384" alt="image" src="https://github.com/user-attachments/assets/6f586127-8c6e-4934-8a38-f5bc2371435c" />

<img width="1680" height="883" alt="image" src="https://github.com/user-attachments/assets/2761eee5-9d95-4073-b0ba-41ae287d5e79" />

# Check Basic Connectivity

To check basic connectivity between `bastion_server-01` and `amazon_server`, I need to run the `ping` command in the terminal of either instance. I prefer running the `ping` command inside the terminal of `bastion_server-01` because it is comparatively easier. Let’s log in to `bastion_server-01` using PuTTY and run `ping 10.0.1.52`, where `10.0.1.52` is the private IP of `amazon_server`.

<img width="717" height="403" alt="image" src="https://github.com/user-attachments/assets/0d5a1b73-77d6-4b88-bb3c-5d012578dc07" />

When I run the `ping` command, it shows that packet exchange is successfully taking place between the two instances.

# Check TCP Connection on Port 22

First, I need to install the `telnet` package on `bastion_server-01` using my OS’s package manager, `dnf`. I am running Oracle Linux version `9`; for versions `8` and `9`, it is recommended to use the new package manager `dnf`. However, if you are on older versions such as `5`, `6`, or `7`, you will need to use the legacy package manager `yum`. To proceed, switch to the `root` user using `sudo su - root` and then run `dnf install telnet -y` or you can provide root privilege to a single command only by running `sudo dnf install telnet -y`.

<img width="1899" height="940" alt="image" src="https://github.com/user-attachments/assets/339c1f58-b17c-4de1-a9d1-591b704d51f9" />

Now I will run `telnet 10.0.1.52 22` to test `TCP` connectivity on `Port 22` of `amazon_server`, which will verify whether I will be able to log in to `amazon_server`.

<img width="528" height="166" alt="image" src="https://github.com/user-attachments/assets/b92e6fcc-8720-42e9-8f06-27480a5f276e" />

We can see the result which says `Connected to 10.0.1.52` which means the connection is successful. To exit a `telnet` session press and hold the `Ctrl` key, then press the `]` key. This will break our active connection and bring us to the `telnet>` prompt, type `quit` and press `Enter`.

<img width="556" height="207" alt="image" src="https://github.com/user-attachments/assets/498b90b3-8ca5-4394-9d3e-e5d389bf8316" />
When a user reports that “**the application is down**,” it means the user sent a request but did not receive a response from the application.

When a user sends a request (**TCP packet**), it goes through several checks before it finally reaches the **backend application** (Node/Python/Java). The user’s complaint does not reveal where in the chain the failure occurred; it only indicates that the client was unable to complete the request.

<img width="1090" height="141" alt="image" src="https://github.com/user-attachments/assets/31f3770b-3a5e-445e-a0f9-1b6235181ea5" />

We follow the standard **outside-in** troubleshooting methodology, starting from the **Client/Hub Ingress Connectivity** then **Private Subnet's Security List** then **App Server's OS Firewall** then **httpd ** then **Backen App**.
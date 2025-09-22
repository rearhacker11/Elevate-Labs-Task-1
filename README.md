# Elevate-Labs-Task-1
"A comprehensive report for Task 1 of the Elevate Labs Cyber Security Internship. The project demonstrates an understanding of network security fundamentals, including Nmap port scanning, risk assessment of open ports, and answers to technical interview questions."
Elevate Labs Cyber Security Internship - Task 1 Report
Intern Name: Anuj Amar Sawant Task: Scan Your Local Network for Open Ports Date: September 22, 2025

1. Objective
The main objective of this task was to understand the fundamentals of network reconnaissance and discover open ports on my local network. I performed this task using a tool called Nmap, with the goal of understanding network service exposure and potential security risks.

2. Process and Tools
For this task, I used Nmap, which is a powerful and widely-used network scanner.
Identifying My Local IP Range: First, I determined my local network's IP range, which is 192.168.56.0/24.
Nmap Scan Command: I used the following command to scan my network: nmap -sS 192.168.56.0/24
This command executed a TCP SYN scan (also known as a "half-open" scan) on my network.

3. Scan Results
After the Nmap scan, I found several open ports on the IP address 192.168.56.1. Here are the details:
Port
Protocol
Service
135
TCP
msrpc
139
TCP
netbios-ssn
445
TCP
microsoft-ds
8000
TCP
http-proxy

Export to Sheets
Screenshot of Scan Output:
(Please insert your Nmap scan screenshot here)

4. Analysis of Open Ports and Security Risks
Here is an analysis of the potential risks associated with the open ports found on my network:
Ports 135, 139, and 445: These ports are used for Windows file and print sharing services. If left unsecured, attackers could exploit vulnerabilities to gain remote code execution or unauthorized access to data.
Port 8000: This is often used for web services or proxies. If improperly configured, it could lead to data leakage or other web-based attacks.
To mitigate these risks, it is crucial to use a robust firewall and only keep essential ports open.

5. Interview Questions & Answers
Here are the answers to the key concepts I learned while completing this task:
1. What is an open port? An open port is a virtual gateway on a computer that is configured to accept incoming network traffic for a specific service or application.
2. How does Nmap perform a TCP SYN scan? Nmap performs a "half-open" scan by sending a SYN packet to a target port. If the port is open, the target replies with a SYN/ACK, and Nmap immediately responds with an RST packet to terminate the connection without completing the handshake.
3. What risks are associated with open ports? Open ports can lead to unauthorized access, exploitation of software vulnerabilities, and information leakage, providing attackers with opportunities to compromise a system.
4. Explain the difference between TCP and UDP scanning. TCP scanning is connection-oriented and more reliable, based on a 3-way handshake. UDP scanning is connectionless, making it more challenging to determine a port's status as it doesn't confirm a connection.
5. How can open ports be secured? Open ports can be secured by using a firewall, disabling unnecessary services, and restricting access to only trusted IP addresses.
6. What is a firewall's role regarding ports? A firewall acts as a security barrier, filtering network traffic based on rules to block unwanted ports from being accessed externally.
7. What is a port scan and why do attackers perform it? A port scan is the process of probing a network to identify open ports. Attackers perform it to map the network, identify vulnerabilities, and gather information for a planned attack.
8. How does Wireshark complement port scanning? Wireshark complements port scanning by capturing and analyzing network packets, allowing you to see the actual packets sent and received during a scan, which helps in confirming and understanding the scanning process.
<img width="1918" height="1010" alt="image" src="https://github.com/user-attachments/assets/e9591e75-edac-4136-8e89-d55c3b4db025" />



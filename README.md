This will help you to set up and use a firewall on a Linux system.

 About This Project

For my Cyber Security Internship, I undertook Task 4 which involves setting up and configuring a Firewall on a Linux system at Elevate Labs.

A firewall is an essential part of network security because it is the one that helps to regulate network traffic both inwards and outwards following certain rules.

This hands-on activity was helpful to know how firewalls are used to secure systems against unauthorized network access.

 Objectives

Familiarize with basics of Firewalls.
Install and set up UFW on Kali Linux.
To see current firewall rules.
- Set rules that will deny incoming traffic on particular ports.
- If necessary, allow SSH traffic.
- Test firewall configurations.
- Delete the temporary firewall rules.
Know the principles behind network traffic filtering using firewalls.

 The tools and technologies that are used.

| Tool | Purpose |
|---|---|
Kali Linux is an operating system.Kali Linux is an OS (operating system).
| UFW | Firewall management |
A Firewall Console is used to run the firewall command.
A tool for probing network connections.Network connection probing tool (netcat).
Documentation and submission of projects | GitHub |

 Practical Implementation

Step 1: Checking UFW Installation

First I determined if UFW was installed in my Kali Linux system.

Command:

```bash
sudo ufw version
```

If UFW isn't installed, it was installed with:

```bash
sudo apt update
sudo apt install ufw -y
```

 2. Firewall Status: to check the status of the firewall, click this button.

Following installation, we examined the status of the firewall.

Command:

```bash
sudo ufw status verbose
```

This command shows if the firewall is on or off, and lists the firewall rules that are currently set up.

Step 3: Viewing existing Firewall rules:

To view the firewall rules with their respective numbers, I executed:

```bash
sudo ufw status numbered
```

This was useful for me to know what traffic was enabled/disabled.

 In this step, you will set up the firewall rules.In this step, you will configure the Firewall Rules.

I learnt how to make firewall rules to limit network traffic.

I set up the default policies of the firewall:

```bash
sudo ufw default deny incoming
```

```bash
sudo ufw default allow outgoing
```

These rules are set up to deny incoming connections unless they are requested, and to permit outgoing connections.

 Step 5: Block Incoming Traffic on Port 23

Port 23 is known for Telnet, which does not encrypt communications.

To block incoming traffic to port 23 on the TCP protocol, I used:

```bash
sudo ufw deny 23/tcp
```

This is a rule to block incoming TCP connection to port 23 on the firewall.

I checked the rule by:

```bash
sudo ufw status numbered
```

 SSH Traffic is allowed now, as shown in Step 6.

SSH is a popular protocol that employs the TCP port 22 and allows a user to make a secure remote connection to a Linux system.

I used the following options for incoming SSH connections:

```bash
sudo ufw allow 22/tcp
```

This rule allows the SSH protocol to be received.

If the system is to be managed remotely, the SSH allow rule should be set up in advance of enabling the firewall, so as to be able to maintain remote access to the system.

 Now you need to enable the Firewall.Now you need to enable the Firewall.

I configured the rules that I needed and then turned on UFW:

```bash
sudo ufw enable
```

I ran the following command to check if the firewall was on:

```bash
sudo ufw status verbose
```

 In Step 8, test the Firewall Rules.In Step 8, test the Firewall Rules.

Once the firewall rules were in place I played around with testing network connectivity.

For instance, Netcat can be used to see if a service is open for connections.

Command:

```bash
nc -vz 127.0.0.1 23
```

Checks for the presence of a service on the local machine, port 23.

A local connection test is not sufficient to determine if the firewall is allowing the remote inbound traffic. An investigation should be conducted from a different authorized device to ensure that the connection is made from a different device to observe the behavior of the firewall.

 The area in the middle is the Temporary Firewall Rule.The middle section is the Temporary Firewall Rule.

Once done, I deleted the temporary port-blocking rule and reconfigured my machine as it was before.

Command:

```bash
sudo ufw delete deny 23/tcp
```

Then, I confirmed the modified firewall configuration:

```bash
sudo ufw status numbered
```

This meant that the temporary test rule was eliminated.

 Firewall Configuration Summary

This is a summary of the firewall rules that were used in this exercise.

| Rule | Configuration | Purpose |
|---|---|---|
Default Incoming | Deny | Block incoming traffic that is not requested |
No action | Yes | Do not block |
Deny | Block incoming Telnet traffic | Port 23 TCP |
Accept incoming SSH connections |

The following are the target configurations that are to be tested. Actual rules that are applied should be checked through the use of UFW status output.

 Understanding Firewall Concepts

 What is a Firewall?

A firewall is a network security system that filters and regulates network traffic based on the rules it has been programmed with.

 Inbound Rules

Inbound rules are used to control inbound network traffic.

 Outbound Rules

Outbound rules determine network traffic to be sent from a system.

 Stateful Firewall

A stateful firewall maintains a list of current network connections, and applies the state information to make decisions about the flow of network traffic.

 Stateless Firewall

A stateless firewall is a firewall that looks at packets on a case-by-case basis and does not keep track of connections.

Why Block Port 23?

Telnet is a port that is used to send information that is not encrypted, or port 23. Unnecessary Telnet access can be blocked, thus lowering security risks.

 What is NAT?

Network Address Translation (NAT) is a technique that changes the IP address information in the network packets, usually to enable multiple devices on a private network to use the same public IP address.

 Security Recommendations

From this task I was able to gain an understanding of the importance of basic firewall security.

2. Block out unwanted incoming connections.
2. Only permit necessary services on the network.
3. Turn off unused ports/services.
4. Don't use insecure protocols like Telnet.
5. Regularly review firewall configurations.
6. Track down unusual network connections.
Securely access remote computers, e.g. using SSH.
8. Practice the "rule of the least privilege.

Key Concepts Learned

In this task, I acquired knowledge of:

- Firewall Configuration
- UFW (Uncomplicated Firewall)
- Network Traffic Filtering
Inbound Rules and Outbound Rules.
- TCP Ports
- SSH
- Telnet
Stateful and Stateless Firewalls.
- Network Address Translation
- Basic Network Security

Learning Outcomes

I understand how firewalls manage network traffic and how they can make sure that systems aren't connected to without permission.

Learned how to configure UFW rules, block unnecessary ports, enable necessary services and check firewall configuration.

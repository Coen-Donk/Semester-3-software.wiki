# Introduction 

The objective of this research report is to examine the common types of DoS attacks and the strategies that can be used to protect from these attacks. The report will utilize the Development Oriented Triangulation (DOT) framework, which emphasizes the use of multiple data sources to increase the validity and reliability of research findings. The DOT framework involves the use of three types of data sources: primary data, secondary data, and feedback from stakeholders.

# Research Questions & Research approach

### Main research question: 

What are the common types of DoS attacks and how can you protect yourself from them

### sub questions

1. What are the most common types of DoS attacks, and how do they work?
2. What are the potential consequences of a successful DoS attack?
3. What are some practices for protecting against DoS attacks?
4. How can you prepare for the possibility of a DoS attack, such as by creating an incident response plan and conducting regular security audits?
5. What are some emerging trends in DoS attacks, and how are attackers adapting their tactics to bypass existing defenses?
***
the questions below were answered and structured based on the Development Oriented Triangulation Framework. This method aims to help structure the topics in research and communicate about.

## 1. What are the most common types of DoS attacks and how do they work?

DoS (Denial-of-Service) attacks aim to disrupt the normal functioning of a system or network by overwhelming it with traffic, rendering it unable to serve legitimate requests. The most common types of DoS attacks include:

- Volumetric Attacks: Volumetric attacks target the network bandwidth of a system or network. They are achieved by sending a large amount of traffic to the target system, overwhelming its capacity to handle incoming requests. Examples of volumetric attacks include UDP floods, ICMP floods, and amplification attacks.[<sup>1</sup>](https://www.educba.com/types-of-dos-attacks/) [<sup>2</sup>](https://www.esecurityplanet.com/networks/types-of-ddos-attacks/) [<sup>3</sup>](https://easydmarc.com/blog/12-common-types-of-ddos-attacks-explained/)

- Application Layer Attacks: Application layer attacks target the application layer of a system or network, rather than its network bandwidth. They exploit vulnerabilities in web applications or services to consume resources and disrupt normal functioning. Examples of application layer attacks include HTTP floods, Slowloris attacks, and HTTP POST floods. [<sup>1</sup>](https://www.educba.com/types-of-dos-attacks/) [<sup>2</sup>](https://www.esecurityplanet.com/networks/types-of-ddos-attacks/) [<sup>3</sup>](https://easydmarc.com/blog/12-common-types-of-ddos-attacks-explained/)

- Protocol Attacks: Protocol attacks target the underlying network protocols of a system or network, exploiting weaknesses in the way that these protocols handle requests. Examples of protocol attacks include SYN floods and DNS amplification attacks. [<sup>1</sup>](https://www.educba.com/types-of-dos-attacks/) [<sup>2</sup>](https://www.esecurityplanet.com/networks/types-of-ddos-attacks/)

- Distributed Denial-of-Service (DDoS) Attacks: DDoS attacks are a more sophisticated form of DoS attack that involve multiple attackers or compromised systems attacking a single target simultaneously. DDoS attacks are often carried out using botnets, which are networks of compromised computers that can be controlled remotely.

To carry out a DoS attack, an attacker typically uses a range of techniques to flood the target system or network with traffic, such as sending a large number of requests from multiple sources or using spoofed IP addresses to make it difficult to trace the origin of the attack. The aim of the attacker is to consume the resources of the target system or network, rendering it unable to serve legitimate requests. [<sup>1</sup>](https://www.educba.com/types-of-dos-attacks/) [<sup>2</sup>](https://www.esecurityplanet.com/networks/types-of-ddos-attacks/) [<sup>3</sup>](https://easydmarc.com/blog/12-common-types-of-ddos-attacks-explained/)

## 2. What are the potential consequences of a successful DoS attack?

A successful DoS (Denial-of-Service) attack can have several potential consequences, including:

- Website Downtime: The primary goal of a DoS attack is to overwhelm a website's server with traffic, rendering it unavailable to legitimate users. This results in website downtime, which can last from a few minutes to several hours or days.

- Lost Revenue: Downtime caused by a DoS attack can result in lost revenue, especially for e-commerce websites that rely on their online presence to generate sales. If the website is down for an extended period, customers may take their business elsewhere.

- Damaged Reputation: A successful DoS attack can damage a website's reputation by making it appear unreliable and untrustworthy. This can result in a loss of customers and negative publicity.

## 3. What are some practices for protecting against DoS attacks?

There are several best practices to protect against DoS attacks:

Implement Firewall and Load Balancers: Firewalls and load balancers can help protect against DoS attacks by filtering incoming traffic and distributing it across multiple servers.

Monitor Network Traffic: Monitoring network traffic can help identify abnormal traffic patterns that may indicate a DoS attack. you should use tools such as intrusion detection systems (IDS) and intrusion prevention systems (IPS) to monitor network traffic.

Use Content Delivery Networks (CDNs): A CDN is a network of servers that helps distribute content across the internet. By using a CDN, you can distribute the load of incoming traffic across multiple servers, making it more difficult for a DoS attack to overwhelm a single server.

Implement Rate Limiting: Rate limiting can help prevent a DoS attack by limiting the amount of traffic that can be sent to a server. This can help prevent a server from becoming overwhelmed by a sudden surge in traffic.

Conduct Penetration Testing: Penetration testing can help identify vulnerabilities in your systems that may be exploited by a DoS attack. This can help you proactively address potential vulnerabilities before an attack occurs.

Have an Incident Response Plan: Having an incident response plan in place can help minimize the impact of a DoS attack if one occurs. The plan should include steps for detecting and mitigating the attack, as well as communicating with customers and stakeholders.

By following these best practices, the risk of falling victim to a DoS attack can be reduced and the impact can be minimized if an attack does occur.
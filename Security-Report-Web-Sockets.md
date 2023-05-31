# Introduction 

The aim of this research report is to explore the prevalent types of DoS attacks and identify effective strategies for safeguarding against such attacks. The report adopts the Development Oriented Triangulation (DOT) framework, which emphasizes the utilization of diverse data sources to enhance the credibility and dependability of research findings. Within the DOT framework, this study incorporates three categories of data sources: primary data, secondary data, and feedback from relevant stakeholders.

Prior research has already been conducted to compare websockets with APIs. The present research report delves into the subject of DoS attacks, specifically examining their common types, while simultaneously providing insights into protecting oneself from these malicious attacks.

This report will include a summary of the findings and interpretation of the results. Additionally, the report will clearly establish the connection between the research question and my individual project, provide proper citation for all sources, and present a clear conclusion.
# Research Questions & Research approach

### Main research question: 

What are the common types of DoS attacks and how can you protect yourself from them?

### sub questions

1. What are the most common types of DoS attacks, and how do they work?
2. What are the potential consequences of a successful DoS attack?
3. What are some practices for protecting against DoS attacks?
4. How can you simulate a DoS attack on a local network or a test environment to understand its impact and test your defense mechanisms?
5. Conclusion

To answer the questions I mentioned previously, I used a literature study approach, which is one of the methods in the Development Oriented Triangulation framework. This involved gathering information from various sources, including websites and published articles, to triangulate and validate my findings. By exploring multiple perspectives, I aimed to gain a comprehensive understanding of the topic.

***

## 1. What are the most common types of DoS attacks and how do they work?

DoS (Denial-of-Service) attacks aim to disrupt the normal functioning of a system or network by overwhelming it with traffic, rendering it unable to serve legitimate requests. The most common types of DoS attacks include:

- Volumetric Attacks: Volumetric attacks target the network bandwidth of a system or network. They are achieved by sending a large amount of traffic to the target system, overwhelming its capacity to handle incoming requests. Examples of volumetric attacks include UDP floods, ICMP floods, and amplification attacks.[<sup>1</sup>](https://www.educba.com/types-of-dos-attacks/) [<sup>2</sup>](https://www.esecurityplanet.com/networks/types-of-ddos-attacks/) [<sup>3</sup>](https://easydmarc.com/blog/12-common-types-of-ddos-attacks-explained/)

- Application Layer Attacks: Application layer attacks target the application layer of a system or network, rather than its network bandwidth. They exploit vulnerabilities in web applications or services to consume resources and disrupt normal functioning. Examples of application layer attacks include HTTP floods, Slowloris attacks, and HTTP POST floods. [<sup>1</sup>](https://www.educba.com/types-of-dos-attacks/) [<sup>2</sup>](https://www.esecurityplanet.com/networks/types-of-ddos-attacks/) [<sup>3</sup>](https://easydmarc.com/blog/12-common-types-of-ddos-attacks-explained/)

- Protocol Attacks: Protocol attacks target the underlying network protocols of a system or network, exploiting weaknesses in the way that these protocols handle requests. Examples of protocol attacks include SYN floods and DNS amplification attacks. [<sup>1</sup>](https://www.educba.com/types-of-dos-attacks/) [<sup>2</sup>](https://www.esecurityplanet.com/networks/types-of-ddos-attacks/)

- Distributed Denial-of-Service (DDoS) Attacks: DDoS attacks are a more sophisticated form of DoS attack that involve multiple attackers or compromised systems attacking a single target simultaneously. DDoS attacks are often carried out using botnets, which are networks of compromised computers that can be controlled remotely.

To carry out a DoS attack, an attacker typically uses a range of techniques to flood the target system or network with traffic, such as sending a large number of requests from multiple sources or using spoofed IP addresses to make it difficult to trace the origin of the attack. The aim of the attacker is to consume the resources of the target system or network, rendering it unable to serve legitimate requests. [<sup>1</sup>](https://www.educba.com/types-of-dos-attacks/) [<sup>2</sup>](https://www.esecurityplanet.com/networks/types-of-ddos-attacks/) [<sup>3</sup>](https://easydmarc.com/blog/12-common-types-of-ddos-attacks-explained/)

***

## 2. What are the potential consequences of a successful DoS attack?

A successful DoS (Denial-of-Service) attack can have several potential consequences, including:

- Website Downtime: The primary goal of a DoS attack is to overwhelm a website's server with traffic, rendering it unavailable to legitimate users. This results in website downtime, which can last from a few minutes to several hours or days. [<sup>4</sup>](https://www.geeksforgeeks.org/types-of-dos-attacks/) 

- Lost Revenue: Downtime caused by a DoS attack can result in lost revenue, especially for e-commerce websites that rely on their online presence to generate sales. If the website is down for an extended period, customers may take their business elsewhere. [<sup>4</sup>](https://www.geeksforgeeks.org/types-of-dos-attacks/) 

- Damaged Reputation: A successful DoS attack can damage a website's reputation by making it appear unreliable and untrustworthy. This can result in a loss of customers and negative publicity. [<sup>4</sup>](https://www.geeksforgeeks.org/types-of-dos-attacks/) 

***

## 3. What are some practices for protecting against DoS attacks?

There are several best practices to protect against DoS attacks:

Implement Firewall and Load Balancers: Firewalls and load balancers can help protect against DoS attacks by filtering incoming traffic and distributing it across multiple servers. [<sup>5</sup>](https://www.byos.io/blog/denial-of-service-attack-prevention)

Monitor Network Traffic: Monitoring network traffic can help identify abnormal traffic patterns that may indicate a DoS attack. you should use tools such as intrusion detection systems (IDS) and intrusion prevention systems (IPS) to monitor network traffic.

Use Content Delivery Networks (CDNs): A CDN is a network of servers that helps distribute content across the internet. By using a CDN, you can distribute the load of incoming traffic across multiple servers, making it more difficult for a DoS attack to overwhelm a single server. [<sup>5</sup>](https://www.byos.io/blog/denial-of-service-attack-prevention)

Implement Rate Limiting: Rate limiting can help prevent a DoS attack by limiting the amount of traffic that can be sent to a server. This can help prevent a server from becoming overwhelmed by a sudden surge in traffic. [<sup>5</sup>](https://www.byos.io/blog/denial-of-service-attack-prevention)

## 4. How can you simulate a DoS attack on a local network or a test environment to understand its impact and test your defense mechanisms?

🚧[Might require experimentation, is still a work in progress]🚧 

***

## 5. Conclusion

In conclusion, this research report aimed to answer the main research question: What are the common types of DoS attacks and how can you protect yourself from them? By investigating the sub-questions and utilizing a literature study approach within the Development Oriented Triangulation framework, a comprehensive understanding of the topic was achieved.

The research findings identified various common types of DoS attacks, including volumetric attacks, application layer attacks, protocol attacks, and distributed denial-of-service (DDoS) attacks. These attacks exploit vulnerabilities in network bandwidth, web applications, services, and underlying protocols, aiming to overwhelm the target system or network with traffic. Techniques such as flooding the target with a high volume of requests, using spoofed IP addresses, and leveraging botnets are commonly employed.

The potential consequences of a successful DoS attack were highlighted, including website downtime, lost revenue, and damaged reputation. These consequences can have severe financial and reputational impacts on organizations, particularly those reliant on online operations.

To protect against DoS attacks, several best practices were recommended. Implementing firewalls and load balancers, monitoring network traffic using intrusion detection and prevention systems, employing content delivery networks (CDNs), and implementing rate limiting mechanisms were identified as effective defense strategies.

By understanding the common types of DoS attacks and implementing appropriate defense strategies, individuals and organizations can enhance their resilience against these disruptive and potentially damaging cyber threats. Continued research, awareness, and proactive security measures are essential in the ongoing battle against DoS attacks.

***

# References:

[1] Priya Pedamkar (Unknown date), types of DoS attacks, retrieved on 16 may 2023 from https://www.educba.com/types-of-dos-attacks/

[2] Chad Kime December 19 2022, Complete guide to the Types of DDoS attacks, Retrieved 16 may 2023 from https://www.esecurityplanet.com/networks/types-of-ddos-attacks/

[3] Unknown Autor, august 23, 2022, 12 Common types of DDoS attacks Explained, Retrieved 16 may 2023 from https://easydmarc.com/blog/12-common-types-of-ddos-attacks-explained/

[4] Supriya Saxena, (Unknown data), types of DoS attacks, retrieved on 16 may 2023 from https://www.geeksforgeeks.org/types-of-dos-attacks/

[5] BYOS (unknown data). Denial-of-service (DoS) Attack Prevention: The Definitive Guide, retrieved on 16 may 2023 from https://www.byos.io/blog/denial-of-service-attack-prevention



***

# Research plan Security Report

Due to time constraints I am unable to properly delve into the practical side of this research. Howver as I do want to show that I understand the triangulation that is used with the DOT framework, you can find a research plan below. This research plan shows how I _would_ have done my entire research to triangulate the results and form a concrete conclusion. 

1. Literature Study:

- Conduct an extensive literature study to gather information on web sockets, their functioning, and DoS attacks.
- Explore a wide range of articles, online resources, and expert opinions to gain insights into the topic.
- Identify key concepts, theories, and best practices related to web sockets and DoS attacks.

2. Security Test and A/B testing (Lab Method):

- Set up a controlled test environment to conduct a security test on a WebSocket application.
- Develop a WebSocket application and configure it for testing.
- Design and implement various scenarios to evaluate the security of the WebSocket implementation.
- Begin by testing an unsecured WebSocket and progress to applying different techniques and security measures as mentioned in the report.
- Perform A/B testing to compare the results between the unsecured WebSocket and the secured WebSocket.

3. Data Analysis:

- Collect and analyze data from the lab testing.
- Measure and compare the performance, security, and resilience of the unsecured WebSocket and the secured WebSocket.
- Evaluate the effectiveness of the applied techniques and security measures in mitigating DoS attacks on WebSocket applications.
- Use appropriate statistical analysis, visualization, and data interpretation techniques to draw meaningful insights.

4. Conclusion:

- Combine the findings from the literature study and the security test to draw a comprehensive conclusion.
- Assess the strengths and limitations of the applied techniques and security measures.
- Discuss the implications of the results in the context of safeguarding against DoS attacks on WebSocket applications.
- Identify potential areas for further improvement and suggest recommendations for enhancing security measures.

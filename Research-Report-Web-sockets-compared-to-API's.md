# introduction

Real-time data transfer is a critical aspect of modern web development. The ability to transmit and receive data in real-time is essential for a wide range of applications, from social media platforms to online gaming, financial trading, and more. Two popular methods for real-time data transfer are Web Sockets and APIs. However, it is unclear which method is more effective in terms of performance and usability.

The aim of this research report is to answer the question: "How do the performance and usability of Web Sockets and APIs compare in real-time data transfer scenarios?" 

This report will include the summary of the findings and interpation of the results.

***
# Research Questions & Research approach

### Main research question: 

How do the performance and usability of Web Sockets and APIs compare in real-time data transfer scenarios?

### sub questions:

1. What is a Web socket?
* How does it work?
* What are the advantages and disadvantages of using Web Sockets for data transfer?
* How does it compare to other communication protocols?

2. What is an API?
* How does it work?
* What are the advantages and disadvantages of using API for data transfer?
* How does it compare to other communication protocols?

3. What are some real-world applications of Web Sockets and API's?
* How are they used in different industries and contexts?

4. How can we measure the performance of Web Sockets and API's?
* What are relevent metrics for measuring performance?
* What are the limitations of performance testing?


***
the questions below were andwered and structured based on the Development Oriented Triangulation Framework. This method aims to help structure the topics in research and communicate about.

## 1. What is a Web Socket?
The following questions were answered with through Literature study (This technique is in the Library Strategy).
The approach is to gather information from different sources, websites and articles published about Web Sockets.

### How does it work? 
Web Sockets allow for real time communication between a client and server over a single persistent, bi-directional connection. This means that Web Sockets make only one connection between the client and the server which stays open until either the client or the server decides to close it, and allows for both the client and the server to both receive and send data at any time. In contrast to traditional HTTP requests, which are unidirectional meaning that the client sends a request and the server sends a response, but the server can't initiate communication with the client without a new request being made. This type of connection allos for continue data transfer between the client and the server.

The connection is established through a handshake process between the client and server.
- The client sends a HTTP request to the server with a special header indicating its intention to upgrade the connection to a Web Socket.
- The server responds with a HTTP response indicating whether the upgrade is accepted or not.
- if it is, the connection is upgraded and both client and server can send messages to each other.

Once the connection is established, messages can be send and received by both the client and the server. Messages can be in any format (e.g. text or binary data) and can be of any size. The protocool also supports fragmentation, allowing for messages to be split up into smaller chunks and sent seperate.
 
### What are the advantages and disadvantages of using Web Sockets for data transfer?


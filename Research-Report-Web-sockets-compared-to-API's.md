# introduction

Real-time data transfer is a critical aspect of modern web development. The ability to transmit and receive data in real-time is essential for a wide range of applications, from social media platforms to online gaming, financial trading, and more. In my individual project, I am currently working on a website that displays NEO data from the NASA API. In the future, I plan to add a 3D model of an asteroid to the web page to help users visualize it. Having previously worked with an API, I am interested in exploring new technologies for real-time data transfer. Two popular methods for real-time data transfer are Web Sockets and APIs. However, it is unclear which method is more effective in terms of performance and usability for real-time data transfer of NEO data from the NASA API.

Therefore, the head question of this research report is: "In the context of my project, how does the performance and usability of Web Sockets and APIs compare for real-time data transfer of NEO data from the NASA API?" The sub-questions for this research report will focus on exploring the technical aspects of Web Sockets and APIs, their advantages and disadvantages for data transfer, their real-world applications, and the relevant metrics for measuring their performance.

This report will include a summary of the findings and interpretation of the results. Additionally, the report will clearly establish the connection between the research question and my individual project, provide proper citation for all sources, and present a clear conclusion.

***
# Research Questions & Research approach

### Main research question: 

In the context of my project, how does the performance and usability of Web Sockets and APIs compare for real-time data transfer of NEO data from the NASA API?

### sub questions:

1. What is a Web socket? (Literature Study, Library)
* How does it work?
* What are the advantages and disadvantages of using Web Sockets for data transfer?
* How does it compare to other communication protocols? 

2. What is an API? (Literature Study, Library)
* How does it work?
* What are the advantages and disadvantages of using API for data transfer?
* How does it compare to other communication protocols?

3. What are some real-world applications of Web Sockets and API's? (Literature Study, Library)
* How are they used in different industries and contexts?

4. How can we measure the performance of Web Sockets and API's? (Literature Study, Library) 
* What are relevent metrics for measuring performance?
* What are the limitations of performance testing?

5. Results.

6. Conclusion. 

To answer the questions I mentioned previously, I used a literature study approach, which is one of the methods in the Development Oriented Triangulation framework. This involved gathering information from various sources, including websites and published articles, to triangulate and validate my findings. By exploring multiple perspectives, I aimed to gain a comprehensive understanding of the topic.


***
## 1. What is a Web Socket?

### How does it work? 
Web Sockets allow for real time communication between a client and server over a single persistent, bi-directional connection. 


This means that Web Sockets make only one connection between the client and the server which stays open until either the client or the server decides to close it, and allows for both the client and the server to both receive and send data at any time.[<sup>1</sup>](https://hackernoon.com/pros-and-cons-of-websocket-and-eventsource)
[<sup>2</sup>](https://www.rfwireless-world.com/Terminology/Advantages-and-Disadvantages-of-Websockets.html)
In contrast to traditional HTTP requests, which are unidirectional meaning that the client sends a request and the server sends a response, but the server can't initiate communication with the client without a new request being made.[<sup>1</sup>](https://hackernoon.com/pros-and-cons-of-websocket-and-eventsource) This type of connection allos for continue data transfer between the client and the server. [<sup>2</sup>](https://www.rfwireless-world.com/Terminology/Advantages-and-Disadvantages-of-Websockets.html)

The connection is established through a handshake process between the client and server.
- The client sends a HTTP request to the server with a special header indicating its intention to upgrade the connection to a Web Socket.
- The server responds with a HTTP response indicating whether the upgrade is accepted or not.
- if it is, the connection is upgraded and both client and server can send messages to each other.[<sup>1</sup>](https://hackernoon.com/pros-and-cons-of-websocket-and-eventsource)

Once the connection is established, messages can be send and received by both the client and the server. Messages can be in any format (e.g. text or binary data) and can be of any size. The protocool also supports fragmentation, allowing for messages to be split up into smaller chunks and sent seperately. [<sup>2</sup>](https://www.rfwireless-world.com/Terminology/Advantages-and-Disadvantages-of-Websockets.html)
 
### What are the advantages and disadvantages of using Web Sockets for data transfer?

#### Advantages

- Low latency: Since the connection is kept open and only closed once the client specifically asks to, there's no need to establish a new connection for each request. [<sup>1</sup>](https://hackernoon.com/pros-and-cons-of-websocket-and-eventsource)[<sup>2</sup>](https://www.rfwireless-world.com/Terminology/Advantages-and-Disadvantages-of-Websockets.html)

- Bi-directional communication: As mentioned previously, data can be sent bi-directional, allowing data to be both sent and received in both directions, simultaneously. [<sup>1</sup>](https://hackernoon.com/pros-and-cons-of-websocket-and-eventsource)[<sup>2</sup>](https://www.rfwireless-world.com/Terminology/Advantages-and-Disadvantages-of-Websockets.html)

- reduced overhead with connections: since only one connection is made each time (at least until the connection is closed), all information is stored and remains the entire session. e.g. DNS lookup, TCP connectoin setup and SSL negotiation. if each step is repeated continously, it means there's a lot of overhead and latency, Web sockets don't repeat the steps thanks to the persistent connection. 

- Real-time updates: Web sockets allow real time updates to be pushed to the client without the need for the client to make repeated requests to the server. Typically clients have to send repeated requests at regular intervals (such as every few seconds) to check for updates, even when there's no updates. 

- Faster Updates: Using websockets, one can send and receive data immediately faster than HTTP. Moreover they are faster than AJAX.

#### Disadvantages
 
- Compatibility: Web sockets may not be supported on older web browsers. [<sup>1</sup>](https://hackernoon.com/pros-and-cons-of-websocket-and-eventsource)

- Security: Web sockets introduces new security concerns such as cross-siste scripting (XSS) and denail of service (DoS) attacks. [<sup>1</sup>](https://hackernoon.com/pros-and-cons-of-websocket-and-eventsource)[<sup>2</sup>](https://www.rfwireless-world.com/Terminology/Advantages-and-Disadvantages-of-Websockets.html)

- Server overhead: The persistent connection has a down-side, since the connection is kept continiously it puts additional strain on the server which can impact performance.

- Complexity: Web sockets are more complex than traditional HTTP requests, requiring aditional knowledge and resources.[<sup>2</sup>](https://www.rfwireless-world.com/Terminology/Advantages-and-Disadvantages-of-Websockets.html) [<sup>3</sup>](https://stackoverflow.com/questions/6224771/disadvantages-of-websockets)

### How does it compare to other communication protocols?

🚧[Might require experimentation, is still a work in progress]🚧


***

## 2. What is an API?

### How does it work?

An API (Application Programming Interface) is a set of programming instructions and standards for accessing a web-based software application or web tool. APIs define how different software components should interact and communicate with each other, allowing them to exchange data and execute tasks.
API's typically provide a set of publicly accessible endpoints or URLs that can be accessed using HTTP requests.[<sup>3</sup>](https://en.wikipedia.org/wiki/API)

When an application wants to access an API, it usually first needs to obtain an access token or API key. The access token is used to authenticate the request and identify the user/application that is making the request.[<sup>3</sup>](https://en.wikipedia.org/wiki/API)


Once an access token or api key has been obtained, the application can make HTTP requests to the API's url using a set of instructions (e.g. REST or SOAP). these requests typically include a specific set of parameters such as the type of data to retrieve or the operations to perform.[<sup>3</sup>](https://en.wikipedia.org/wiki/API)


When an API receives a requst it processes the request according to the parameters provided and returns a response in a JSON or XML format. this response includes the requested data, along with any other types of data (e.g. error codes, timestamps).[<sup>3</sup>](https://en.wikipedia.org/wiki/API)


### What are the advantages and disadvantages of using Web Sockets for data transfer?

#### Advantages

- Standardization: API's provide a standardized interface for software applications to interact with each other, enabling them to exchange data in a consistent and predictable way.[<sup>4</sup>](https://www.ibm.com/topics/api)

- Flexibility: API's can be easily integrated to different software applications and services. [<sup>4</sup>](https://www.ibm.com/topics/api)

#### Disadvantages

- Complexity: API's can be complex to develop, implement and maintain, requiring knowledge and expertise in programming.

- API's introduce new security concerns if they are not properly secured and authenticated, potentially exposing sensitive data to uunauthorized users.

- Reliance on third-party providers: API's can be used eventhough they are hosted by a third-party, this means that any essues in performance, 
availability or functionality is outside of your control. 

- Versioning: API's need to be versioned properly to maintain both backward compatibility for existing applications and adding new features to new applications.


### How does it compare to other communication protocols?

🚧[Might require experimentation, is still a work in progress]🚧

***

## 3. What are some real-world applications of Web Sockets and API's?

### How are they used in different industries and contexts?

#### Web Sockets real-life applications 

1. Gaming: Web Sockets are used in online gaming to provide real-time updates and communication between players. [<sup>5</sup>](https://stackoverflow.blog/2019/12/18/websockets-for-fun-and-profit/)
2. Finance: Web Sockets are used in finance as well for real-time updates of stock prices, currency rates etc.
3. Social media: Web Sockets are used in social media in for example messaging services, so that messages are sent in real-time. [<sup>5</sup>](https://stackoverflow.blog/2019/12/18/websockets-for-fun-and-profit/)

#### API real-life applications

1. Social media: Meta, Twitter, Instagram use REST APIs to allow developers to access their services and create new applications. [<sup>6</sup>](https://www.trio.dev/blog/api-examples)
2. NASA API: Nasa uses REST and Soap API's to provide data about different objects or subjects for developers to use.[<sup>7</sup>](https://api.nasa.gov/)
3. Financial services: API's are often used in the financial industry to access and manage customer data, process transactions, etc.[<sup>6</sup>](https://www.trio.dev/blog/api-examples)
4. WebShops: API's are often used in webshops to provide product information, manage orders, process payments etc.[<sup>6</sup>](https://www.trio.dev/blog/api-examples)

## 4. How can we measure the performance of Web Sockets and API's?

#### What are relevent metrics for measuring performance?

An important thing to once again mention, Web Sockets and API's are both different communication protocols that are used in different situations. 
Therefor it's better to use the data from these tests to differentiate between different types of Web Sockets or API's. Nonetheless the following metrics are things that are useful to measure to measure the performance of both Web Sockets and APIs:

1. Latency: The time it takes for a request to be sent and received.
2. Throughput: amount of data that can be transmitted over the Web Socket or API in a given amount of time.
3. Response time: The time it takes for the Web Socket or API to respond to a request.
4. Security: The level of security provided by the Web Socket or API, including the use of encryption and authentication mechanisms. 
5. Scalability: The ability of the Web Socket or API to handle increased traffic and load, and to scale up or down as needed. 

### What are the limitations of performance testing?

There are several limitations to the performance testing, with a major one being the Scalability. It's difficult to simulate a large number of users and request in a test environment, all at the same time. Other limitations include 

- Test data 
- Network Latency
- Real-world Variability


## 6. Conclusion

Based on the research conducted, in the context of the project, Web Sockets have been found to be the preferred choice for real-time data transfer of NEO data from the NASA API. This is because Web Sockets offer low latency, bi-directional communication, reduced overhead with connections, and consistent real-time updates, which are necessary for displaying the 3D model of an asteroid on the website. While APIs have a wider range of applications and are easier to implement, they lack the real-time capabilities of Web Sockets. However, it is important to consider the compatibility of Web Sockets with older web browsers and the potential security concerns such as cross-site scripting (XSS) and denial of service (DoS) attacks.

In conclusion, for this project, the choice between Web Sockets and APIs is clear: Web Sockets are the superior choice for real-time data transfer of NEO data from the NASA API due to their performance and usability. Nonetheless, it is crucial to consider the limitations and potential security issues while implementing Web Sockets. Further research into security concerns with Web Sockets is necessary to ensure that they are used safely and securely. Furthermore, selecting relevant metrics for measuring the performance of these technologies is crucial for accurately evaluating their effectiveness. Overall, the research findings provide valuable insights for making informed decisions when selecting technologies for real-time data transfer.

# References:

Wikipedia 1 june 2022. WebSocket. Retrieved February 28 2023, from https://nl.wikipedia.org/wiki/WebSocket.

Pubnub (unknown date). What are Websockets?. Retrieved march 1 2023, from https://www.pubnub.com/guides/what-are-websockets-and-when-should-you-use-them/.

[1] Michael Pautov 15 October 2021. Pros and Cons of WebSockets and EventSource, Retrieved February 28 2023, from https://hackernoon.com/pros-and-cons-of-websocket-and-eventsource.

[2] Retrieved 21 april 2023, from https://www.rfwireless-world.com/Terminology/Advantages-and-Disadvantages-of-Websockets.html

Wikipedia 19 june 2021. Duplex (telecommunications). Retrieved February 28 2023, from https://en.wikipedia.org/wiki/Duplex_(telecommunications).

[3] Wikipedia 28 february 2023. API. Retrieved march 1 2023, from https://en.wikipedia.org/wiki/API.

[4] Retrieved 21 april 2023, from https://www.ibm.com/topics/api

[5] Max Pekarsky december 18 2019. Retrieved 21 april 2023 from, https://stackoverflow.blog/2019/12/18/websockets-for-fun-and-profit/.

[6] Cordenne Brewster (unknown data). Retrieved 21 april 2023, from https://www.trio.dev/blog/api-examples.

[7] Retrieved 21 april 2023, from https://api.nasa.gov/.

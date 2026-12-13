# Welcome to My System Design Repository!

Welcome to my System Design learning repository!

In this repository, I document and organize the system design concepts and topics that I learn from various free and open learning resources.

My goal is to understand how real-world software systems work, how they are designed, and how different components work together to build reliable, scalable, and maintainable applications.

I mainly document the concepts that I find useful in my day-to-day development. Whenever I need to understand something new or explore a topic beyond what I have already covered, I research it using different learning resources and add my notes here.

### Learning Resources

The following resources have helped me a lot throughout my learning journey. You can explore them to gain a deeper understanding of system design concepts.

I also continue to use these resources whenever I need to explore a topic in more depth.

**Learning is a continuous process. This repository will grow as I learn, practice, and gain more experience.**

Thanks for visiting!

![Project Screenshot](./assets/aa.png)

## What is System Design?

System Design is the process of planning the architecture of a software system based on its functional and non-functional requirements. It defines how components are structured, communicate, and work together to achieve the required functionality.

- Defines system components, data flow, and interactions between services.
- Helps design the system for scalability, maintainability, reliability, and performance.

## Types of System Design

System Design is commonly divided into two complementary levels: High-Level Design (HLD) and Low-Level Design (LLD).
![Project Screenshot](./assets/a.webp)

### Why is System Design important?

applications must be able to handle millions of users at time, process huge amounts of data in real time, and remain available 24/7. From social media platforms to financial systems, the demand for scalable, reliable, and efficient software has never been higher. This is where System Design comes in and provides the blueprint for building robust systems that meet these challenges head-on.

Without a well-designed system architecture, applications frequently fail, experience poor performance results high maintenance costs. The following points highlight the critical need for a robust system design architecture.

- To Build Scalable Systems
- To Ensure Reliability
- To Optimize Performance
- To Reduce Costs
- To Prepare for the Unexpected
- To Collaborate Effectively
- To Future-Proof Systems

## Difference between System Design and System Architecture

When it comes to software development and engineering there can be some confusion, between the two terms "System Design" and "System Architecture." Although they are related they actually refer to stages and responsibilities in creating scalable and efficient systems. It is important to grasp the differences, between System Design and System Architecture in order to effectively develop software.
![Difference between System Design and System Architecture](./assets/b.webp)

## Vertical and Horizontal Scaling

Scaling is the process of increasing a system's capacity to handle growing workloads. Horizontal and vertical scaling are two common methods of expanding system resources.

- Scaling can be performed manually or automatically based on demand.
- The choice of scaling method depends on workload, architecture and resource requirements.

# Vertical Scaling

Vertical scaling, also known as scaling up, involves increasing the resources of an existing machine, such as CPU, RAM or storage, without adding more machines.
![Vertical Scaling](./assets/c.webp)

- Advantages:
  - Requires minimal changes to application architecture.
  - Avoids communication overhead between multiple nodes.
- Limitations:
  - Hardware upgrades may require downtime.
  - Increasing resources may not resolve application-level bottlenecks.

# Horizontal Scaling

Horizontal scaling, also known as scaling out, involves adding more machines or application instances to distribute workloads. A load balancer is commonly used to distribute incoming requests across instances.
![Horizontal Scaling](./assets/d.webp)

- Advantages:
  - Supports dynamic resource allocation through auto-scaling.
  - Allows rolling maintenance without necessarily interrupting services when redundancy is configured.
- Limitations:
  - Makes data synchronization and consistency more challenging when data is distributed.
  - Introduces additional network communication overhead.

## What are the components of System Design?

System Design involves looking at the system's requirements, determining its assumptions and limitations, and defining its high-level structure and components. The primary elements of system design, including databases, load balancers, and messaging systems, will be discussed.
![image](./assets/e.png)

# 1. Load Balancer

Incoming requests or workloads are divided across several distinct resources or servers using a load balancer, a component of system design. When a system has many servers and has to divide requests evenly among them, or when a system receives a large number of requests and wants to split them up across multiple servers to prevent overloading any one of them, this can be useful.

- Some common types of load balancers include:
  - Layer 4 load balancers: It functions at the OSI model's Transport layer, allocating requests according to their TCP/UDP port numbers and source and destination IP addresses.
  - Layer 7 load balancers: Distributing requests according to their content, including the URL or HTTP method type, it functions at the OSI model's application layer.
  - Global load balancers are used in distributed systems to distribute requests among multiple servers located in different geographic regions.
  - Application load balancers are specialized load balancers that are designed to work with specific types of applications or protocols, such as HTTP or HTTPS.

# 2. Caching

A technique for temporarily storing frequently requested data that speeds up its retrieval when needed again called caching. The main database or data source is less burdened when caching is included in system architecture, which enhances performance and efficiency.

- Here’s how caching works and why it’s beneficial:
  - Quick Access: When data is cached, it’s stored in a faster, temporary storage (like memory) instead of being fetched repeatedly from a slower storage source. This makes retrieving information faster.
  - Reduces Database Load: The system can process more requests without experiencing any lag by keeping frequently used or popular data in the cache instead of constantly querying the main database.
  - Improves User Experience: Faster data access means faster response times for users, which improves the overall experience on websites or apps.

# 3. Content Delivery Network (CDN)

A Content Delivery Network (CDN) is a network of servers spread across different regions that enables faster delivery of content to users, such as webpages, movies, and photos. A CDN is utilized in most system designs to increase the speed and dependability of content delivery to consumers, particularly when they are dispersed across many geographical locations.

- How a CDN works?
  when a user requests content (like a video or an image), instead of retrieving it from the main server, the request is handled by a nearby CDN server, which has a cached copy of the content. This reduces the distance the data has to travel, making it load faster for the user.

# 4. API Gateways

An API Gateway is like a central doorway or "traffic controller" for requests coming into a system. In system design, it acts as a single entry point for clients (such as apps or websites) to access multiple backend services in an organized and secure way.

- Let's see how it works:
  Request Routing: A client submits a request to the API Gateway when it wants information or actions from several services. After forwarding the request to the appropriate services, the gateway compiles their answers and provides the client with a single, unified response.
  Simplifies Client Interaction: Without an API Gateway, clients might need to connect directly to each service individually, which can be complex. The API Gateway simplifies this by hiding the backend details from clients.
  Security and Monitoring: The gateway can handle security features like authentication (checking user identities) and authorization (checking what they’re allowed to do). It also helps monitor traffic, so you can track and log usage, spot issues, or prevent attacks.
  Load Management: In busy systems, the gateway can help balance and control the flow of requests to prevent overload, ensuring smoother performance.

# 5. Key-value stores

One kind of NoSQL database that is meant for storing data as a collection of key-value pairs is called a key-value store. Every piece of data is kept in a key-value store under a distinct key, and the data itself serves as the value. Since key-value stores allow for quick access to data by key, they are typically used to store data that is accessed frequently.

- Key-value stores come in a variety of forms, such as persistent key-value stores, which store data on disk or in a distributed file system for durability, and in-memory key-value stores, which store data in memory for quick access.
- Key-value stores are generally simpler to use and more scalable than other types of databases, such as RDBMS. However, they are not as well-suited for storing complex structured data that requires advanced querying capabilities.

# 6. Blob storage & Databases

Blob storage and database systems are two different types of storage systems that can be used to store and manage data.

Large volumes of unstructured data, including documents, photos, videos, and audio files, can be stored in blob storage, sometimes referred to as object storage. In general, blob storage systems are very scalable and capable of managing several requests at once. They are widely used to store frequently accessible material, such user-generated content or media files.

On the other hand, database systems are made to hold structured data that has been arranged in a particular manner. RDBMSs, NoSQL databases, and in-memory databases are among the several kinds of database systems. Database systems are typically used to store data that needs to be queried and accessed in a structured way, such as customer records or financial transactions.

# 7. Rate limiters

System design components known as rate limiters are used to restrict the rate at which a system or application responds to requests or carries out specific tasks. This can be helpful in a variety of situations, such as when a system has to guard against receiving too many requests or when a company want to stop a particular user or group of users from submitting excessive requests that can affect the system's performance.

- Some common types of rate limiters include:
  Request rate limiters are used to limit the number of requests that a system or application processes within a given time period.
  User rate limiters are used to limit the rate at which a specific user or group of users can make requests to a system or application.
  Token bucket rate limiters are used to limit the rate at which requests are processed by a system by allowing a certain number of requests to be processed in each time period, with any excess requests being held in a "bucket" until the next time period.

# 8. Monitoring System

A monitoring system is a system design component that is used to collect, analyze, and report on various metrics and performance data related to a system or application. This can be useful in a number of different scenarios, such as when a system needs to track its own performance and availability, or when an organization needs to monitor the performance of its systems and applications to ensure that they are meeting their desired service levels.

- Some common types of monitoring systems include:
  Network monitoring systems, are used to monitor the performance of a network and its various components, such as routers, switches, and servers.
  System monitoring systems, are used to monitor the performance of a computer system and its various components, such as the CPU, memory, and disk usage.
  Application monitoring systems, are used to monitor the performance of specific applications or services, such as web servers or databases.

# 9. Distributes system messaging queue

A distributed system messaging queue is a system that enables the exchange of messages between different nodes in a distributed system. Messaging queues allow nodes to communicate asynchronously, decoupling the sender and receiver of a message and enabling each node to operate independently.

- There are several different types of messaging queues, including:
  Point-to-point queues: In this type of queue, messages are delivered to a specific recipient.
  Publish-subscribe queues: In this type of queue, messages are published to a topic and are delivered to all subscribers to that topic.
  Hybrid queues: Hybrid queues combine elements of both point-to-point and publish-subscribe queues, allowing messages to be delivered to specific recipients or to all subscribers to a topic.

# 10. Distributed unique id generator

A distributed unique ID generator is a system that generates unique identifiers (IDs) that can be used to identify objects or entities in a distributed system. These IDs are typically used to uniquely identify items in a database or to provide a stable identifier for a resource that is accessed over the network.

- There are several approaches to generating distributed unique IDs:
  Using a centralized service
  Using a distributed consensus algorithm
  Using timestamps

# 11. Distributes search

Distributed search refers to the practice of using multiple nodes or servers to index and search large datasets in a distributed system. Distributed search can be used to improve the performance and scalability of search operations, as it allows for parallel processing of search queries and the distribution of data across multiple nodes.

- There are several approaches to implementing distributed search, including:
  Using a distributed search engine: A distributed search engine is a search platform that is designed to scale horizontally across multiple nodes. These systems typically use a distributed index to store the data being searched, allowing for parallel processing of search queries.
  Using a database with search capabilities: Some databases, such as MongoDB and Cassandra, have built-in search capabilities that allow for the indexing and searching of data stored in the database.
  Using a cloud-based search service: Cloud-based search services, such as Amazon Elastic search Service and Google Cloud Search, can be used to implement distributed search in a distributed system. These services are typically highly scalable and fault-tolerant.

# 12. Distributed logging services

Distributed logging refers to the practice of collecting, storing, and analyzing log data from multiple sources in a distributed system. This can be useful for tracking the health and performance of a distributed system, as well as for debugging issues that may arise.

- There are several approaches to implementing distributed logging, including:
  Using a centralized logging service
  Using a distributed logging system
  Using a cloud-based logging service

# 13. Distributes task scheduler

A distributed task scheduler is a system that is responsible for scheduling and executing tasks in a distributed system. A task scheduler can be used to automate the execution of tasks at regular intervals, on a specific schedule, or in response to certain events.

- There are several approaches to implementing a distributed task scheduler, including:
  Using a standalone task scheduler: A standalone task scheduler is a separate system that is responsible for scheduling and executing tasks in a distributed system. This approach can be simple to implement and allows for flexibility in terms of the types of tasks that can be scheduled.
  Using a built-in task scheduler: Some distributed systems, such as container orchestration platforms or cloud-based serverless platforms, have built-in task schedulers that can be used to schedule tasks within the system.
  Using a cloud-based task scheduler: Cloud-based task schedulers, such as Amazon Simple Notification Service (SNS) or Google Cloud Scheduler, can be used to schedule tasks in a distributed system.

# Microservices

Microservices architecture is a software design approach in which an application is divided into small services, each responsible for a specific business function. These services communicate over a network to support the application's overall functionality.

- Each service can be developed, deployed, and scaled independently.
  Different services can use different technologies based on their requirements.
- Example: An e-commerce application may use separate services for product management, shopping carts, orders, and payments.

![image](./assets/f.webp)
![image](./assets/g.webp)

Real-World Applications
Microservices are commonly used in applications that require frequent updates, flexible scaling, and multiple business functions

- Banking Systems: Separate services manage accounts, transactions, payments, and fraud detection.
- E-commerce: Services handle product catalogs, shopping carts, orders, and payments.
- Ride-Hailing Apps: Services manage ride booking, driver matching, location tracking, and payments.
- OTT Platforms: Services handle user accounts, video streaming, subscriptions, and recommendations.

## Working of Microservices Architecture

In microservices architecture, a client request passes through the appropriate services to complete an operation.
![image](./assets/h.webp)

- The request flow works as follows:
  Client Request: A user sends a request from a web or mobile application.
  Request Routing: An API Gateway or another entry point forwards the request to the appropriate service.
  Service Processing: The receiving service processes the request and accesses its data when required.
  Service Communication: The service communicates with other services if additional operations are needed.
  Response: The result is returned to the client through the entry point.

## Components of Microservices Architecture

Microservices architecture uses several components and patterns to manage requests, communication, and data.

- Microservices: Individual services responsible for specific business functions, such as orders or payments.
- API Gateway: Routes client requests to the appropriate services and can handle common security concerns.
- Service Discovery: Helps services locate available instances of other services.
- Message Broker: Supports asynchronous communication between services using messages.
- Database per Service: Allows services to own their data and reduces direct data dependencies.

## Real-World Example of Microservices

Consider an e-commerce application where different services manage shopping operations, from browsing products to completing an order.
![image](./assets/i.webp)

- The main services involved in an e-commerce application include:
  - User Service: Manages customer accounts and authentication.
  - Catalog Service: Maintains product information, prices, and availability details.
  - Cart Service: Manages products added to the shopping cart.
  - Order Service: Creates orders and coordinates order processing.
  - Payment Service: Processes payments and returns transaction results.
  - Notification Service: Sends order confirmations and status updates.

# Message Queues - System Design

Message queues enable asynchronous communication between system components by temporarily storing messages between producers and consumers. They allow services to operate independently and process workloads at different rates.

- Improve scalability by allowing multiple consumers to process queued work.
  Help handle traffic spikes by buffering messages until consumers can process them.

- Example: In an e-commerce application, when a customer places an order, the Order Service can send a message to a queue. Other services can process payment, inventory updates, or notifications asynchronously without making the customer wait for every operation to finish.
  ![image](./assets/j.png)

# Databases in Designing Systems

Understanding databases is essential in system design because they are the foundation for managing and storing data efficiently. Having in-depth knowledge of database concepts allows designers to make informed decisions about how data will be stored, queried, and managed within the system. It ensures that the system can handle large volumes of data effectively, while also ensuring data integrity and security.

## SQL Vs NoSQL Databases in System Design

![image](./assets/k.png)

## SQL Database

SQL databases are relational databases that organize data into tables consisting of rows and columns. They use Structured Query Language (SQL) to store, retrieve, and manage data.

## NoSQL Database

NoSQL databases are non-relational databases that organize data using alternative data models. They are commonly classified into four types:

## Choosing Between SQL and NoSQL Databases

Database selection depends on the application's functional requirements, workload, and scalability needs.

- When to Choose SQL
  When the application requires complex queries, joins, and reporting.
  When data has well-defined relationships and integrity constraints.
  When multiple operations require reliable ACID transactions.
  When managing banking, order processing, or inventory management systems.
  When to Choose NoSQL

- When the application requires frequently evolving data structures.
  When non-relational data models better match application access patterns.
  When the workload requires distributed data storage or specialized read and write operations.
  When managing user sessions, product catalogs, or social networks.

A system can also use both database types. For example, an e-commerce platform can use PostgreSQL for order processing, MongoDB for product catalogs, and Redis for caching.

# Block, Object, and File Storage in System Design

Storage is a fundamental component of system design that determines how data is stored, accessed, and managed. The three primary types of storage are block, object, and file storage.

- Storage selection depends on the application workload and data access patterns.
- Each storage type offers different trade-offs in performance, scalability, and cost.
  ![image](./assets/l.webp)

## 1. Block Storage

Block storage divides data into fixed-size, individually addressable blocks.

- A file system or application manages these blocks to perform read and write operations.
- It is suitable for databases, virtual machines, and transactional workloads.
  ![image](./assets/m.webp)
  Example: A database running on a cloud virtual machine uses Amazon EBS to store database files and transaction logs.

## 2. Object Storage

Object storage stores data as independent objects, each containing actual data, metadata, and a unique identifier.

- Objects are typically accessed through APIs using a flat logical namespace.
- It is suitable for large volumes of unstructured data.
  ![image](./assets/n.webp)
  Example: A video-streaming platform uses Amazon S3 to store videos, thumbnails, and other media files.

## 3. File Storage

File storage organizes data into a hierarchical structure of files and directories.

- Files are accessed through directory paths.
- Network file systems allow multiple users and applications to access shared files.
  ![image](./assets/o.webp)

# Indexing in System Design

System design is a complicated system that involves developing efficient and scalable solutions to satisfy the demands of modern applications. One crucial thing of system design is indexing, a way used to optimize information retrieval operations. In this article, we will delve into the idea of indexing, its significance, numerous types, and best practices for implementing indexing in system layout.

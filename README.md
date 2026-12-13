
## What is System Design?
System Design is the process of planning the architecture of a software system based on its functional and non-functional requirements. It defines how components are structured, communicate, and work together to achieve the required functionality.

- Defines system components, data flow, and interactions between services.
- Helps design the system for scalability, maintainability, reliability, and performance.

## Types of System Design
System Design is commonly divided into two complementary levels: High-Level Design (HLD) and Low-Level Design (LLD).
![Project Screenshot](./assets/a.webp)


### Why is System Design important?

- Helps build systems that satisfy business requirements.
- Makes applications scalable and maintainable.
- Helps identify potential performance bottlenecks.
- Makes architectural changes easier to manage.
- Helps build reliable and efficient systems.

---

# 01. Internet Protocol (IP)

## What is an IP Address?

An IP (Internet Protocol) address is a numerical identifier assigned to a device or network interface to enable communication over an IP network.

It helps devices identify the destination of data and route information between networks.

## IP Versions

### IPv4

IPv4 (Internet Protocol Version 4) uses a 32-bit addressing system.

It is represented using four decimal numbers separated by dots.

- Address size: 32 bits
- Format: Dotted-decimal notation
- Available addresses: Approximately 4.3 billion

**Example:**
`102.22.192.181`

### IPv6

IPv6 (Internet Protocol Version 6) was developed to address the limitations of IPv4, particularly its limited address space.

It uses a 128-bit addressing system represented using hexadecimal numbers separated by colons.

- Address size: 128 bits
- Format: Hexadecimal notation
- Available addresses: Approximately 3.4 × 10³⁸

**Example:**
`2001:0db8:85a3:0000:0000:8a2e:0370:7334`

## Types of IP Addresses

### 1. Public IP

A public IP address is globally routable and allows communication over the public internet.

**Example:** An IP address assigned to a home router by an Internet Service Provider (ISP).

Multiple devices in a home network can share one public IPv4 address through Network Address Translation (NAT).

### 2. Private IP

A private IP address is used for communication within private networks, such as home, office, or organizational networks.

Private IPv4 addresses are not directly routable over the public internet.

**Example:** Your laptop might receive `192.168.1.10` from your home router.

### 3. Static IP

A static IP address is configured or reserved to remain unchanged over time.

It is useful when a device or server needs a predictable IP address.

**Common use cases:**
- Server hosting
- Remote access
- Network infrastructure

### 4. Dynamic IP

A dynamic IP address is assigned automatically, commonly through DHCP (Dynamic Host Configuration Protocol).

It can change over time when a device reconnects or its lease expires.

**Example:** Your laptop receives an IP address automatically when connecting to Wi-Fi.

---

## Key Takeaways

- IP stands for Internet Protocol.
- IP addresses enable device identification and network communication.
- IPv4 uses 32 bits, while IPv6 uses 128 bits.
- Public IP addresses are globally routable.
- Private IP addresses are used within private networks.
- Static addresses are intended to remain unchanged.
- Dynamic addresses are assigned automatically and may change.




# Domain Name System (DNS)

## What is DNS?

DNS (Domain Name System) is a distributed naming system that translates human-readable domain names into IP addresses.

Computers communicate using IP addresses, but humans find domain names easier to remember.

For example:

`google.com` → IP address of Google's server.

DNS works like the internet's phone book, helping browsers locate the servers associated with domain names.

## How DNS Works

When a user enters `example.com` into a browser, DNS resolution generally follows these steps:

1. **DNS Resolver:** The recursive resolver receives the DNS query.
2. **Root DNS Server:** Directs the resolver toward the appropriate Top-Level Domain (TLD) server.
3. **TLD DNS Server:** Directs the resolver toward the domain's authoritative nameserver.
4. **Authoritative DNS Server:** Provides the requested DNS record.
5. **DNS Resolver:** Returns the IP address to the browser and may cache the result.

The browser can then connect to the destination server.

## DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address. |
| AAAA | Maps a domain to an IPv6 address. |
| CNAME | Creates an alias for another domain name. |
| MX | Specifies mail servers for a domain. |
| NS | Identifies authoritative nameservers. |
| TXT | Stores text information, often used for domain verification and email security. |

## DNS Caching

DNS caching temporarily stores DNS lookup results to avoid repeating the entire resolution process.

**TTL (Time To Live):** Determines how long a DNS record can be cached.

Benefits:
- Reduces DNS lookup time.
- Reduces unnecessary DNS queries.
- Improves overall performance.

## Practical Example

When deploying a React frontend on Vercel and connecting a custom domain, DNS records help direct visitors to the correct hosting infrastructure.

## Key Takeaways

- DNS translates domain names into IP addresses.
- DNS uses a hierarchical structure.
- Recursive resolvers perform DNS resolution on behalf of clients.
- DNS records contain different types of information.
- DNS caching improves lookup performance.
- TTL controls how long cached DNS records remain valid.

## Learning Status

- [x] DNS (Domain Name System)

# Load Balancing

## What is Load Balancing?

Load balancing is the process of distributing incoming network traffic across multiple servers to prevent any single server from becoming overloaded.

It improves application performance, availability, and reliability.

## Why is Load Balancing Important?

Imagine an application running on a single server. If thousands of users access it simultaneously, the server may become overloaded.

Load balancing solves this problem by distributing incoming requests across multiple backend servers.

Benefits:

- Distributes traffic efficiently.
- Prevents individual servers from becoming overloaded.
- Improves application availability.
- Helps scale applications horizontally.
- Supports health checks and failure handling.

## How Load Balancing Works

1. A client sends a request.
2. The load balancer receives the request.
3. It selects a suitable healthy backend server.
4. The selected server processes the request.
5. The response is returned to the client.

## Load Balancing Algorithms

### 1. Round Robin

Distributes requests sequentially across available servers.

### 2. Weighted Round Robin

Distributes requests according to server capacity or assigned weights.

### 3. Least Connections

Sends new requests to the server with the fewest active connections.

### 4. IP Hash

Uses a client's IP address to determine which backend server receives the request.

## Types of Load Balancing

### Layer 4 Load Balancing

Operates at the transport layer using information such as IP addresses and TCP/UDP ports.

### Layer 7 Load Balancing

Operates at the application layer and can make routing decisions using HTTP information such as URLs, headers, and cookies.

### DNS Load Balancing

Uses DNS responses to direct clients toward different IP addresses.

Note: DNS-based distribution is different from a dedicated real-time load balancer. DNS caching and client behavior can affect traffic distribution.

## Health Checks

Load balancers can periodically check whether backend servers are healthy.

If a server becomes unhealthy, the load balancer can stop sending new requests to it.

## Practical Example

Suppose a restaurant ordering application has three backend servers:

- Server A
- Server B
- Server C

Instead of sending every request to Server A, the load balancer distributes requests across all three servers.

This reduces the workload on individual servers.

## Key Takeaways

- Load balancing distributes incoming traffic.
- It improves availability and performance.
- Different algorithms determine how requests are distributed.
- Layer 4 and Layer 7 load balancing operate at different network layers.
- Health checks help avoid unhealthy servers.
- A load balancer itself should be designed to avoid becoming a single point of failure.

## Learning Status

- [x] Load Balancing


# Clustering

## What is Clustering?

Clustering is the process of connecting multiple computers or servers (called nodes) so they work together as a coordinated system.

A cluster can improve performance, scalability, fault tolerance, and high availability.

## Why is Clustering Important?

Imagine an application running on one server. If that server fails, the entire application may become unavailable.

Clustering helps reduce this risk by allowing multiple nodes to participate in providing a service.

Benefits:

- Improves fault tolerance.
- Supports high availability.
- Allows workloads to be distributed.
- Provides scalability.
- Supports failover when a node fails.

## How Clustering Works

A cluster contains multiple interconnected nodes.

Each node performs a specific role or participates in providing the same service.

Cluster management mechanisms monitor node health and coordinate activities such as workload distribution and failover.

## Types of Clustering

### 1. Active-Active Cluster

Multiple nodes actively process requests or workloads simultaneously.

Benefits:
- Better resource utilization.
- Supports increased workloads.
- Can improve availability.

### 2. Active-Passive Cluster

One node actively handles workloads while another remains on standby.

If the active node fails, the standby node can take over.

Benefits:
- Supports failover.
- Helps maintain service availability.
- Provides a backup node.

## Important Clustering Concepts

### Node

An individual computer or server participating in a cluster.

### Failover

The process of transferring workloads to another available node when the current node fails.

### Fault Tolerance

The ability of a system to continue operating when some components fail.

### High Availability

The ability of a system to remain accessible with minimal downtime.

## Clustering vs Load Balancing

| Clustering | Load Balancing |
|---|---|
| Groups multiple nodes into a coordinated system. | Distributes incoming requests across servers. |
| Focuses on coordination, availability, and fault tolerance. | Focuses on traffic distribution. |
| May support failover. | May route traffic away from unhealthy servers. |

A cluster can use a load balancer, but clustering and load balancing are different concepts.

## Practical Example

Imagine a database cluster containing three database nodes.

If the primary database node becomes unavailable, another eligible node may take over depending on the cluster's configuration and replication mechanism.

This helps maintain database availability.

## Key Takeaways

- Clustering connects multiple nodes.
- Nodes work together as a coordinated system.
- Active-Active and Active-Passive are common cluster configurations.
- Failover helps recover from node failures.
- Clustering can improve availability and fault tolerance.
- Clustering is not the same as load balancing.

## Learning Status

- [x] Clustering


# Caching

## What is Caching?

Caching is a technique used to temporarily store frequently accessed data in faster storage so future requests can retrieve it more quickly.

Instead of repeatedly performing expensive operations, an application can retrieve previously stored results from a cache.

## Why is Caching Important?

Imagine an application where thousands of users request the same restaurant menu.

Without caching, every request might query the database.

Caching allows frequently requested menu data to be served from faster storage.

Benefits:

- Reduces database workload.
- Improves response time.
- Reduces repeated computation.
- Improves application performance.
- Can reduce infrastructure costs.

## How Caching Works

Caching generally follows two important scenarios:

### 1. Cache Hit

The requested data already exists in the cache.

The application retrieves it directly without accessing the primary data source.

### 2. Cache Miss

The requested data is not available in the cache.

The application retrieves it from the original data source and may store it in the cache for future requests.

## Cache Expiration

### TTL (Time To Live)

TTL determines how long cached data remains valid.

After expiration, the cached entry may be removed or treated as expired.

### Cache Invalidation

Cache invalidation is the process of removing or updating cached data when the original data changes.

It helps prevent applications from serving outdated information.

## Cache Eviction Strategies

When a cache reaches its storage limit, it may need to remove existing entries.

Common strategies include:

### LRU (Least Recently Used)

Removes the data that has not been accessed for the longest time.

### LFU (Least Frequently Used)

Removes the data that has been accessed the fewest times.

### FIFO (First In, First Out)

Removes the oldest cached entry first.

## Common Caching Strategies

### 1. Cache-Aside

The application checks the cache first.

If the data is missing, it retrieves the data from the database and then stores it in the cache.

### 2. Write-Through

When data is written, the application updates both the cache and the underlying data store as part of the write operation.

### 3. Write-Back

The application writes data to the cache first and updates the underlying data store later.

This can improve write performance, but introduces additional data-loss risks if the cache fails before data is persisted.

## Where is Caching Used?

- Browser caching.
- DNS caching.
- Operating system caching.
- Application-level caching.
- Database caching.
- Content Delivery Networks (CDNs).

## Practical Example

In a restaurant ordering application, menu information is frequently requested by customers.

Instead of querying the database every time:

1. The application checks Redis for menu data.
2. If the data exists, Redis returns it.
3. If the data is missing, the application queries the database.
4. The result is stored in Redis for future requests.

This reduces repeated database queries and improves response time.

## Key Takeaways

- Caching stores frequently accessed data in faster storage.
- Cache hits avoid expensive data retrieval.
- Cache misses require retrieving data from the original source.
- TTL controls cache expiration.
- Cache invalidation helps manage outdated data.
- LRU, LFU, and FIFO are common eviction strategies.
- Cache-aside, write-through, and write-back are common caching strategies.
- Redis is a popular in-memory data store used for caching.

## Learning Status

- [x] Caching
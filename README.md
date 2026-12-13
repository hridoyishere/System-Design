# System-Design
## What is System Design?

System Design is the process of defining the architecture, components, interfaces, and data of a system to satisfy specific requirements.

It involves making decisions about how different parts of a system work together, communicate, store data, and handle increasing workloads.

System Design covers everything from infrastructure to application architecture and database management.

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

## Learning Status

- [x] System Design Introduction
- [x] Internet Protocol (IP)

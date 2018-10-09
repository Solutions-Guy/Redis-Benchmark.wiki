**Background**

The biggest tech companies in the world are using NoSQL to support modern applications. It is a database solution that is recognized for ease of development, functionality and performance at scale.

Today, the most popular NoSQL solutions are:
1. Redis (Very popular amongst companies of all sizes, ie: Pinterest, Snapchat, Twitter, Instagram, Github, Hulu, Coinbase, 
Instacart, Slack, Hulu, etc)
2. MongoDB (Used by Google, Facebook, Expedia, GAP, Nokia, etc)
3. Apache Cassandra (Used by Appple, Chase, Verizon, Capital One, Samsung Mobile)
4. AWS Dynamo
5. MS Azure Cosmos DB

In the IT server industry, it is very important to not only validate compatibility of software on new hardware, 
but to optimize performance. Since Redis is such an important database solution for key services that billions of users rely on everyday, many data/service providers really appreciate Redis Benchmarks. In fact, VMware presents Redis Benchmarks every year in partnership with HPE.

This repository has been created to reveal exactly how my team setup Redis, so other companies can configure their servers in a similar manner to compare against our Redis benchmark.

**Hardware Configuration**

For the sake of simplicity, the Redis Benchmark was performed on one node. 
* 1x 2U 4 node system, 2029BT-HNR (1 node for Load Generation and 1 for the Redis Cluster)
* 2x Cascade Lake CPUs per node (24 cores, 2.3GHz)
* 24x 32GB DDR4 2933 MHz per node (768GB of RAM per node)
* 6x 2.5" NVMe/PCIe SSD Series per node

**Software Stack**

* ESXi 6.7
* RHEL 7.4
* Redis 4.0.11
* 6 VMs
* vCPU per VM: 8
* Memory per VM: 128GB of Memory

**Network Topology**

![](https://github.com/Solutions-Guy/NoSQL/blob/master/Redis%20Topology.png?raw=true)

Host 1:
* T = Threads, Redis Pipeline for Load Generating Clients
* TLB = Load Balancer, HAProxy for Creating Random Key Patterns

Host 2:
* M = Redis Cluster, Master Servers for the Database

**Hardware Configuration**

![](https://github.com/Solutions-Guy/NoSQL/blob/master/HW%20Overview%20v2.png?raw=true)

**See Part 2 for Server Configurations**
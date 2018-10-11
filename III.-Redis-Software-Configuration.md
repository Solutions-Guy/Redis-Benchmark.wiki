To make the deployment as simple as possible, we decided to use a very simply software stack to scale out Redis performance, since Redis can only access memory at the speed of a single core.

Below is the configuration we used to partition server memory across multiple Redis Clusters on different cores. This was achieved by using a load balancer to fragment the key space and distribute the load across the various instances. 

The TCP/HTTP Load Balancer we used was HAProxy. It has become the de-facto standard opensource load balancer and often deployed in cloud platforms to load balance high velocity requests of different sizes. Companies like Twitter actually use HAProxy and Redis to manage millions of Tweets a day. You can read more about their setup here: https://medium.com/@msudgh/build-a-redis-round-robin-balancing-cluster-using-haproxy-fbdf5ea16cd0.

**Software Stack**

* ESXi 6.7
* RHEL 7.4
* HAProxy 1.4.27
* Redis 4.0.11
* 6 VMs
* vCPU per VM: 8
* Memory per VM: 128GB of Memory

![](https://github.com/Solutions-Guy/NoSQL/blob/master/Pictures/Deployment%20Scenario.png?raw=true)

The diagram below illustrates the network topology for the two host nodes. 

Host 1:
* T = Threads, Redis Pipeline for Load Generating Clients
* TLB = Load Balancer, HAProxy for Creating Random Key Patterns

Host 2:
* M = Redis Cluster, Master Servers for the Database

**Network Topology**

![](https://github.com/Solutions-Guy/Redis-Benchmark/blob/master/Pictures/Redis/Redis%20Topology.png?raw=true)

Host 1 is only responsible for generating load to simulate a scenario where Keys and Values are randomly Set and Requested, which is the primary test we will be running against the Redis Server on Host 2. Below are screenshots on how we configured ESXi on Host 2. 

**ESXi Overview**

![](https://github.com/Solutions-Guy/Redis-Benchmark/blob/master/Pictures/ESXi/ESXi%20Overview.png?raw=true)

**ESXi Datastores**

![](https://github.com/Solutions-Guy/Redis-Benchmark/blob/master/Pictures/ESXi/ESXi%20Datastores.png?raw=true)

**ESXi Devices**

![](https://github.com/Solutions-Guy/Redis-Benchmark/blob/master/Pictures/ESXi/ESXi%20Devices.png?raw=true)

**ESXi Partition Type**

![](https://github.com/Solutions-Guy/Redis-Benchmark/blob/master/Pictures/ESXi/ESXi%20Partition%20Type.png?raw=true)

**ESXi Redis VM Details**

![](https://github.com/Solutions-Guy/NoSQL/blob/master/Pictures/ESXi/ESXi%20Redis%20VM%20Details.png?raw=true)

**ESXi VM List**

![](https://github.com/Solutions-Guy/NoSQL/blob/master/Pictures/ESXi/ESXi%20VM%20List.png?raw=true)

**ESXi Adapters**

It's important to note that iSCSI was disabled for the ESXi Adapters. To setup virtual connections for the database, vmhba1 through vmhba6 were configured for 6x NVMe drives installed on Host 2.

![](https://github.com/Solutions-Guy/NoSQL/blob/master/Pictures/ESXi/ESXi%20Adapters.png?raw=true)

**ESXi VM Network**

![](https://github.com/Solutions-Guy/NoSQL/blob/master/Pictures/ESXi/ESXi%20VM%20Network.png?raw=true)

**ESXi Network Settings**

![](https://github.com/Solutions-Guy/NoSQL/blob/master/Pictures/ESXi/ESXi%20Network%20Settings.png?raw=true)
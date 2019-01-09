**ToR Switch**

* 1x SSE-C3632S
  * 32 x 40Gbps Ethernet QSFP28 ports
  * 32 x 100Gbps Ethernet QSFP28 ports
  * 1 x 10Gbps Ethernet SFP+ ports
  * RJ-45 Gigabit Ethernet management port
  * RJ-45 serial console
  * Type A USB 2.0 port
* Cumulus License

**Compute Nodes**

A Load Generator was setup to randomly create data and requests. The node was also used as a load balancer to reduce bottlenecks and latency.
* 1x 2U 4 node system, 2029BZ-HNR (Node A: Load Generation)
  * 2x Cascade Lake CPUs per node (24 cores, 1.9GHz)
  * 24x 16GB DDR4 2933 MHz per node (384GB of RAM per node)
  * 1x 2.5" NVMe/PCIe SSD Series per node
  * SIOM 4-port 10GbE SFP+ (Only 2 ports were used for I/O)

For the sake of simplicity, the Redis Benchmark was performed on only one node. 
* 1x 2U 4 node system, 2029BZ-HNR (Node B: Redis Cluster)
  * 2x Cascade Lake CPUs per node (24 cores, 2.3GHz)
  * 24x 32GB DDR4 2933 MHz per node (768GB of RAM per node)
  * 6x 2.5" NVMe/PCIe SSD Series per node
  * SIOM 4-port 10GbE SFP+ (Only 2 ports were used for I/O)

Below is an illustration for how the hardware was configured with the switch.

![](https://github.com/Solutions-Guy/NoSQL/blob/master/Pictures/HW%20Overview%20v2.png?raw=true)
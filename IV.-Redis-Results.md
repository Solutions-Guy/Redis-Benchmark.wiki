With two 8th generation CPUs and support for up to 2933MHz DDR4 memory, we have been able to achieve ~4x more operations per second than the other published benchmarks with NVMe storage. We achieved 11.9 ops/sec with an average latency of 0.50 ms on one compute node and 10GbE fabric.

We compared our results to the latest benchmark results from Redis Labs, which can be found here: http://lp.redislabs.com/rs/915-NFD-128/images/WP-RedisLabs-Intel-NVMe-Benchmark-102-Web.pdf

Their hardware configuration is below:
* Intel(R) Xeon(R) CPU E5-2699 v4 @ 2.20GHz
* 2-sockets, 88 hardware threads, 44 cores (22 cores/socket)
* 128GB of memory (8GB DDR4 DIMMs at 2133 MHz)
* Four Intel® SSD DC P3700

Our test variables were setup very similarly. We only modified the amount of threads to suit our CPU, which has 2 more cores per socket. 

The variables we used for the testing were:
* 100 byte keys
* Random Key Patterns
* 27 Threads
* 30 client pipeline
* 50 clients
* 100000 requests each client

**Test 1**

| Type | Ops/Sec | Hits/sec | Misses/sec | MOVED/sec | ASK/sec | Latency | KB/sec |
| ---- | ------- | -------- | ---------- | --------- | ------- | ------- | ------ |
| Sets | 2386598.98 | --- | ---	| 0 | 0	| 195.34 | 344679.07 |
| Gets | 9546395.93 | 9546395.93 | 0 | 0 | 0 | 195.337 | 1332103.1 | 
| Waits | 0 | --- | --- | --- |	--- | 0	| --- |
| Totals | 11932994.91| 9546395.93 | 0 | 0 | 0 | 195.337 | 1676782.17 |

**Test 2**

| Type | Ops/Sec | Hits/sec | Misses/sec | MOVED/sec | ASK/sec | Latency | KB/sec |
| ---- | ------- | -------- | ---------- | --------- | ------- | ------- | ------ |
| Sets | 2379750.75 | --- | --- | 0 | 0	| 193.747 | 343690.04 |
| Gets | 9519003.01 | 9519003.01 | 0 | 0 | 0 | 193.743 | 1328280.69 |
| Waits | 0 | --- | --- | --- | --- | 0	| --- |
| Totals | 11898753.77 | 9519003.01 | 0	| 0 | 0	| 193.744 | 1671970.72 |

**Latency**

| Min | Max | Average (ms)| Samples |
| --- | --- | ----------- | ------- |
| 0 | 416 | 0.50 | 15323 |
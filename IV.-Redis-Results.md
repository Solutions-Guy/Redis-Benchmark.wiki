With two 8th generation CPUs and support for up to 2933MHz DDR4 memory, we have been able to achieve ~4x more operations per second than the other published benchmarks with NVMe storage. We achieved 11.9 million ops/sec with an average latency of 195.34 ms on one compute node and 10GbE fabric.

We compared our results to the latest benchmark results from Redis Labs, which can be found here: http://lp.redislabs.com/rs/915-NFD-128/images/WP-RedisLabs-Intel-NVMe-Benchmark-102-Web.pdf

Our test variables were setup very similarly. We only modified the amount of threads to suit our CPU, which has 2 more cores per socket. 

The variables we used for the testing were:
* Set-to-Get Ratio: 1:4 
* 100 byte keys
* Random Key Patterns
* 27 Threads
* 30 client pipeline
* 50 clients
* 100000 requests each client

**Test 1**

| Type | Ops/Sec | Hits/sec | Misses/sec | MOVED/sec | ASK/sec | Latency | KB/sec |
| ---- | ------- | -------- | ---------- | --------- | ------- | ------- | ------ |
| Sets | 2,386,598.98 | --- | --- | 0 | 0 | 195.34 | 344,679.07 |
| Gets | 9,546,395.93 | 9,546,395.93 | 0 | 0 | 0 | 195.337 | 1,332,103.1 | 
| Waits | 0 | --- | --- | --- |	--- | 0	| --- |
| Totals | 11,932,994.91| 9,546,395.93 | 0 | 0 | 0 | 195.337 | 1,676,782.17 |

**Test 2**

| Type | Ops/Sec | Hits/sec | Misses/sec | MOVED/sec | ASK/sec | Latency | KB/sec |
| ---- | ------- | -------- | ---------- | --------- | ------- | ------- | ------ |
| Sets | 2,379,750.75 | --- | --- | 0 | 0 | 193.747 | 343,690.04 |
| Gets | 9,519,003.01 | 9,519,003.01 | 0 | 0 | 0 | 193.743 | 1,328,280.69 |
| Waits | 0 | --- | --- | --- | --- | 0	| --- |
| Totals | 11,898,753.77 | 9,519,003.01 | 0 | 0 | 0 | 193.744 | 1,671,970.72 |

**Latency**

| Min | Max | Average (ms)| Samples |
| --- | --- | ----------- | ------- |
| 0 | 416 | 0.50 | 15323 |
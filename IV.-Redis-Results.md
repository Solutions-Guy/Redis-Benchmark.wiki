We were able to achieve 11.9 Million Operations per second with an average latency of 0.50 ms on one compute node and 10GbE fabric.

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
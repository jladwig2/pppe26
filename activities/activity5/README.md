The assignment was completed on a machine with the following configuration:
  - OS: Fedora Linux 45
  - CPU: Ryzen 9 9950X
  - Compiler: OpenCilk 3.0 (`clang version 19.1.7`, `/opt/opencilk/bin/clang++`)

- **1(b)**
  | | threads | time | peak memory |
  |---|---|---|---|
  | `serial` | 1 | 1.257 s | 18 MB |
  | `part1_omp` | `OMP_NUM_THREADS=2` | 0.657 s | 172 MB |
  | `part1_omp` | all cores | 0.147 s | 137 MB |
  | `part1_cilk` | `CILK_NWORKERS=2` | 0.585 s | 21 MB |
  | `part1_cilk` | all cores | 0.103 s | 319 MB |

  Terminal output:
  ```bash
  $ ./serial data
  ```
  files             836
  bytes             772.7 MB
  unique            632
  duplicate groups  150
  reclaimable       142.3 MB
  fingerprint       437b7949cd28415c5a1792b2b17ba838
  time              1.257 s
  peak memory       18 MB

  ```bash
  $ ./part1_omp data
  ```
  files             836
  bytes             772.7 MB
  unique            632
  duplicate groups  150
  reclaimable       142.3 MB
  fingerprint       437b7949cd28415c5a1792b2b17ba838
  time              0.657 s
  peak memory       172 MB

  files             836
  bytes             772.7 MB
  unique            632
  duplicate groups  150
  reclaimable       142.3 MB
  fingerprint       437b7949cd28415c5a1792b2b17ba838
  time              0.147 s
  peak memory       137 MB

  ```bash
  $ ./part1_cilk data
  ```
  files             836
  bytes             772.7 MB
  unique            632
  duplicate groups  150
  reclaimable       142.3 MB
  fingerprint       437b7949cd28415c5a1792b2b17ba838
  time              0.585 s
  peak memory       21 MB

  files             836
  bytes             772.7 MB
  unique            632
  duplicate groups  150
  reclaimable       142.3 MB
  fingerprint       437b7949cd28415c5a1792b2b17ba838
  time              0.103 s
  peak memory       319 MB

- **1(c)**
  The hazard is that there is no bound on how many files the producer can read,
  or how many active tasks it can spawn, relative to the number of consumers.
  Each file read allocates a heap `Item` and spawns a corresponding consume task.
  However, the "consuming" requires hashing, which is more computationally intensive
  than reading a file (takes longer). So, with a large number of files to read, the
  producer may reserve memory in the heap too quickly before the consumers complete
  their tasks, resulting in the associated heap-usage problems like OOM, high memory
  pressure, constant swapping, etc. You can see this in the table above, where all
  32 cores used 319 MB of memory at peak while serial used only 18 MB.

- **2(a)**
  | | consumers | buffer | time | peak memory |
  |---|---|---|---|---|
  | `part2_omp` | 1 | 16 | 1.278 s | 108 MB |
  | `part2_omp` | 4 | 16 | 0.325 s | 113 MB |
  | `part2_omp` | 1 | 1000 | 1.247 s | 747 MB |

  Terminal output:
  ```bash
  $ ./part2_omp -c 1 -b 16 data/d*
  ```
  files             836
  bytes             772.7 MB
  unique            632
  duplicate groups  150
  reclaimable       142.3 MB
  fingerprint       437b7949cd28415c5a1792b2b17ba838
  time              1.278 s
  peak memory       108 MB

  files             836
  bytes             772.7 MB
  unique            632
  duplicate groups  150
  reclaimable       142.3 MB
  fingerprint       437b7949cd28415c5a1792b2b17ba838
  time              0.325 s
  peak memory       113 MB

  files             836
  bytes             772.7 MB
  unique            632
  duplicate groups  150
  reclaimable       142.3 MB
  fingerprint       437b7949cd28415c5a1792b2b17ba838
  time              1.247 s
  peak memory       747 MB

- **2(b)**
  This avoids the hazard by introducing a way to block the producer. When b unread
  files are in the buffer waiting to be hashed, the producer cannot `put`, so it
  yields the thread and then later retries, instead of continuing to read more files
  and add more tasks before the consumers complete them. 

- **3(b)**
  | S \ threads | 1 | 2 | 4 | 8 |
  |---|---|---|---|---|
  | 1 | 6.52 | 5.92 | 5.40 | 4.68 |
  | 4 | 5.87 | 8.47 | 11.17 | 10.94 |
  | 8 | 6.08 | 8.75 | 14.29 | 17.13 |
  | 16 | 5.87 | 10.00 | 15.35 | 20.17 |
  | 32 | 5.91 | 9.85 | 17.89 | 25.82 |

  Terminal output:
  ```bash
  $ make bench
  ```
  RESULT_INDEX,1,1,4000000,0.6134,6.52,ok
  RESULT_INDEX,1,2,4000000,0.6754,5.92,ok
  RESULT_INDEX,1,4,4000000,0.7409,5.40,ok
  RESULT_INDEX,1,8,4000000,0.8538,4.68,ok
  RESULT_INDEX,4,1,4000000,0.6812,5.87,ok
  RESULT_INDEX,4,2,4000000,0.4720,8.47,ok
  RESULT_INDEX,4,4,4000000,0.3579,11.17,ok
  RESULT_INDEX,4,8,4000000,0.3658,10.94,ok
  RESULT_INDEX,8,1,4000000,0.6577,6.08,ok
  RESULT_INDEX,8,2,4000000,0.4571,8.75,ok
  RESULT_INDEX,8,4,4000000,0.2799,14.29,ok
  RESULT_INDEX,8,8,4000000,0.2335,17.13,ok
  RESULT_INDEX,16,1,4000000,0.6817,5.87,ok
  RESULT_INDEX,16,2,4000000,0.3999,10.00,ok
  RESULT_INDEX,16,4,4000000,0.2606,15.35,ok
  RESULT_INDEX,16,8,4000000,0.1983,20.17,ok
  RESULT_INDEX,32,1,4000000,0.6768,5.91,ok
  RESULT_INDEX,32,2,4000000,0.4060,9.85,ok
  RESULT_INDEX,32,4,4000000,0.2236,17.89,ok
  RESULT_INDEX,32,8,4000000,0.1549,25.82,ok

- **3(c)**
  We see in the table above that the insert rate decreases for S = 1 as the number
  of threads increases. This is because, with only one shard, we are effectively 
  working in the serial case, except with overhead to lock and unlock the shard.
  As we add more threads, we are adding more overhead in lock contention, without
  adding any beneficial parallelization, so we see the performance decrease. 

- **3(d)**
  Adding more shards will see improvement because each shard has its own lock and
  map, so the threads can spread uniformly across the shards and perform the work
  in parallel. We begin to see diminishing returns as the number of shards grows
  to a few times the number of threads because the threads do not experience any
  significant lock contention among the shards. Adding more shards at this point 
  does not improve performance because the threads already spend almost no time
  waiting on locks. The majority of their time is spent dealing with memory, so
  the memory bandwidth becomes the limiting factor.

- **3(e)**
  `#pragma omp critical` creates a global/scoped lock at compile time, not the 
  granular/dynamic runtime locks we are using here. So, the entire code block 
  would be locked by each thread that enters `insert` or `find`, preventing any
  other thread from using those functions, even when they are targeting completely
  different shards. In this case, increasing S would not provide any parallelism, 
  and we would essentially be working with the S = 1 case again. 

AI Use Disclosure: Gemini was used as an assistant in this assignment. I tasked it
with providing me hints about the code to implement, so that I could still reason
about the usage myself. I also had it assist with my conceptual understanding of
the goal for part 2.
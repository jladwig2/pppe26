- **(1a)** The assignment was completed on a machine with the following configuration:
  - OS: Fedora Linux 45 (KDE Plasma Desktop Edition) 7.3.6-300.fc45.x86_64
  - CPU: Ryzen 9 9950X, 16 homogeneous cores, 32 CPUs
  - Compiler: `clang version 23.1.6` (Fedora `23.1.6-1.fc45`, `/usr/bin/clang`)
  - OpenMP: LLVM `libomp 23.1.6` (`libomp-23.1.6-1.fc45.x86_64`, `-fopenmp`, `_OPENMP=202011` / OpenMP 5.1)

Terminal output: 

``` bash
$ lscpu
```
Architecture:                x86_64
  CPU op-mode(s):            32-bit, 64-bit
  Address sizes:             48 bits physical, 48 bits virtual
  Byte Order:                Little Endian
CPU(s):                      32
  On-line CPU(s) list:       0-31
Vendor ID:                   AuthenticAMD
  Model name:                AMD Ryzen 9 9950X 16-Core Processor
    CPU family:              26
    Model:                   68
    Thread(s) per core:      2
    Core(s) per socket:      16
    Socket(s):               1
    Stepping:                0
    Microcode version:       0xb404035
    Frequency boost:         enabled
    CPU(s) scaling MHz:      71%
    CPU max MHz:             5756.4521
    CPU min MHz:             624.1940
    BogoMIPS:                8599.98
    Flags:                   fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ht syscall nx mmxext fxsr_opt pdpe1gb rdtscp lm constant_tsc rep_good amd_lbr_v2 nopl x
                             topology nonstop_tsc cpuid extd_apicid aperfmperf rapl pni pclmulqdq monitor ssse3 fma cx16 sse4_1 sse4_2 movbe popcnt aes xsave avx f16c rdrand lahf_lm cmp_legacy svm extapic cr8_legac
                             y abm sse4a misalignsse 3dnowprefetch osvw ibs skinit wdt tce topoext perfctr_core perfctr_nb bpext perfctr_llc mwaitx cpuid_fault cpb cat_l3 cdp_l3 hw_pstate ssbd mba perfmon_v2 ibrs i
                             bpb stibp ibrs_enhanced vmmcall fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid cqm rdt_a avx512f avx512dq rdseed adx smap avx512ifma clflushopt clwb avx512cd sha_ni avx512bw avx51
                             2vl xsaveopt xsavec xgetbv1 xsaves cqm_llc cqm_occup_llc cqm_mbm_total cqm_mbm_local user_shstk avx_vnni avx512_bf16 clzero irperf xsaveerptr rdpru wbnoinvd cppc arat npt lbrv svm_lock 
                             nrip_save tsc_scale vmcb_clean flushbyasid decodeassists pausefilter pfthreshold avic v_vmsave_vmload vgif x2avic v_spec_ctrl vnmi avx512vbmi umip pku ospke avx512_vbmi2 gfni vaes vpclm
                             ulqdq avx512_vnni avx512_bitalg avx512_vpopcntdq rdpid bus_lock_detect movdiri movdir64b overflow_recov succor smca fsrm avx512_vp2intersect flush_l1d amd_lbr_pmc_freeze
Virtualization features:     
  Virtualization:            AMD-V
Caches (sum of all):         
  L1d:                       768 KiB (16 instances)
  L1i:                       512 KiB (16 instances)
  L2:                        16 MiB (16 instances)
  L3:                        64 MiB (2 instances)
NUMA:                        
  NUMA node(s):              1
  NUMA node0 CPU(s):         0-31
Vulnerabilities:             
  Gather data sampling:      Not affected
  Ghostwrite:                Not affected
  Indirect target selection: Not affected
  Itlb multihit:             Not affected
  L1tf:                      Not affected
  Mds:                       Not affected
  Meltdown:                  Not affected
  Mmio stale data:           Not affected
  Old microcode:             Not affected
  Reg file data sampling:    Not affected
  Retbleed:                  Not affected
  Spec rstack overflow:      Mitigation; IBPB on VMEXIT only
  Spec store bypass:         Mitigation; Speculative Store Bypass disabled via prctl
  Spectre v1:                Mitigation; usercopy/swapgs barriers and __user pointer sanitization
  Spectre v2:                Mitigation; Enhanced / Automatic IBRS; IBPB conditional; STIBP always-on; PBRSB-eIBRS Not affected; BHI Not affected
  Srbds:                     Not affected
  Tsa:                       Vulnerable: No microcode
  Tsx async abort:           Not affected
  Vmscape:                   Mitigation; IBPB on VMEXIT

```bash
$ lscpu -e
```
CPU NODE SOCKET CORE L1d:L1i:L2:L3 ONLINE    MAXMHZ   MINMHZ       MHZ
  0    0      0    0 0:0:0:0          yes 5756.4521 624.1940 2250.1011
  1    0      0    1 1:1:1:0          yes 5756.4521 624.1940  624.1940
  2    0      0    2 2:2:2:0          yes 5756.4521 624.1940  624.1940
  3    0      0    3 3:3:3:0          yes 5756.4521 624.1940 4402.4009
  4    0      0    4 4:4:4:0          yes 5756.4521 624.1940 4394.0151
  5    0      0    5 5:5:5:0          yes 5756.4521 624.1940 4396.9819
  6    0      0    6 6:6:6:0          yes 5756.4521 624.1940  624.1940
  7    0      0    7 7:7:7:0          yes 5756.4521 624.1940  624.1940
  8    0      0    8 8:8:8:1          yes 5756.4521 624.1940  624.1940
  9    0      0    9 9:9:9:1          yes 5756.4521 624.1940  624.1940
 10    0      0   10 10:10:10:1       yes 5756.4521 624.1940  624.1940
 11    0      0   11 11:11:11:1       yes 5756.4521 624.1940 4186.1621
 12    0      0   12 12:12:12:1       yes 5756.4521 624.1940  624.1940
 13    0      0   13 13:13:13:1       yes 5756.4521 624.1940  624.1940
 14    0      0   14 14:14:14:1       yes 5756.4521 624.1940 4366.4180
 15    0      0   15 15:15:15:1       yes 5756.4521 624.1940  624.1940
 16    0      0    0 0:0:0:0          yes 5756.4521 624.1940  624.1940
 17    0      0    1 1:1:1:0          yes 5756.4521 624.1940 3788.1609
 18    0      0    2 2:2:2:0          yes 5756.4521 624.1940  624.1940
 19    0      0    3 3:3:3:0          yes 5756.4521 624.1940  624.1940
 20    0      0    4 4:4:4:0          yes 5756.4521 624.1940  624.1940
 21    0      0    5 5:5:5:0          yes 5756.4521 624.1940  624.1940
 22    0      0    6 6:6:6:0          yes 5756.4521 624.1940 4402.8882
 23    0      0    7 7:7:7:0          yes 5756.4521 624.1940 3917.7949
 24    0      0    8 8:8:8:1          yes 5756.4521 624.1940 2599.4180
 25    0      0    9 9:9:9:1          yes 5756.4521 624.1940  624.1940
 26    0      0   10 10:10:10:1       yes 5756.4521 624.1940  624.1940
 27    0      0   11 11:11:11:1       yes 5756.4521 624.1940 4362.0190
 28    0      0   12 12:12:12:1       yes 5756.4521 624.1940 4367.1089
 29    0      0   13 13:13:13:1       yes 5756.4521 624.1940 2405.1841
 30    0      0   14 14:14:14:1       yes 5756.4521 624.1940  624.1940
 31    0      0   15 15:15:15:1       yes 5756.4521 624.1940  624.1940

  ALL RUNS COMPLETED WITH `MAX_THREADS=16` TO MATCH PHYSICAL CORE COUNT
  Blur results in blur.mine.\*, Hashtable results in hashtable.mine.\*

- **(1c)**
  We see serial fraction e is mostly rising, but slowing down in its rate of increase. It increases steadily from 0.2682 at 2 threads to 0.3891 at 8 threads, dips slightly at 9 threads (0.3711), and then climbs more gradually and plateaus around ~0.40 from 12 to 16 threads (0.4024 at 16 threads). Correspondingly, speedup flattens out early around 2.27×.

- **(1d)**
  For the lower numbers of threads, e rising indicates growing contention for a shared resource as threads run concurrently. However, as we see it plateau, there must be some limiting factor that causes the increases to cease. Since there is no serial code, it seems this would be related to the DRAM. We move 256 MB in total, which is much larger that our L3 cache, so we are streaming from DRAM at some point. It is likely that, around the start of the plateau, the cores saturate the shared memory bandwidth and e is primarily measuring that DRAM bandwidth contention.

- **(1e)**
  There is no clear jump in e. There is a small downward drop at 9 threads, but then 10 and beyond continue the upward growth. We know this processor has homogeneous cores, so this seems to align with the expected behavior from the hardware description.

- **(2b)**
  We see serial fraction e is falling sharply at low thread counts, but the rate of change is again decreasing. It drops from 0.7859 at 2 threads to 0.3939 at 3 threads, 0.2884 at 4 threads, and down to a minimum of 0.1123 at 10 threads. From 10 to 16 threads, e levels off and fluctuates slightly in the 0.11–0.16 range (0.1481 at 16 threads), while speedup plateaus around ~5.0×.

- **(2c)**
  There are two main reasons why we see a steep drop in e. The first is that, on 1 thread, we update a single table directly, while more than one thread introduces a new, parallel route step that has extra work to do in the form of OpenMP overhead. This is why we don't see a dramatic speedup going from 1 to 2 threads, but begin to see more dramatic changes going above 2 threads. The routing work is split among more cores. The second reason is that each core has 1 MiB of private L2. So, the full 4 MB table fits in L3, but will not fit in each core's private L2 at 2 threads. At 4 or more threads, each thread's partion of the table will fit in its private cache, so there is a speedup in memory access contributing to the overall speedup going from 1 to 4 threads. We see the same DRAM streaming limitation as we saw before when we go beyond ~10 threads, so the memory speedup is much more significant for lower thread counts, which helps explain the shape of the plot. 

- **(2d)**
  Same as before, there is no clear upward jump in e. The curve falls smoothly and levels out around 0.12–0.16. We see some small bumps at 8 threads 0.1709 and 13–14 threads 0.1455–0.1646, but these seem consistent with some assumed variance as they also change with each run. The overall shape of the graph does not change. The results here appear to agree with part 1, and with the known hardware description.
2×16G DDR4 2666 

```
$ lscpu
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                12
On-line CPU(s) list:   0-11
Thread(s) per core:    2
Core(s) per socket:    6
Socket(s):             1
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 158
Model name:            Intel(R) Core(TM) i7-8700T CPU @ 2.40GHz
Stepping:              10
CPU MHz:               3971.825
CPU max MHz:           4000.0000
CPU min MHz:           800.0000
BogoMIPS:              4800.00
Virtualization:        VT-x
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              12288K
NUMA node0 CPU(s):     0-11
Flags:                 fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc art arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch cpuid_fault epb invpcid_single ssbd ibrs ibpb stibp tpr_shadow vnmi flexpriority ept vpid fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm mpx rdseed adx smap clflushopt intel_pt xsaveopt xsavec xgetbv1 xsaves dtherm ida arat pln pts hwp hwp_notify hwp_act_window hwp_epp flush_l1d
```

```
tinymembench v0.4.9 (simple benchmark for memory throughput and latency)

==========================================================================
== Memory bandwidth tests                                               ==
==                                                                      ==
== Note 1: 1MB = 1000000 bytes                                          ==
== Note 2: Results for 'copy' tests show how many bytes can be          ==
==         copied per second (adding together read and writen           ==
==         bytes would have provided twice higher numbers)              ==
== Note 3: 2-pass copy means that we are using a small temporary buffer ==
==         to first fetch data into it, and only then write it to the   ==
==         destination (source -> L1 cache, L1 cache -> destination)    ==
== Note 4: If sample standard deviation exceeds 0.1%, it is shown in    ==
==         brackets                                                     ==
==========================================================================

 C copy backwards                                     :  10573.8 MB/s (1.6%)
 C copy backwards (32 byte blocks)                    :  10270.7 MB/s
 C copy backwards (64 byte blocks)                    :  10280.7 MB/s
 C copy                                               :  11537.6 MB/s (0.4%)
 C copy prefetched (32 bytes step)                    :  11511.4 MB/s
 C copy prefetched (64 bytes step)                    :  11545.1 MB/s
 C 2-pass copy                                        :   8629.1 MB/s (0.5%)
 C 2-pass copy prefetched (32 bytes step)             :   8598.8 MB/s (0.2%)
 C 2-pass copy prefetched (64 bytes step)             :   8611.2 MB/s (1.1%)
 C fill                                               :  19054.5 MB/s (1.3%)
 C fill (shuffle within 16 byte blocks)               :  19110.5 MB/s (1.3%)
 C fill (shuffle within 32 byte blocks)               :  19111.2 MB/s (1.4%)
 C fill (shuffle within 64 byte blocks)               :  19081.2 MB/s
 ---
 standard memcpy                                      :  16647.8 MB/s (0.9%)
 standard memset                                      :  32815.6 MB/s
 ---
 MOVSB copy                                           :  12320.9 MB/s
 MOVSD copy                                           :  12321.8 MB/s
 SSE2 copy                                            :  12159.5 MB/s (0.4%)
 SSE2 nontemporal copy                                :  17273.1 MB/s (0.8%)
 SSE2 copy prefetched (32 bytes step)                 :  12036.7 MB/s (1.2%)
 SSE2 copy prefetched (64 bytes step)                 :  12082.2 MB/s
 SSE2 nontemporal copy prefetched (32 bytes step)     :  15808.0 MB/s
 SSE2 nontemporal copy prefetched (64 bytes step)     :  15631.9 MB/s
 SSE2 2-pass copy                                     :   9572.8 MB/s (0.5%)
 SSE2 2-pass copy prefetched (32 bytes step)          :   9250.5 MB/s (0.4%)
 SSE2 2-pass copy prefetched (64 bytes step)          :   9300.5 MB/s
 SSE2 2-pass nontemporal copy                         :   6602.0 MB/s
 SSE2 fill                                            :  20120.1 MB/s (2.1%)
 SSE2 nontemporal fill                                :  41097.4 MB/s

==========================================================================
== Memory latency test                                                  ==
==                                                                      ==
== Average time is measured for random memory accesses in the buffers   ==
== of different sizes. The larger is the buffer, the more significant   ==
== are relative contributions of TLB, L1/L2 cache misses and SDRAM      ==
== accesses. For extremely large buffer sizes we are expecting to see   ==
== page table walk with several requests to SDRAM for almost every      ==
== memory access (though 64MiB is not nearly large enough to experience ==
== this effect to its fullest).                                         ==
==                                                                      ==
== Note 1: All the numbers are representing extra time, which needs to  ==
==         be added to L1 cache latency. The cycle timings for L1 cache ==
==         latency can be usually found in the processor documentation. ==
== Note 2: Dual random read means that we are simultaneously performing ==
==         two independent memory accesses at a time. In the case if    ==
==         the memory subsystem can't handle multiple outstanding       ==
==         requests, dual random read has the same timings as two       ==
==         single reads performed one after another.                    ==
==========================================================================

block size : single random read / dual random read, [MADV_NOHUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    0.9 ns          /     1.3 ns 
    131072 :    1.3 ns          /     1.6 ns 
    262144 :    2.1 ns          /     2.8 ns 
    524288 :    6.4 ns          /     8.5 ns 
   1048576 :    8.8 ns          /    10.7 ns 
   2097152 :   10.0 ns          /    11.4 ns 
   4194304 :   10.6 ns          /    11.6 ns 
   8388608 :   12.5 ns          /    14.1 ns 
  16777216 :   29.6 ns          /    41.9 ns 
  33554432 :   51.9 ns          /    67.3 ns 
  67108864 :   64.4 ns          /    76.5 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    0.9 ns          /     1.3 ns 
    131072 :    1.3 ns          /     1.6 ns 
    262144 :    1.6 ns          /     1.7 ns 
    524288 :    5.3 ns          /     7.2 ns 
   1048576 :    7.1 ns          /     8.8 ns 
   2097152 :    8.1 ns          /     9.3 ns 
   4194304 :    8.6 ns          /     9.5 ns 
   8388608 :    9.2 ns          /     9.6 ns 
  16777216 :   23.9 ns          /    35.1 ns 
  33554432 :   44.9 ns          /    59.8 ns 
  67108864 :   55.4 ns          /    66.9 ns 
```
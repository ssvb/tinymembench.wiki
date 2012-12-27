<pre>
Processor       : ARMv7 Processor rev 4 (v7l)
processor       : 0
BogoMIPS        : 1694.10

processor       : 1
BogoMIPS        : 1694.10

Features        : swp half thumb fastmult vfp edsp thumbee neon vfpv3 tls vfpv4 idiva idivt 
CPU implementer : 0x41
CPU architecture: 7
CPU variant     : 0x0
CPU part        : 0xc0f
CPU revision    : 4

Hardware        : SAMSUNG EXYNOS5 (Flattened Device Tree)
Revision        : 0000
Serial          : 0000000000000000
</pre>

<pre>tinymembench v0.2 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :   1416.2 MB/s (0.6%)
 C copy                                               :   1464.4 MB/s
 C copy prefetched (32 bytes step)                    :   1636.9 MB/s (1.1%)
 C copy prefetched (64 bytes step)                    :   1637.2 MB/s
 C 2-pass copy                                        :   1353.8 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   1594.6 MB/s (1.1%)
 C 2-pass copy prefetched (64 bytes step)             :   1594.3 MB/s
 C fill                                               :   6057.2 MB/s (0.8%)
 ---
 standard memcpy                                      :   2858.1 MB/s
 standard memset                                      :   6051.3 MB/s (0.6%)
 ---
 NEON read                                            :   3883.6 MB/s
 NEON read prefetched (32 bytes step)                 :   4773.8 MB/s
 NEON read prefetched (64 bytes step)                 :   4865.0 MB/s
 NEON copy                                            :   2810.9 MB/s
 NEON copy prefetched (32 bytes step)                 :   3159.2 MB/s
 NEON copy prefetched (64 bytes step)                 :   3178.9 MB/s (1.4%)
 NEON unrolled copy                                   :   2534.2 MB/s
 NEON unrolled copy prefetched (32 bytes step)        :   3427.3 MB/s
 NEON unrolled copy prefetched (64 bytes step)        :   3466.7 MB/s (1.0%)
 NEON copy backwards                                  :   1463.0 MB/s
 NEON copy backwards prefetched (32 bytes step)       :   1628.0 MB/s
 NEON copy backwards prefetched (64 bytes step)       :   1635.5 MB/s (1.1%)
 NEON 2-pass copy                                     :   2356.4 MB/s
 NEON 2-pass copy prefetched (32 bytes step)          :   2648.8 MB/s
 NEON 2-pass copy prefetched (64 bytes step)          :   2667.8 MB/s (1.2%)
 NEON unrolled 2-pass copy                            :   1506.8 MB/s
 NEON unrolled 2-pass copy prefetched (32 bytes step) :   1869.8 MB/s
 NEON unrolled 2-pass copy prefetched (64 bytes step) :   1908.2 MB/s (0.4%)
 NEON fill                                            :   6062.8 MB/s (0.4%)
 NEON fill backwards                                  :   2072.3 MB/s
 ARM fill (STRD)                                      :   6060.8 MB/s
 ARM fill (STM with 8 registers)                      :   6056.9 MB/s
 ARM fill (STM with 4 registers)                      :   6068.8 MB/s (0.1%)
 ARM copy prefetched (incr pld)                       :   3108.4 MB/s
 ARM copy prefetched (wrap pld)                       :   2989.5 MB/s
 ARM 2-pass copy prefetched (incr pld)                :   1899.2 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :   1850.2 MB/s

==========================================================================
== Memory latency test                                                  ==
==                                                                      ==
== Average time is measured for random memory accesses in the buffers   ==
== of different sizes. The larger is the buffer, the more significant   ==
== are relative contributions of TLB, L1/L2 cache misses and SDRAM      ==
== accesses. For extremely large buffer sizes we are expecting to see   ==
== page table walk with total 3 requests to SDRAM for almost every      ==
== memory access (though 64MiB is not large enough to experience this   ==
== effect to its fullest).                                              ==
==                                                                      ==
== Note 1: All the numbers are representing extra time, which needs to  ==
==         be added to L1 cache latency. The cycle timings for L1 cache ==
==         latency can be usually found in the processor documentation. ==
== Note 1: Dual random read means that we are simultaneously performing ==
==         two independent memory accesses at a time. In the case if    ==
==         the memory subsystem can't handle multiple outstanding       ==
==         requests, dual random read has the same timings as two       ==
==         single reads performed one after another.                    ==
==========================================================================

block size : read access time (single random read / dual random read)
         2 :    0.0 ns  /     0.1 ns 
         4 :    0.0 ns  /     0.0 ns 
         8 :    0.0 ns  /     0.1 ns 
        16 :    0.0 ns  /     0.1 ns 
        32 :    0.0 ns  /     0.1 ns 
        64 :    0.0 ns  /     0.0 ns 
       128 :    0.0 ns  /     0.1 ns 
       256 :    0.0 ns  /     0.1 ns 
       512 :    0.0 ns  /     0.1 ns 
      1024 :    0.0 ns  /     0.1 ns 
      2048 :    0.0 ns  /     0.1 ns 
      4096 :    0.0 ns  /     0.1 ns 
      8192 :    0.0 ns  /     0.1 ns 
     16384 :    0.0 ns  /     0.1 ns 
     32768 :    3.8 ns  /     6.2 ns 
     65536 :    5.8 ns  /     8.7 ns 
    131072 :    8.0 ns  /    10.7 ns 
    262144 :   12.4 ns  /    15.8 ns 
    524288 :   14.5 ns  /    18.4 ns 
   1048576 :   30.2 ns  /    46.5 ns 
   2097152 :   74.3 ns  /   109.0 ns 
   4194304 :  109.3 ns  /   149.3 ns 
   8388608 :  127.2 ns  /   170.2 ns 
  16777216 :  137.3 ns  /   183.4 ns 
  33554432 :  149.7 ns  /   204.2 ns 
  67108864 :  159.3 ns  /   221.8 ns 
</pre>
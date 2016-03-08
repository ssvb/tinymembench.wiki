ARM Cortex-A53 @1152MHz, DDR3 @672MHz

<pre>
Processor	: AArch64 Processor rev 4 (aarch64)
processor	: 0
processor	: 1
processor	: 2
processor	: 3
Features	: fp asimd aes pmull sha1 sha2 crc32 
CPU implementer	: 0x41
CPU architecture: AArch64
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

Hardware	: sun50iw1p1
</pre>

<pre>
tinymembench v0.3.9 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :   1202.0 MB/s (1.5%)
 C copy                                               :   1209.0 MB/s (1.1%)
 C copy prefetched (32 bytes step)                    :   1269.8 MB/s
 C copy prefetched (64 bytes step)                    :   1270.4 MB/s
 C 2-pass copy                                        :   1083.5 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   1153.6 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   1152.0 MB/s
 C fill                                               :   3079.7 MB/s (0.2%)
 ---
 standard memcpy                                      :   1227.4 MB/s (0.3%)
 standard memset                                      :   3033.0 MB/s
 ---
 NEON read                                            :   1636.1 MB/s (0.2%)
 NEON read prefetched (32 bytes step)                 :   1823.2 MB/s
 NEON read prefetched (64 bytes step)                 :   1822.9 MB/s
 NEON read 2 data streams                             :   1472.3 MB/s
 NEON read 2 data streams prefetched (32 bytes step)  :   1765.8 MB/s
 NEON read 2 data streams prefetched (64 bytes step)  :   1765.4 MB/s
 NEON copy                                            :   1234.6 MB/s (0.3%)
 NEON copy prefetched (32 bytes step)                 :   1283.8 MB/s
 NEON copy prefetched (64 bytes step)                 :   1284.4 MB/s
 NEON unrolled copy                                   :   1228.8 MB/s (0.1%)
 NEON unrolled copy prefetched (32 bytes step)        :   1307.1 MB/s
 NEON unrolled copy prefetched (64 bytes step)        :   1306.4 MB/s
 NEON copy backwards                                  :   1229.0 MB/s (0.1%)
 NEON copy backwards prefetched (32 bytes step)       :   1277.6 MB/s
 NEON copy backwards prefetched (64 bytes step)       :   1277.3 MB/s
 NEON 2-pass copy                                     :   1111.0 MB/s
 NEON 2-pass copy prefetched (32 bytes step)          :   1175.7 MB/s
 NEON 2-pass copy prefetched (64 bytes step)          :   1177.4 MB/s
 NEON unrolled 2-pass copy                            :   1087.4 MB/s
 NEON unrolled 2-pass copy prefetched (32 bytes step) :   1132.9 MB/s
 NEON unrolled 2-pass copy prefetched (64 bytes step) :   1148.5 MB/s
 NEON fill                                            :   3081.1 MB/s (0.2%)
 NEON fill backwards                                  :   3081.1 MB/s
 VFP copy                                             :   1229.1 MB/s
 VFP 2-pass copy                                      :   1087.0 MB/s
 ARM fill (STRD)                                      :   3033.3 MB/s
 ARM fill (STM with 8 registers)                      :   3078.0 MB/s
 ARM fill (STM with 4 registers)                      :   3072.1 MB/s
 ARM copy prefetched (incr pld)                       :   1281.2 MB/s
 ARM copy prefetched (wrap pld)                       :   1267.6 MB/s
 ARM 2-pass copy prefetched (incr pld)                :   1124.7 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :   1120.3 MB/s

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
     65536 :    5.9 ns          /    10.1 ns 
    131072 :    9.1 ns          /    14.2 ns 
    262144 :   10.7 ns          /    15.5 ns 
    524288 :   12.6 ns          /    18.2 ns 
   1048576 :   92.8 ns          /   143.5 ns 
   2097152 :  135.0 ns          /   184.6 ns 
   4194304 :  163.7 ns          /   207.3 ns 
   8388608 :  178.6 ns          /   217.8 ns 
  16777216 :  187.7 ns          /   224.1 ns 
  33554432 :  192.8 ns          /   228.2 ns 
  67108864 :  196.3 ns          /   231.7 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    5.9 ns          /    10.0 ns 
    131072 :    9.0 ns          /    14.2 ns 
    262144 :   10.7 ns          /    15.9 ns 
    524288 :   12.6 ns          /    18.2 ns 
   1048576 :   92.9 ns          /   143.3 ns 
   2097152 :  135.0 ns          /   184.5 ns 
   4194304 :  156.1 ns          /   198.6 ns 
   8388608 :  166.6 ns          /   204.0 ns 
  16777216 :  171.9 ns          /   206.2 ns 
  33554432 :  174.4 ns          /   207.2 ns 
  67108864 :  175.7 ns          /   207.6 ns 
</pre>

Uncached reads benchmark (-DBENCH_FRAMEBUFFER build)
<pre>
(*) using framebuffer as the source buffer (size=16588800)
 NEON copy                                            :     45.5 MB/s
 VFP copy                                             :    330.9 MB/s
 ARM copy prefetched (incr pld)                       :    155.3 MB/s
</pre>
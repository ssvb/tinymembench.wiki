<pre>
Processor	: ARMv7 Processor rev 1 (v7l)
processor	: 0
model name	: ARMv7 Processor rev 1 (v7l)
BogoMIPS	: 48.00
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt vfpd32 evtstrm 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xc0d
CPU revision	: 1

processor	: 1
model name	: ARMv7 Processor rev 1 (v7l)
BogoMIPS	: 48.00
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt vfpd32 evtstrm 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xc0d
CPU revision	: 1

processor	: 2
model name	: ARMv7 Processor rev 1 (v7l)
BogoMIPS	: 48.00
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt vfpd32 evtstrm 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xc0d
CPU revision	: 1

processor	: 3
model name	: ARMv7 Processor rev 1 (v7l)
BogoMIPS	: 48.00
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt vfpd32 evtstrm 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xc0d
CPU revision	: 1

Hardware	: Rockchip RK3288 (Flattened Device Tree)
Revision	: 0000
Serial		: 0000000000000000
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

 C copy backwards                                     :   1848.3 MB/s (0.2%)
 C copy                                               :   1844.6 MB/s (1.6%)
 C copy prefetched (32 bytes step)                    :   1690.8 MB/s (0.2%)
 C copy prefetched (64 bytes step)                    :   1691.1 MB/s
 C 2-pass copy                                        :   1517.7 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   1279.8 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   1279.8 MB/s
 C fill                                               :   3845.1 MB/s
 ---
 standard memcpy                                      :   1726.2 MB/s
 standard memset                                      :   3851.0 MB/s
 ---
 NEON read                                            :   4972.7 MB/s
 NEON read prefetched (32 bytes step)                 :   4254.7 MB/s
 NEON read prefetched (64 bytes step)                 :   4769.7 MB/s (0.1%)
 NEON read 2 data streams                             :   4833.4 MB/s
 NEON read 2 data streams prefetched (32 bytes step)  :   3936.5 MB/s
 NEON read 2 data streams prefetched (64 bytes step)  :   3958.9 MB/s
 NEON copy                                            :   2210.5 MB/s
 NEON copy prefetched (32 bytes step)                 :   1700.9 MB/s (0.2%)
 NEON copy prefetched (64 bytes step)                 :   1694.3 MB/s
 NEON unrolled copy                                   :   2182.7 MB/s
 NEON unrolled copy prefetched (32 bytes step)        :   2037.2 MB/s (0.1%)
 NEON unrolled copy prefetched (64 bytes step)        :   2187.6 MB/s
 NEON copy backwards                                  :   2251.0 MB/s
 NEON copy backwards prefetched (32 bytes step)       :   1625.4 MB/s (0.2%)
 NEON copy backwards prefetched (64 bytes step)       :   1588.6 MB/s
 NEON 2-pass copy                                     :   1490.7 MB/s
 NEON 2-pass copy prefetched (32 bytes step)          :   1442.8 MB/s
 NEON 2-pass copy prefetched (64 bytes step)          :   1264.2 MB/s
 NEON unrolled 2-pass copy                            :   1499.2 MB/s
 NEON unrolled 2-pass copy prefetched (32 bytes step) :   1471.6 MB/s
 NEON unrolled 2-pass copy prefetched (64 bytes step) :   1540.5 MB/s
 NEON fill                                            :   4020.0 MB/s
 NEON fill backwards                                  :   3992.9 MB/s
 VFP copy                                             :   2181.2 MB/s
 VFP 2-pass copy                                      :   1494.3 MB/s
 ARM fill (STRD)                                      :   3848.8 MB/s
 ARM fill (STM with 8 registers)                      :   3864.8 MB/s
 ARM fill (STM with 4 registers)                      :   3997.5 MB/s
 ARM copy prefetched (incr pld)                       :   1996.9 MB/s (0.1%)
 ARM copy prefetched (wrap pld)                       :   1916.0 MB/s
 ARM 2-pass copy prefetched (incr pld)                :   1429.0 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :   1400.6 MB/s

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

block size : single random read / dual random read
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.6 ns          /     0.9 ns 
     65536 :    7.4 ns          /    12.6 ns 
    131072 :   11.0 ns          /    17.2 ns 
    262144 :   14.7 ns          /    20.9 ns 
    524288 :   16.6 ns          /    22.8 ns 
   1048576 :   22.3 ns          /    30.6 ns 
   2097152 :   87.2 ns          /   127.2 ns 
   4194304 :  119.0 ns          /   154.9 ns 
   8388608 :  143.2 ns          /   174.6 ns 
  16777216 :  157.6 ns          /   186.7 ns 
  33554432 :  168.8 ns          /   198.9 ns 
  67108864 :  180.5 ns          /   213.6 ns 
</pre>
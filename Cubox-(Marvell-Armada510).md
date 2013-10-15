<pre>
# cat /proc/cpuinfo 
processor	: 0
model name	: ARMv7 Processor rev 5 (v7l)
BogoMIPS	: 789.70
Features	: swp half thumb fastmult vfp edsp iwmmxt thumbee vfpv3 vfpv3d16 tls 
CPU implementer	: 0x56
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0x581
CPU revision	: 5

Hardware	: Marvell Dove (Flattened Device Tree)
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

 C copy backwards                                     :    240.3 MB/s
 C copy                                               :    250.0 MB/s (1.2%)
 C copy prefetched (32 bytes step)                    :    283.3 MB/s (1.7%)
 C copy prefetched (64 bytes step)                    :    283.2 MB/s
 C 2-pass copy                                        :    250.5 MB/s (1.6%)
 C 2-pass copy prefetched (32 bytes step)             :    310.1 MB/s (1.7%)
 C 2-pass copy prefetched (64 bytes step)             :    310.0 MB/s
 C fill                                               :   1384.8 MB/s
 ---
 standard memcpy                                      :    278.2 MB/s (1.7%)
 standard memset                                      :   1471.5 MB/s
 ---
 VFP copy                                             :    231.9 MB/s (1.5%)
 VFP 2-pass copy                                      :    172.7 MB/s (1.3%)
 ARM fill (STRD)                                      :   1561.7 MB/s
 ARM fill (STM with 8 registers)                      :   1561.7 MB/s
 ARM fill (STM with 4 registers)                      :   1247.7 MB/s (2.7%)
 ARM copy prefetched (incr pld)                       :    260.8 MB/s (1.6%)
 ARM copy prefetched (wrap pld)                       :    261.6 MB/s
 ARM 2-pass copy prefetched (incr pld)                :    304.3 MB/s (1.4%)
 ARM 2-pass copy prefetched (wrap pld)                :    304.2 MB/s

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
     32768 :    0.1 ns          /     0.1 ns 
     65536 :   15.1 ns          /    31.2 ns 
    131072 :   22.7 ns          /    46.5 ns 
    262144 :   26.5 ns          /    54.0 ns 
    524288 :   29.2 ns          /    59.0 ns 
   1048576 :   95.7 ns          /   192.6 ns 
   2097152 :  118.8 ns          /   238.7 ns 
   4194304 :  129.4 ns          /   260.0 ns 
   8388608 :  135.3 ns          /   271.8 ns 
  16777216 :  139.9 ns          /   281.1 ns 
  33554432 :  145.9 ns          /   293.1 ns 
  67108864 :  156.3 ns          /   313.8 ns 
</pre>
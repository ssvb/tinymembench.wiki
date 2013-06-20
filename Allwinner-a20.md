echo 1008000 > /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq

<pre>
Processor	: ARMv7 Processor rev 4 (v7l)
processor	: 0
BogoMIPS	: 2000.99

processor	: 1
BogoMIPS	: 2015.48

Features	: swp half thumb fastmult vfp edsp thumbee neon vfpv3 tls vfpv4 idiva idivt 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xc07
CPU revision	: 4

Hardware	: sun7i
Revision	: 0000
Serial		: 00000000000000000000000000000000
</pre>

<pre>
tinymembench v0.2.9 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :    745.0 MB/s (0.3%)
 C copy                                               :    265.4 MB/s (0.4%)
 C copy prefetched (32 bytes step)                    :    250.4 MB/s (0.5%)
 C copy prefetched (64 bytes step)                    :    250.3 MB/s (0.5%)
 C 2-pass copy                                        :    212.4 MB/s (0.4%)
 C 2-pass copy prefetched (32 bytes step)             :    216.8 MB/s (0.5%)
 C 2-pass copy prefetched (64 bytes step)             :    216.8 MB/s (0.4%)
 C fill                                               :   1879.0 MB/s (0.3%)
 ---
 standard memcpy                                      :    802.9 MB/s (0.3%)
 standard memset                                      :   1863.3 MB/s
 ---
 NEON read                                            :   1113.0 MB/s (0.2%)
 NEON read prefetched (32 bytes step)                 :   1234.2 MB/s
 NEON read prefetched (64 bytes step)                 :   1275.5 MB/s
 NEON copy                                            :    775.4 MB/s (0.3%)
 NEON copy prefetched (32 bytes step)                 :    788.8 MB/s (0.4%)
 NEON copy prefetched (64 bytes step)                 :    818.3 MB/s (0.2%)
 NEON unrolled copy                                   :    786.0 MB/s (0.3%)
 NEON unrolled copy prefetched (32 bytes step)        :    736.2 MB/s (0.4%)
 NEON unrolled copy prefetched (64 bytes step)        :    763.4 MB/s
 NEON copy backwards                                  :    758.3 MB/s (0.4%)
 NEON copy backwards prefetched (32 bytes step)       :    783.8 MB/s
 NEON copy backwards prefetched (64 bytes step)       :    806.4 MB/s (0.3%)
 NEON 2-pass copy                                     :    698.9 MB/s (0.3%)
 NEON 2-pass copy prefetched (32 bytes step)          :    736.2 MB/s (0.3%)
 NEON 2-pass copy prefetched (64 bytes step)          :    754.4 MB/s (0.4%)
 NEON unrolled 2-pass copy                            :    633.5 MB/s
 NEON unrolled 2-pass copy prefetched (32 bytes step) :    594.8 MB/s
 NEON unrolled 2-pass copy prefetched (64 bytes step) :    635.4 MB/s
 NEON fill                                            :   1863.2 MB/s
 NEON fill backwards                                  :   1920.9 MB/s
 ARM fill (STRD)                                      :   1863.2 MB/s
 ARM fill (STM with 8 registers)                      :   1863.5 MB/s
 ARM fill (STM with 4 registers)                      :   1879.7 MB/s (0.5%)
 ARM copy prefetched (incr pld)                       :    780.5 MB/s (0.4%)
 ARM copy prefetched (wrap pld)                       :    766.5 MB/s (0.4%)
 ARM 2-pass copy prefetched (incr pld)                :    716.3 MB/s (0.4%)
 ARM 2-pass copy prefetched (wrap pld)                :    684.8 MB/s (0.3%)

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
== Note 2: Dual random read means that we are simultaneously performing ==
==         two independent memory accesses at a time. In the case if    ==
==         the memory subsystem can't handle multiple outstanding       ==
==         requests, dual random read has the same timings as two       ==
==         single reads performed one after another.                    ==
==========================================================================

block size : read access time (single random read / dual random read)
         2 :    0.0 ns  /     0.0 ns 
         4 :    0.0 ns  /     0.0 ns 
         8 :    0.0 ns  /     0.0 ns 
        16 :    0.0 ns  /     0.0 ns 
        32 :    0.0 ns  /     0.0 ns 
        64 :    0.0 ns  /     0.0 ns 
       128 :    0.0 ns  /     0.0 ns 
       256 :    0.0 ns  /     0.0 ns 
       512 :    0.0 ns  /     0.0 ns 
      1024 :    0.0 ns  /     0.0 ns 
      2048 :    0.0 ns  /     0.0 ns 
      4096 :    0.0 ns  /     0.0 ns 
      8192 :    0.0 ns  /     0.0 ns 
     16384 :    0.0 ns  /     0.0 ns 
     32768 :    0.0 ns  /     0.0 ns 
     65536 :    6.2 ns  /    10.8 ns 
    131072 :    9.7 ns  /    15.1 ns 
    262144 :   13.3 ns  /    19.6 ns 
    524288 :  113.8 ns  /   178.6 ns 
   1048576 :  168.8 ns  /   232.4 ns 
   2097152 :  203.6 ns  /   258.0 ns 
   4194304 :  221.6 ns  /   269.4 ns 
   8388608 :  233.2 ns  /   278.2 ns 
  16777216 :  245.2 ns  /   292.7 ns 
  33554432 :  263.4 ns  /   325.1 ns 
  67108864 :  298.4 ns  /   394.8 ns
</pre>

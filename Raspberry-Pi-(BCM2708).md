<pre>
Processor       : ARMv6-compatible processor rev 7 (v6l)
BogoMIPS        : 697.95
Features        : swp half thumb fastmult vfp edsp java tls 
CPU implementer : 0x41
CPU architecture: 7
CPU variant     : 0x0
CPU part        : 0xb76
CPU revision    : 7

Hardware        : BCM2708
Revision        : 0002
Serial          : 00000000e70416f1
</pre>

**The standard 700MHz configuration without any overclocking or config.txt tweaks**
<pre>
tinymembench v0.2 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :     98.6 MB/s (0.5%)
 C copy                                               :    100.8 MB/s
 C copy prefetched (32 bytes step)                    :    202.8 MB/s
 C copy prefetched (64 bytes step)                    :    202.8 MB/s
 C 2-pass copy                                        :     92.3 MB/s
 C 2-pass copy prefetched (32 bytes step)             :    135.9 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    135.9 MB/s
 C fill                                               :    213.3 MB/s
 ---
 standard memcpy                                      :    213.4 MB/s
 standard memset                                      :    213.3 MB/s
 ---
 ARM fill (STRD)                                      :    213.3 MB/s
 ARM fill (STM with 8 registers)                      :   1084.3 MB/s
 ARM fill (STM with 4 registers)                      :   1459.7 MB/s
 ARM copy prefetched (incr pld)                       :    361.5 MB/s
 ARM copy prefetched (wrap pld)                       :    213.5 MB/s
 ARM 2-pass copy prefetched (incr pld)                :    286.3 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :    230.3 MB/s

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
      8192 :    0.0 ns  /     0.1 ns 
     16384 :    0.6 ns  /     0.9 ns 
     32768 :   31.0 ns  /    50.3 ns 
     65536 :   50.4 ns  /    72.0 ns 
    131072 :   64.3 ns  /    86.0 ns 
    262144 :  131.1 ns  /   205.3 ns 
    524288 :  226.5 ns  /   396.1 ns 
   1048576 :  274.0 ns  /   494.8 ns 
   2097152 :  297.9 ns  /   545.7 ns 
   4194304 :  309.9 ns  /   571.5 ns 
   8388608 :  316.0 ns  /   584.8 ns 
  16777216 :  326.2 ns  /   605.6 ns 
  33554432 :  354.3 ns  /   661.5 ns 
  67108864 :  380.4 ns  /   713.7 ns 
</pre>

**Setting disable_l2cache_writealloc=1 in config.txt**
<pre>
tinymembench v0.2 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :    132.8 MB/s
 C copy                                               :    139.8 MB/s
 C copy prefetched (32 bytes step)                    :    315.4 MB/s
 C copy prefetched (64 bytes step)                    :    315.2 MB/s
 C 2-pass copy                                        :    135.2 MB/s
 C 2-pass copy prefetched (32 bytes step)             :    250.3 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    250.3 MB/s
 C fill                                               :    758.5 MB/s
 ---
 standard memcpy                                      :    225.7 MB/s
 standard memset                                      :    758.6 MB/s
 ---
 ARM fill (STRD)                                      :    758.8 MB/s
 ARM fill (STM with 8 registers)                      :   1097.1 MB/s
 ARM fill (STM with 4 registers)                      :   1475.7 MB/s
 ARM copy prefetched (incr pld)                       :    387.8 MB/s
 ARM copy prefetched (wrap pld)                       :    211.5 MB/s
 ARM 2-pass copy prefetched (incr pld)                :    290.8 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :    234.2 MB/s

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
      8192 :    0.0 ns  /     0.1 ns 
     16384 :    0.6 ns  /     0.9 ns 
     32768 :   31.0 ns  /    50.2 ns 
     65536 :   50.5 ns  /    72.1 ns 
    131072 :   64.3 ns  /    86.1 ns 
    262144 :  131.1 ns  /   205.3 ns 
    524288 :  226.6 ns  /   396.3 ns 
   1048576 :  274.2 ns  /   495.4 ns 
   2097152 :  298.2 ns  /   546.3 ns 
   4194304 :  309.9 ns  /   571.7 ns 
   8388608 :  316.5 ns  /   585.9 ns 
  16777216 :  323.1 ns  /   599.6 ns 
  33554432 :  344.5 ns  /   642.1 ns 
  67108864 :  379.5 ns  /   712.0 ns 
</pre>

**Setting disable_l2cache_writealloc=1 in config.txt and driving a 1920x1080-32@60Hz HDMI monitor**
<pre>
tinymembench v0.2 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :    116.7 MB/s
 C copy                                               :    123.0 MB/s
 C copy prefetched (32 bytes step)                    :    272.9 MB/s
 C copy prefetched (64 bytes step)                    :    273.1 MB/s
 C 2-pass copy                                        :    118.2 MB/s
 C 2-pass copy prefetched (32 bytes step)             :    218.3 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    218.2 MB/s
 C fill                                               :    625.0 MB/s
 ---
 standard memcpy                                      :    191.1 MB/s
 standard memset                                      :    624.8 MB/s
 ---
 ARM fill (STRD)                                      :    624.7 MB/s
 ARM fill (STM with 8 registers)                      :    933.4 MB/s
 ARM fill (STM with 4 registers)                      :   1194.3 MB/s
 ARM copy prefetched (incr pld)                       :    332.7 MB/s
 ARM copy prefetched (wrap pld)                       :    179.1 MB/s
 ARM 2-pass copy prefetched (incr pld)                :    254.4 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :    197.2 MB/s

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
      8192 :    0.1 ns  /     0.1 ns 
     16384 :    0.9 ns  /     1.5 ns 
     32768 :   39.1 ns  /    62.9 ns 
     65536 :   61.2 ns  /    87.5 ns 
    131072 :   77.6 ns  /   103.6 ns 
    262144 :  152.9 ns  /   238.8 ns 
    524288 :  262.2 ns  /   458.0 ns 
   1048576 :  316.3 ns  /   571.2 ns 
   2097152 :  343.6 ns  /   629.5 ns 
   4194304 :  357.3 ns  /   659.1 ns 
   8388608 :  366.3 ns  /   678.2 ns 
  16777216 :  373.4 ns  /   693.0 ns 
  33554432 :  391.2 ns  /   728.0 ns 
  67108864 :  432.0 ns  /   809.7 ns 
</pre>
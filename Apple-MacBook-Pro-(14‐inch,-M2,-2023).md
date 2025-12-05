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

 C copy backwards                                     :  24991.6 MB/s (0.3%)
 C copy backwards (32 byte blocks)                    :  25008.0 MB/s (1.4%)
 C copy backwards (64 byte blocks)                    :  25013.8 MB/s (0.8%)
 C copy                                               :  24871.2 MB/s (1.5%)
 C copy prefetched (32 bytes step)                    :  25089.1 MB/s (0.4%)
 C copy prefetched (64 bytes step)                    :  25096.6 MB/s
 C 2-pass copy                                        :  22560.2 MB/s (0.2%)
 C 2-pass copy prefetched (32 bytes step)             :  22170.7 MB/s (0.1%)
 C 2-pass copy prefetched (64 bytes step)             :  22550.4 MB/s (0.2%)
 C fill                                               :  46406.1 MB/s (0.2%)
 C fill (shuffle within 16 byte blocks)               :  46345.6 MB/s
 C fill (shuffle within 32 byte blocks)               :  43822.3 MB/s
 C fill (shuffle within 64 byte blocks)               :  42309.8 MB/s
 ---
 standard memcpy                                      :  27113.6 MB/s (0.4%)
 standard memset                                      :  63739.1 MB/s (5.2%)
 ---
 NEON LDP/STP copy                                    :  28259.2 MB/s (2.0%)
 NEON LDP/STP copy pldl2strm (32 bytes step)          :  28327.3 MB/s (2.1%)
 NEON LDP/STP copy pldl2strm (64 bytes step)          :  27081.2 MB/s (0.5%)
 NEON LDP/STP copy pldl1keep (32 bytes step)          :  27148.8 MB/s (0.6%)
 NEON LDP/STP copy pldl1keep (64 bytes step)          :  27000.8 MB/s (0.5%)
 NEON LD1/ST1 copy                                    :  26946.5 MB/s (0.5%)
 NEON STP fill                                        :  55267.4 MB/s (2.7%)
 NEON STNP fill                                       :  52073.0 MB/s (1.1%)
 ARM LDP/STP copy                                     :  27373.8 MB/s (0.8%)
 ARM STP fill                                         :  53066.4 MB/s (1.0%)
 ARM STNP fill                                        :  51426.8 MB/s (0.3%)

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
     65536 :    0.0 ns          /     0.0 ns 
    131072 :    0.0 ns          /     0.0 ns 
    262144 :    2.3 ns          /     3.5 ns 
    524288 :    3.5 ns          /     4.5 ns 
   1048576 :    4.1 ns          /     4.8 ns 
   2097152 :    4.4 ns          /     4.9 ns 
   4194304 :    4.6 ns          /     5.0 ns 
   8388608 :    5.9 ns          /     6.2 ns 
  16777216 :   11.4 ns          /    16.2 ns 
  33554432 :   52.6 ns          /    74.7 ns 
  67108864 :   88.7 ns          /   112.9 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    0.0 ns          /     0.0 ns 
    131072 :    0.0 ns          /     0.0 ns 
    262144 :    2.3 ns          /     3.5 ns 
    524288 :    3.5 ns          /     4.5 ns 
   1048576 :    4.0 ns          /     4.8 ns 
   2097152 :    4.3 ns          /     4.9 ns 
   4194304 :    4.5 ns          /     4.9 ns 
   8388608 :    4.6 ns          /     5.0 ns 
  16777216 :    7.3 ns          /     7.0 ns 
  33554432 :   52.1 ns          /    74.9 ns 
  67108864 :   85.7 ns          /   108.9 ns 
```
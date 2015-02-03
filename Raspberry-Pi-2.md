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

 C copy backwards                                     :    248.8 MB/s (3.7%)
 C copy                                               :    987.7 MB/s
 C copy prefetched (32 bytes step)                    :   1003.1 MB/s (3.3%)
 C copy prefetched (64 bytes step)                    :    928.2 MB/s (1.0%)
 C 2-pass copy                                        :    609.3 MB/s (7.7%)
 C 2-pass copy prefetched (32 bytes step)             :    526.7 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    630.7 MB/s (7.2%)
 C fill                                               :   1203.4 MB/s
 ---
 standard memcpy                                      :    923.3 MB/s (0.9%)
 standard memset                                      :   1203.5 MB/s (4.6%)
 ---
 NEON read                                            :   1328.4 MB/s (5.1%)
 NEON read prefetched (32 bytes step)                 :   1359.2 MB/s
 NEON read prefetched (64 bytes step)                 :   1354.4 MB/s (4.7%)
 NEON read 2 data streams                             :    391.5 MB/s (2.7%)
 NEON read 2 data streams prefetched (32 bytes step)  :    729.2 MB/s
 NEON read 2 data streams prefetched (64 bytes step)  :    767.3 MB/s
 NEON copy                                            :    991.5 MB/s
 NEON copy prefetched (32 bytes step)                 :    952.8 MB/s
 NEON copy prefetched (64 bytes step)                 :   1029.6 MB/s (6.5%)
 NEON unrolled copy                                   :    809.5 MB/s
 NEON unrolled copy prefetched (32 bytes step)        :    916.8 MB/s (2.2%)
 NEON unrolled copy prefetched (64 bytes step)        :    984.3 MB/s
 NEON copy backwards                                  :    833.7 MB/s
 NEON copy backwards prefetched (32 bytes step)       :    791.1 MB/s
 NEON copy backwards prefetched (64 bytes step)       :    864.1 MB/s
 NEON 2-pass copy                                     :    626.1 MB/s
 NEON 2-pass copy prefetched (32 bytes step)          :    644.5 MB/s
 NEON 2-pass copy prefetched (64 bytes step)          :    650.4 MB/s (7.5%)
 NEON unrolled 2-pass copy                            :    577.1 MB/s
 NEON unrolled 2-pass copy prefetched (32 bytes step) :    580.9 MB/s
 NEON unrolled 2-pass copy prefetched (64 bytes step) :    611.8 MB/s
 NEON fill                                            :   1203.7 MB/s
 NEON fill backwards                                  :   1203.2 MB/s
 VFP copy                                             :    953.8 MB/s
 VFP 2-pass copy                                      :    579.4 MB/s
 ARM fill (STRD)                                      :   1202.8 MB/s
 ARM fill (STM with 8 registers)                      :   1203.6 MB/s
 ARM fill (STM with 4 registers)                      :   1203.6 MB/s
 ARM copy prefetched (incr pld)                       :    967.6 MB/s
 ARM copy prefetched (wrap pld)                       :    832.3 MB/s
 ARM 2-pass copy prefetched (incr pld)                :    631.5 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :    606.5 MB/s (7.4%)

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
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    6.4 ns          /    11.6 ns 
    131072 :    9.9 ns          /    16.7 ns 
    262144 :   11.7 ns          /    19.0 ns 
    524288 :   16.1 ns          /    25.4 ns 
   1048576 :   89.6 ns          /   142.8 ns 
   2097152 :  135.2 ns          /   190.5 ns 
   4194304 :  158.8 ns          /   209.0 ns 
   8388608 :  172.3 ns          /   218.4 ns 
  16777216 :  182.8 ns          /   228.5 ns 
  33554432 :  193.6 ns          /   244.0 ns 
  67108864 :  210.0 ns          /   274.1 ns 
</pre>
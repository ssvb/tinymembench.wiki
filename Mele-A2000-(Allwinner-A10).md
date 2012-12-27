**Driving a 1920x1080-32@60Hz HDMI monitor**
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

 C copy backwards                                     :    317.4 MB/s
 C copy                                               :    316.4 MB/s
 C copy prefetched (32 bytes step)                    :    525.9 MB/s
 C copy prefetched (64 bytes step)                    :    526.1 MB/s
 C 2-pass copy                                        :    267.2 MB/s (1.2%)
 C 2-pass copy prefetched (32 bytes step)             :    516.8 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    517.0 MB/s
 C fill                                               :    555.6 MB/s
 ---
 standard memcpy                                      :    518.0 MB/s (2.1%)
 standard memset                                      :    555.8 MB/s
 ---
 NEON read                                            :   1224.1 MB/s
 NEON read prefetched (32 bytes step)                 :    985.5 MB/s
 NEON read prefetched (64 bytes step)                 :    985.5 MB/s (3.0%)
 NEON copy                                            :    530.4 MB/s
 NEON copy prefetched (32 bytes step)                 :    532.7 MB/s (1.6%)
 NEON copy prefetched (64 bytes step)                 :    533.2 MB/s (1.6%)
 NEON unrolled copy                                   :    530.8 MB/s (0.1%)
 NEON unrolled copy prefetched (32 bytes step)        :    528.8 MB/s (1.6%)
 NEON unrolled copy prefetched (64 bytes step)        :    528.7 MB/s
 NEON copy backwards                                  :    603.2 MB/s
 NEON copy backwards prefetched (32 bytes step)       :    625.0 MB/s
 NEON copy backwards prefetched (64 bytes step)       :    625.1 MB/s
 NEON 2-pass copy                                     :    520.2 MB/s
 NEON 2-pass copy prefetched (32 bytes step)          :    520.3 MB/s
 NEON 2-pass copy prefetched (64 bytes step)          :    521.0 MB/s
 NEON unrolled 2-pass copy                            :    521.2 MB/s
 NEON unrolled 2-pass copy prefetched (32 bytes step) :    519.0 MB/s
 NEON unrolled 2-pass copy prefetched (64 bytes step) :    519.0 MB/s
 NEON fill                                            :    556.5 MB/s
 NEON fill backwards                                  :   1040.1 MB/s
 ARM fill (STRD)                                      :    556.5 MB/s
 ARM fill (STM with 8 registers)                      :    556.5 MB/s
 ARM fill (STM with 4 registers)                      :    556.5 MB/s
 ARM copy prefetched (incr pld)                       :    528.0 MB/s
 ARM copy prefetched (wrap pld)                       :    526.2 MB/s
 ARM 2-pass copy prefetched (incr pld)                :    516.2 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :    490.5 MB/s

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
      8192 :    0.0 ns  /     0.0 ns 
     16384 :    0.0 ns  /     0.0 ns 
     32768 :    0.0 ns  /     0.0 ns 
     65536 :    5.0 ns  /     9.7 ns 
    131072 :    7.5 ns  /    14.8 ns 
    262144 :   36.9 ns  /    72.1 ns 
    524288 :  108.5 ns  /   218.3 ns 
   1048576 :  147.4 ns  /   298.8 ns 
   2097152 :  167.8 ns  /   340.0 ns 
   4194304 :  178.6 ns  /   362.2 ns 
   8388608 :  185.6 ns  /   376.3 ns 
  16777216 :  191.8 ns  /   388.9 ns 
  33554432 :  201.7 ns  /   411.9 ns 
  67108864 :  221.1 ns  /   463.4 ns 
</pre>
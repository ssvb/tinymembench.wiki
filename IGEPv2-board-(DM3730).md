<pre>
Processor       : ARMv7 Processor rev 2 (v7l)
BogoMIPS        : 996.74
Features        : swp half thumb fastmult vfp edsp thumbee neon vfpv3 
CPU implementer : 0x41
CPU architecture: 7
CPU variant     : 0x3
CPU part        : 0xc08
CPU revision    : 2

Hardware        : IGEP0020 board
Revision        : 0000
Serial          : 0000000000000000
</pre>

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

 C copy backwards                                     :    286.3 MB/s
 C copy                                               :    275.7 MB/s
 C copy prefetched (32 bytes step)                    :    509.1 MB/s
 C copy prefetched (64 bytes step)                    :    509.1 MB/s (2.0%)
 C 2-pass copy                                        :    253.6 MB/s
 C 2-pass copy prefetched (32 bytes step)             :    489.5 MB/s (1.4%)
 C 2-pass copy prefetched (64 bytes step)             :    489.3 MB/s (1.5%)
 C fill                                               :   1545.7 MB/s
 ---
 standard memcpy                                      :    420.5 MB/s
 standard memset                                      :   1546.0 MB/s
 ---
 NEON read                                            :   1125.1 MB/s
 NEON read prefetched (32 bytes step)                 :    832.8 MB/s
 NEON read prefetched (64 bytes step)                 :    832.9 MB/s
 NEON copy                                            :    537.1 MB/s
 NEON copy prefetched (32 bytes step)                 :    542.7 MB/s
 NEON copy prefetched (64 bytes step)                 :    543.7 MB/s
 NEON unrolled copy                                   :    540.4 MB/s
 NEON unrolled copy prefetched (32 bytes step)        :    611.2 MB/s
 NEON unrolled copy prefetched (64 bytes step)        :    606.9 MB/s
 NEON copy backwards                                  :    537.4 MB/s
 NEON copy backwards prefetched (32 bytes step)       :    543.3 MB/s
 NEON copy backwards prefetched (64 bytes step)       :    543.9 MB/s
 NEON 2-pass copy                                     :    566.3 MB/s
 NEON 2-pass copy prefetched (32 bytes step)          :    540.2 MB/s
 NEON 2-pass copy prefetched (64 bytes step)          :    542.2 MB/s
 NEON unrolled 2-pass copy                            :    581.9 MB/s
 NEON unrolled 2-pass copy prefetched (32 bytes step) :    524.7 MB/s
 NEON unrolled 2-pass copy prefetched (64 bytes step) :    531.7 MB/s
 NEON fill                                            :   1546.5 MB/s
 NEON fill backwards                                  :   1546.4 MB/s
 ARM fill (STRD)                                      :   1545.8 MB/s
 ARM fill (STM with 8 registers)                      :   1546.6 MB/s
 ARM fill (STM with 4 registers)                      :   1546.5 MB/s
 ARM copy prefetched (incr pld)                       :    514.6 MB/s
 ARM copy prefetched (wrap pld)                       :    499.3 MB/s
 ARM 2-pass copy prefetched (incr pld)                :    484.4 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :    482.7 MB/s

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
     65536 :    4.5 ns  /     9.0 ns 
    131072 :    8.0 ns  /    16.2 ns 
    262144 :   29.1 ns  /    57.7 ns 
    524288 :  117.0 ns  /   232.9 ns 
   1048576 :  162.7 ns  /   321.0 ns 
   2097152 :  186.3 ns  /   366.2 ns 
   4194304 :  199.3 ns  /   390.8 ns 
   8388608 :  207.3 ns  /   406.4 ns 
  16777216 :  215.4 ns  /   421.9 ns 
  33554432 :  226.5 ns  /   444.0 ns 
  67108864 :  250.5 ns  /   492.7 ns 
</pre>
**Driving a 1280x1024-32@57Hz HDMI monitor**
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

 C copy backwards                                     :    235.2 MB/s
 C copy                                               :    231.2 MB/s
 C copy prefetched (32 bytes step)                    :    329.7 MB/s
 C copy prefetched (64 bytes step)                    :    329.7 MB/s
 C 2-pass copy                                        :    208.8 MB/s
 C 2-pass copy prefetched (32 bytes step)             :    312.5 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    312.5 MB/s
 C fill                                               :    819.7 MB/s
 ---
 standard memcpy                                      :    310.7 MB/s
 standard memset                                      :    820.0 MB/s
 ---
 NEON read                                            :    923.8 MB/s
 NEON read prefetched (32 bytes step)                 :    700.3 MB/s
 NEON read prefetched (64 bytes step)                 :    698.6 MB/s
 NEON copy                                            :    345.9 MB/s
 NEON copy prefetched (32 bytes step)                 :    347.2 MB/s
 NEON copy prefetched (64 bytes step)                 :    347.0 MB/s
 NEON unrolled copy                                   :    345.5 MB/s
 NEON unrolled copy prefetched (32 bytes step)        :    394.7 MB/s
 NEON unrolled copy prefetched (64 bytes step)        :    393.0 MB/s
 NEON copy backwards                                  :    348.3 MB/s
 NEON copy backwards prefetched (32 bytes step)       :    353.6 MB/s
 NEON copy backwards prefetched (64 bytes step)       :    352.4 MB/s
 NEON 2-pass copy                                     :    390.2 MB/s
 NEON 2-pass copy prefetched (32 bytes step)          :    360.1 MB/s
 NEON 2-pass copy prefetched (64 bytes step)          :    360.1 MB/s
 NEON unrolled 2-pass copy                            :    391.7 MB/s
 NEON unrolled 2-pass copy prefetched (32 bytes step) :    351.7 MB/s
 NEON unrolled 2-pass copy prefetched (64 bytes step) :    354.0 MB/s
 NEON fill                                            :    820.0 MB/s
 NEON fill backwards                                  :    937.7 MB/s
 ARM fill (STRD)                                      :    819.8 MB/s
 ARM fill (STM with 8 registers)                      :    819.7 MB/s
 ARM fill (STM with 4 registers)                      :    820.0 MB/s
 ARM copy prefetched (incr pld)                       :    332.4 MB/s
 ARM copy prefetched (wrap pld)                       :    330.9 MB/s
 ARM 2-pass copy prefetched (incr pld)                :    312.5 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :    312.5 MB/s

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
     65536 :    4.5 ns  /     9.0 ns 
    131072 :    8.0 ns  /    16.3 ns 
    262144 :   29.3 ns  /    57.9 ns 
    524288 :  121.7 ns  /   243.3 ns 
   1048576 :  169.1 ns  /   336.0 ns 
   2097152 :  193.7 ns  /   384.2 ns 
   4194304 :  206.9 ns  /   410.4 ns 
   8388608 :  215.4 ns  /   427.1 ns 
  16777216 :  223.7 ns  /   442.4 ns 
  33554432 :  236.2 ns  /   466.8 ns 
  67108864 :  259.2 ns  /   512.4 ns 
</pre>
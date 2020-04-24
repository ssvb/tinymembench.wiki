Linux ml1 5.6.0 #1 SMP PREEMPT Mon Mar 30 10:22:37 UTC 2020 armv7l GNU/Linux

Running x, hildon-desktop. mosh-server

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

 C copy backwards                                     :     84.6 MB/s (0.7%)
 C copy backwards (32 byte blocks)                    :     84.6 MB/s (0.4%)
 C copy backwards (64 byte blocks)                    :     84.7 MB/s (1.2%)
 C copy                                               :    188.9 MB/s (1.6%)
 C copy prefetched (32 bytes step)                    :    259.9 MB/s (0.9%)
 C copy prefetched (64 bytes step)                    :    199.8 MB/s (2.5%)
 C 2-pass copy                                        :    178.3 MB/s (1.7%)
 C 2-pass copy prefetched (32 bytes step)             :    230.3 MB/s (1.3%)
 C 2-pass copy prefetched (64 bytes step)             :    200.4 MB/s (2.1%)
 C fill                                               :   1044.7 MB/s (5.9%)
 C fill (shuffle within 16 byte blocks)               :   1050.6 MB/s (7.8%)
 C fill (shuffle within 32 byte blocks)               :   1018.2 MB/s (1.6%)
 C fill (shuffle within 64 byte blocks)               :    342.9 MB/s (0.8%)
 ---
 standard memcpy                                      :    258.1 MB/s (0.7%)
 standard memset                                      :   1016.4 MB/s (0.9%)
 ---
 NEON read                                            :    196.5 MB/s (1.2%)
 NEON read prefetched (32 bytes step)                 :    311.5 MB/s (1.1%)
 NEON read prefetched (64 bytes step)                 :    270.1 MB/s (0.5%)
 NEON read 2 data streams                             :    204.4 MB/s (0.7%)
 NEON read 2 data streams prefetched (32 bytes step)  :    325.1 MB/s (0.8%)
 NEON read 2 data streams prefetched (64 bytes step)  :    261.9 MB/s (0.6%)
 NEON copy                                            :    187.6 MB/s (1.1%)
 NEON copy prefetched (32 bytes step)                 :    253.2 MB/s (0.8%)
 NEON copy prefetched (64 bytes step)                 :    226.2 MB/s (0.8%)
 NEON unrolled copy                                   :    183.1 MB/s
 NEON unrolled copy prefetched (32 bytes step)        :    261.0 MB/s (0.8%)
 NEON unrolled copy prefetched (64 bytes step)        :    262.3 MB/s (0.5%)
 NEON copy backwards                                  :     84.3 MB/s (0.8%)
 NEON copy backwards prefetched (32 bytes step)       :    176.4 MB/s (1.0%)
 NEON copy backwards prefetched (64 bytes step)       :    159.8 MB/s (1.1%)
 NEON 2-pass copy                                     :    180.2 MB/s (0.9%)
 NEON 2-pass copy prefetched (32 bytes step)          :    237.2 MB/s (0.6%)
 NEON 2-pass copy prefetched (64 bytes step)          :    211.6 MB/s (0.6%)
 NEON unrolled 2-pass copy                            :    177.3 MB/s (1.1%)
 NEON unrolled 2-pass copy prefetched (32 bytes step) :    234.9 MB/s (1.1%)
 NEON unrolled 2-pass copy prefetched (64 bytes step) :    239.9 MB/s (0.5%)
 NEON fill                                            :   1006.6 MB/s (1.4%)
 NEON fill backwards                                  :   1064.9 MB/s (0.8%)
 VFP copy                                             :    186.7 MB/s
 VFP 2-pass copy                                      :    181.5 MB/s (1.1%)
 ARM fill (STRD)                                      :   1006.6 MB/s (1.1%)
 ARM fill (STM with 8 registers)                      :   1042.4 MB/s (1.5%)
 ARM fill (STM with 4 registers)                      :   1050.6 MB/s (9.7%)
 ARM copy prefetched (incr pld)                       :    268.7 MB/s (1.0%)
 ARM copy prefetched (wrap pld)                       :    266.9 MB/s (0.9%)
 ARM 2-pass copy prefetched (incr pld)                :    238.8 MB/s (0.6%)
 ARM 2-pass copy prefetched (wrap pld)                :    239.8 MB/s (1.0%)

==========================================================================
== Framebuffer read tests.                                              ==
==                                                                      ==
== Many ARM devices use a part of the system memory as the framebuffer, ==
== typically mapped as uncached but with write-combining enabled.       ==
== Writes to such framebuffers are quite fast, but reads are much       ==
== slower and very sensitive to the alignment and the selection of      ==
== CPU instructions which are used for accessing memory.                ==
==                                                                      ==
== Many x86 systems allocate the framebuffer in the GPU memory,         ==
== accessible for the CPU via a relatively slow PCI-E bus. Moreover,    ==
== PCI-E is asymmetric and handles reads a lot worse than writes.       ==
==                                                                      ==
== If uncached framebuffer reads are reasonably fast (at least 100 MB/s ==
== or preferably >300 MB/s), then using the shadow framebuffer layer    ==
== is not necessary in Xorg DDX drivers, resulting in a nice overall    ==
== performance improvement. For example, the xf86-video-fbturbo DDX     ==
== uses this trick.                                                     ==
==========================================================================

 NEON read (from framebuffer)                         :     68.6 MB/s (1.9%)
 NEON copy (from framebuffer)                         :     64.9 MB/s (0.8%)
 NEON 2-pass copy (from framebuffer)                  :     64.8 MB/s (1.8%)
 NEON unrolled copy (from framebuffer)                :     65.9 MB/s (0.9%)
 NEON 2-pass unrolled copy (from framebuffer)         :     63.4 MB/s (1.3%)
 VFP copy (from framebuffer)                          :    118.7 MB/s (0.6%)
 VFP 2-pass copy (from framebuffer)                   :    111.3 MB/s (1.5%)
 ARM copy (from framebuffer)                          :     64.2 MB/s
 ARM 2-pass copy (from framebuffer)                   :     64.8 MB/s (2.2%)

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
      2048 :    0.2 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.6 ns 
      8192 :    0.9 ns          /     0.0 ns 
     16384 :    0.0 ns          /     1.2 ns 
     32768 :    0.0 ns          /     0.4 ns 
     65536 :   12.9 ns          /    19.2 ns 
    131072 :   19.3 ns          /    24.7 ns 
    262144 :   26.3 ns          /    29.9 ns 
    524288 :   28.9 ns          /    35.0 ns 
   1048576 :   54.6 ns          /    74.5 ns 
   2097152 :  228.8 ns          /   340.1 ns 
   4194304 :  314.5 ns          /   426.1 ns 
   8388608 :  359.6 ns          /   464.9 ns 
  16777216 :  388.8 ns          /   483.4 ns 
  33554432 :  406.7 ns          /   494.6 ns 
  67108864 :  431.5 ns          /   524.5 ns
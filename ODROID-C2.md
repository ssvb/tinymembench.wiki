<pre>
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

 C copy backwards                                     :   1658.1 MB/s (1.1%)
 C copy backwards (32 byte blocks)                    :   1666.4 MB/s (1.1%)
 C copy backwards (64 byte blocks)                    :   1634.3 MB/s (1.5%)
 C copy                                               :   1752.6 MB/s (0.5%)
 C copy prefetched (32 bytes step)                    :   1237.5 MB/s (0.2%)
 C copy prefetched (64 bytes step)                    :   1416.7 MB/s
 C 2-pass copy                                        :   1517.7 MB/s (0.3%)
 C 2-pass copy prefetched (32 bytes step)             :   1095.7 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    933.9 MB/s (0.7%)
 C fill                                               :   3719.7 MB/s (0.4%)
 C fill (shuffle within 16 byte blocks)               :   3717.7 MB/s (0.5%)
 C fill (shuffle within 32 byte blocks)               :   3712.4 MB/s (0.4%)
 C fill (shuffle within 64 byte blocks)               :   3721.1 MB/s (0.4%)
 ---
 standard memcpy                                      :   1756.9 MB/s (0.3%)
 standard memset                                      :   3723.0 MB/s (0.5%)
 ---
 NEON LDP/STP copy                                    :   1751.7 MB/s (0.3%)
 NEON LD1/ST1 copy                                    :   1755.2 MB/s (0.3%)
 NEON STP fill                                        :   3724.5 MB/s (0.4%)
 NEON STNP fill                                       :   2658.7 MB/s (0.5%)
 ARM LDP/STP copy                                     :   1743.3 MB/s
 ARM STP fill                                         :   3722.7 MB/s (0.4%)
 ARM STNP fill                                        :   2666.9 MB/s (0.4%)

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

 NEON LDP/STP copy (from framebuffer)                 :    221.2 MB/s
 NEON LDP/STP 2-pass copy (from framebuffer)          :    211.9 MB/s (0.1%)
 NEON LD1/ST1 copy (from framebuffer)                 :     58.8 MB/s (0.2%)
 NEON LD1/ST1 2-pass copy (from framebuffer)          :     58.1 MB/s (0.3%)
 ARM LDP/STP copy (from framebuffer)                  :    114.1 MB/s (0.1%)
 ARM LDP/STP 2-pass copy (from framebuffer)           :    111.3 MB/s (0.1%)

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
     65536 :    4.4 ns          /     7.5 ns
    131072 :    6.8 ns          /    10.3 ns
    262144 :    8.0 ns          /    11.6 ns
    524288 :   12.5 ns          /    18.1 ns
   1048576 :   77.6 ns          /   116.8 ns
   2097152 :  108.7 ns          /   147.3 ns
   4194304 :  129.9 ns          /   164.6 ns
   8388608 :  140.7 ns          /   173.0 ns
  16777216 :  147.5 ns          /   178.8 ns
  33554432 :  151.7 ns          /   182.2 ns
  67108864 :  154.3 ns          /   185.2 ns
</pre>
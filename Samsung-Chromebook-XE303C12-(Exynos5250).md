<pre>
Processor       : ARMv7 Processor rev 4 (v7l)
processor       : 0
BogoMIPS        : 1694.10

processor       : 1
BogoMIPS        : 1694.10

Features        : swp half thumb fastmult vfp edsp thumbee neon vfpv3 tls vfpv4 idiva idivt 
CPU implementer : 0x41
CPU architecture: 7
CPU variant     : 0x0
CPU part        : 0xc0f
CPU revision    : 4

Hardware        : SAMSUNG EXYNOS5 (Flattened Device Tree)
Revision        : 0000
Serial          : 0000000000000000
</pre>

<pre>tinymembench v0.4 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :   1415.1 MB/s (0.7%)
 C copy backwards (32 byte blocks)                    :   1463.5 MB/s
 C copy backwards (64 byte blocks)                    :   2547.7 MB/s (0.5%)
 C copy                                               :   2856.3 MB/s (0.2%)
 C copy prefetched (32 bytes step)                    :   3140.5 MB/s
 C copy prefetched (64 bytes step)                    :   3245.3 MB/s
 C 2-pass copy                                        :   1586.7 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   1883.0 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   1947.1 MB/s
 C fill                                               :   6055.9 MB/s (0.4%)
 C fill (shuffle within 16 byte blocks)               :   2074.8 MB/s
 C fill (shuffle within 32 byte blocks)               :   2076.0 MB/s
 C fill (shuffle within 64 byte blocks)               :   2140.5 MB/s
 ---
 standard memcpy                                      :   2535.8 MB/s
 standard memset                                      :   6049.0 MB/s (0.4%)
 ---
 NEON read                                            :   3862.4 MB/s
 NEON read prefetched (32 bytes step)                 :   4618.3 MB/s
 NEON read prefetched (64 bytes step)                 :   4819.5 MB/s
 NEON read 2 data streams                             :   3937.7 MB/s
 NEON read 2 data streams prefetched (32 bytes step)  :   4601.5 MB/s
 NEON read 2 data streams prefetched (64 bytes step)  :   4865.7 MB/s
 NEON copy                                            :   2893.4 MB/s
 NEON copy prefetched (32 bytes step)                 :   3240.7 MB/s
 NEON copy prefetched (64 bytes step)                 :   3254.8 MB/s
 NEON unrolled copy                                   :   2588.8 MB/s
 NEON unrolled copy prefetched (32 bytes step)        :   3476.4 MB/s
 NEON unrolled copy prefetched (64 bytes step)        :   3516.2 MB/s
 NEON copy backwards                                  :   1479.6 MB/s
 NEON copy backwards prefetched (32 bytes step)       :   1641.4 MB/s
 NEON copy backwards prefetched (64 bytes step)       :   1649.4 MB/s
 NEON 2-pass copy                                     :   2354.0 MB/s
 NEON 2-pass copy prefetched (32 bytes step)          :   2647.0 MB/s
 NEON 2-pass copy prefetched (64 bytes step)          :   2663.0 MB/s
 NEON unrolled 2-pass copy                            :   1529.9 MB/s
 NEON unrolled 2-pass copy prefetched (32 bytes step) :   1898.6 MB/s
 NEON unrolled 2-pass copy prefetched (64 bytes step) :   1937.9 MB/s
 NEON fill                                            :   6058.0 MB/s (0.3%)
 NEON fill backwards                                  :   2099.7 MB/s
 VFP copy                                             :   2731.3 MB/s
 VFP 2-pass copy                                      :   1506.3 MB/s
 ARM fill (STRD)                                      :   6059.6 MB/s (0.4%)
 ARM fill (STM with 8 registers)                      :   6050.2 MB/s
 ARM fill (STM with 4 registers)                      :   6060.9 MB/s (0.1%)
 ARM copy prefetched (incr pld)                       :   3180.8 MB/s
 ARM copy prefetched (wrap pld)                       :   3061.7 MB/s
 ARM 2-pass copy prefetched (incr pld)                :   1815.2 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :   1766.1 MB/s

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

 NEON read (from framebuffer)                         :    324.1 MB/s
 NEON copy (from framebuffer)                         :    319.9 MB/s
 NEON 2-pass copy (from framebuffer)                  :    295.1 MB/s
 NEON unrolled copy (from framebuffer)                :    298.1 MB/s
 NEON 2-pass unrolled copy (from framebuffer)         :    287.2 MB/s
 VFP copy (from framebuffer)                          :    521.7 MB/s
 VFP 2-pass copy (from framebuffer)                   :    470.1 MB/s
 ARM copy (from framebuffer)                          :    284.8 MB/s
 ARM 2-pass copy (from framebuffer)                   :    260.9 MB/s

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
     65536 :    5.2 ns          /     7.8 ns 
    131072 :    8.0 ns          /    10.5 ns 
    262144 :   12.5 ns          /    15.6 ns 
    524288 :   14.7 ns          /    18.2 ns 
   1048576 :   21.4 ns          /    29.0 ns 
   2097152 :   74.9 ns          /   109.4 ns 
   4194304 :  109.5 ns          /   149.4 ns 
   8388608 :  127.2 ns          /   169.8 ns 
  16777216 :  136.9 ns          /   182.6 ns 
  33554432 :  150.0 ns          /   204.6 ns 
  67108864 :  159.3 ns          /   221.3 ns 
</pre>
2x 16GB Lexar 6000Mt 26-36-36-68 9800x3D at stock speed,LAVD governor linux 7.1.3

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

 C copy backwards                                     :  69459.8 MB/s (1.6%)
 C copy backwards (32 byte blocks)                    :  69338.5 MB/s
 C copy backwards (64 byte blocks)                    :  69357.9 MB/s
 C copy                                               :  70110.4 MB/s (0.4%)
 C copy prefetched (32 bytes step)                    :  64213.3 MB/s (0.2%)
 C copy prefetched (64 bytes step)                    :  67370.3 MB/s (0.2%)
 C 2-pass copy                                        :  35898.5 MB/s (0.2%)
 C 2-pass copy prefetched (32 bytes step)             :  32681.4 MB/s (0.2%)
 C 2-pass copy prefetched (64 bytes step)             :  34269.1 MB/s (0.3%)
 C fill                                               :  83524.2 MB/s
 C fill (shuffle within 16 byte blocks)               :  83488.5 MB/s
 C fill (shuffle within 32 byte blocks)               :  83722.2 MB/s (0.1%)
 C fill (shuffle within 64 byte blocks)               :  83746.4 MB/s (0.2%)
 ---
 standard memcpy                                      :  81381.2 MB/s (0.1%)
 standard memset                                      : 156460.7 MB/s
 ---
 MOVSB copy                                           :  33554.4 MB/s (0.3%)
 MOVSD copy                                           :  33554.8 MB/s
 SSE2 copy                                            :  80889.3 MB/s (0.1%)
 SSE2 nontemporal copy                                :  32028.6 MB/s
 SSE2 copy prefetched (32 bytes step)                 :  81259.1 MB/s (2.5%)
 SSE2 copy prefetched (64 bytes step)                 :  81804.8 MB/s (2.5%)
 SSE2 nontemporal copy prefetched (32 bytes step)     :  31983.7 MB/s
 SSE2 nontemporal copy prefetched (64 bytes step)     :  31989.9 MB/s
 SSE2 2-pass copy                                     :  54546.2 MB/s
 SSE2 2-pass copy prefetched (32 bytes step)          :  47916.4 MB/s (0.3%)
 SSE2 2-pass copy prefetched (64 bytes step)          :  51532.9 MB/s (0.4%)
 SSE2 2-pass nontemporal copy                         :   6975.7 MB/s (0.2%)
 SSE2 fill                                            : 162148.8 MB/s (0.2%)
 SSE2 nontemporal fill                                :  33461.9 MB/s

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

 MOVSD copy (from framebuffer)                        :  79852.1 MB/s (0.2%)
 MOVSD 2-pass copy (from framebuffer)                 :  66312.5 MB/s (0.2%)
 SSE2 copy (from framebuffer)                         :  77814.5 MB/s (0.2%)
 SSE2 2-pass copy (from framebuffer)                  :  55169.2 MB/s (0.2%)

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
     65536 :    0.5 ns          /     0.8 ns 
    131072 :    1.2 ns          /     1.6 ns 
    262144 :    1.6 ns          /     1.8 ns 
    524288 :    2.1 ns          /     2.4 ns 
   1048576 :    3.4 ns          /     4.0 ns 
   2097152 :    6.7 ns          /     8.8 ns 
   4194304 :    8.8 ns          /    10.4 ns 
   8388608 :    9.7 ns          /    10.9 ns 
  16777216 :   10.2 ns          /    11.1 ns 
  33554432 :   13.7 ns          /    15.7 ns 
  67108864 :   16.2 ns          /    18.3 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    0.5 ns          /     0.8 ns 
    131072 :    1.2 ns          /     1.6 ns 
    262144 :    1.6 ns          /     1.8 ns 
    524288 :    1.7 ns          /     1.9 ns 
   1048576 :    1.9 ns          /     2.1 ns 
   2097152 :    5.6 ns          /     7.6 ns 
   4194304 :    7.5 ns          /     9.2 ns 
   8388608 :    8.4 ns          /     9.7 ns 
  16777216 :    8.9 ns          /     9.8 ns 
  33554432 :    9.2 ns          /     9.9 ns 
  67108864 :    9.2 ns          /     9.9 ns 

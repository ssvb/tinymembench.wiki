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

 C copy backwards                                     :  12043.5 MB/s (6.2%)
 C copy backwards (32 byte blocks)                    :  12191.6 MB/s (4.4%)
 C copy backwards (64 byte blocks)                    :  12231.7 MB/s (1.2%)
 C copy                                               :  12509.2 MB/s (1.9%)
 C copy prefetched (32 bytes step)                    :  11954.1 MB/s (1.8%)
 C copy prefetched (64 bytes step)                    :  12223.8 MB/s (0.2%)
 C 2-pass copy                                        :  10070.5 MB/s (0.2%)
 C 2-pass copy prefetched (32 bytes step)             :   6115.6 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   6466.5 MB/s (0.6%)
 C fill                                               :  32546.8 MB/s
 C fill (shuffle within 16 byte blocks)               :  32688.8 MB/s (0.7%)
 C fill (shuffle within 32 byte blocks)               :  32884.3 MB/s (0.4%)
 C fill (shuffle within 64 byte blocks)               :  32712.3 MB/s (1.0%)
 ---
 standard memcpy                                      :  26642.5 MB/s (3.3%)
 standard memset                                      :  51366.1 MB/s
 ---
 MOVSB copy                                           :   5549.3 MB/s (10.6%)
 MOVSD copy                                           :   3903.7 MB/s (2.8%)
 SSE2 copy                                            :  13868.6 MB/s (5.7%)
 SSE2 nontemporal copy                                :  16053.2 MB/s (0.6%)
 SSE2 copy prefetched (32 bytes step)                 :  13476.5 MB/s (3.3%)
 SSE2 copy prefetched (64 bytes step)                 :  12475.5 MB/s (9.7%)
 SSE2 nontemporal copy prefetched (32 bytes step)     :  13412.5 MB/s (0.3%)
 SSE2 nontemporal copy prefetched (64 bytes step)     :   8824.8 MB/s (0.5%)
 SSE2 2-pass copy                                     :   7956.3 MB/s (4.5%)
 SSE2 2-pass copy prefetched (32 bytes step)          :   6665.8 MB/s (3.1%)
 SSE2 2-pass copy prefetched (64 bytes step)          :   5120.2 MB/s (0.3%)
 SSE2 2-pass nontemporal copy                         :    779.6 MB/s (2.5%)
 SSE2 fill                                            :  36307.5 MB/s (8.2%)
 SSE2 nontemporal fill                                :  51311.3 MB/s (0.4%)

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

 MOVSD copy (from framebuffer)                        :    233.5 MB/s (1.5%)
 MOVSD 2-pass copy (from framebuffer)                 :    231.5 MB/s (0.8%)
 SSE2 copy (from framebuffer)                         :     62.6 MB/s (0.8%)
 SSE2 2-pass copy (from framebuffer)                  :     62.6 MB/s (0.8%)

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
     65536 :    0.3 ns          /     0.5 ns 
    131072 :    0.7 ns          /     0.9 ns 
    262144 :    1.3 ns          /     1.6 ns 
    524288 :    1.9 ns          /     2.2 ns 
   1048576 :    2.9 ns          /     3.3 ns 
   2097152 :    3.4 ns          /     3.6 ns 
   4194304 :    6.8 ns          /     8.9 ns 
   8388608 :   11.8 ns          /    14.6 ns 
  16777216 :   16.7 ns          /    20.7 ns 
  33554432 :   62.7 ns          /    85.0 ns 
  67108864 :  241.5 ns          /   323.4 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    0.3 ns          /     0.4 ns 
    131072 :    0.7 ns          /     0.9 ns 
    262144 :    1.2 ns          /     1.6 ns 
    524288 :    1.8 ns          /     2.2 ns 
   1048576 :    2.1 ns          /     2.3 ns 
   2097152 :    2.3 ns          /     2.4 ns 
   4194304 :    5.8 ns          /     8.3 ns 
   8388608 :   11.0 ns          /    15.0 ns 
  16777216 :   13.7 ns          /    17.3 ns 
  33554432 :   33.7 ns          /    41.4 ns 
  67108864 :  196.6 ns          /   273.8 ns 
```

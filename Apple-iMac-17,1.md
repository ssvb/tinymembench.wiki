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

 C copy backwards                                     :   7338.4 MB/s (6.2%)
 C copy backwards (32 byte blocks)                    :   7442.2 MB/s (2.2%)
 C copy backwards (64 byte blocks)                    :   7330.4 MB/s (5.1%)
 C copy                                               :   7762.9 MB/s (1.9%)
 C copy prefetched (32 bytes step)                    :   7610.5 MB/s (2.7%)
 C copy prefetched (64 bytes step)                    :   7636.8 MB/s (4.9%)
 C 2-pass copy                                        :   6554.7 MB/s (5.3%)
 C 2-pass copy prefetched (32 bytes step)             :   6016.4 MB/s (5.0%)
 C 2-pass copy prefetched (64 bytes step)             :   6099.6 MB/s (6.8%)
 C fill                                               :  12382.8 MB/s (6.2%)
 C fill (shuffle within 16 byte blocks)               :  12744.4 MB/s (5.8%)
 C fill (shuffle within 32 byte blocks)               :  12782.8 MB/s (5.2%)
 C fill (shuffle within 64 byte blocks)               :  12994.3 MB/s (3.6%)
 ---
 standard memcpy                                      :  11556.8 MB/s (2.1%)
 standard memset                                      :  26258.8 MB/s (2.6%)
 ---
 MOVSB copy                                           :   9186.8 MB/s (1.2%)
 MOVSD copy                                           :   9126.6 MB/s (1.4%)
 SSE2 copy                                            :   8027.2 MB/s (3.0%)
 SSE2 nontemporal copy                                :  11154.9 MB/s (3.9%)
 SSE2 copy prefetched (32 bytes step)                 :   7730.5 MB/s (4.2%)
 SSE2 copy prefetched (64 bytes step)                 :   7810.9 MB/s (3.6%)
 SSE2 nontemporal copy prefetched (32 bytes step)     :  10955.6 MB/s (2.7%)
 SSE2 nontemporal copy prefetched (64 bytes step)     :  11389.0 MB/s (4.7%)
 SSE2 2-pass copy                                     :   7133.0 MB/s (6.5%)
 SSE2 2-pass copy prefetched (32 bytes step)          :   6799.7 MB/s (4.2%)
 SSE2 2-pass copy prefetched (64 bytes step)          :   6558.8 MB/s (5.9%)
 SSE2 2-pass nontemporal copy                         :   5767.7 MB/s (4.7%)
 SSE2 fill                                            :  12939.6 MB/s (7.4%)
 SSE2 nontemporal fill                                :  26953.9 MB/s (3.4%)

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

 MOVSD copy (from framebuffer)                        :     54.6 MB/s (8.4%)
 MOVSD 2-pass copy (from framebuffer)                 :     53.0 MB/s (3.1%)
 SSE2 copy (from framebuffer)                         :     30.3 MB/s (4.1%)
 SSE2 2-pass copy (from framebuffer)                  :     30.4 MB/s (5.9%)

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
     65536 :    0.7 ns          /     1.1 ns 
    131072 :    1.3 ns          /     1.5 ns 
    262144 :    2.9 ns          /     3.9 ns 
    524288 :    6.6 ns          /     8.4 ns 
   1048576 :    8.7 ns          /    10.3 ns 
   2097152 :   10.4 ns          /    11.2 ns 
   4194304 :   13.7 ns          /    14.5 ns 
   8388608 :   31.7 ns          /    44.5 ns 
  16777216 :   52.3 ns          /    69.1 ns 
  33554432 :   66.0 ns          /    78.9 ns 
  67108864 :   71.6 ns          /    83.6 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.1 ns          /     0.1 ns 
      2048 :    0.1 ns          /     0.2 ns 
      4096 :    0.2 ns          /     0.1 ns 
      8192 :    0.3 ns          /     0.4 ns 
     16384 :    0.3 ns          /     0.1 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    1.1 ns          /     1.5 ns 
    131072 :    1.5 ns          /     1.9 ns 
    262144 :    1.8 ns          /     2.0 ns 
    524288 :    5.3 ns          /     7.1 ns 
   1048576 :    7.0 ns          /     8.4 ns 
   2097152 :    7.9 ns          /     8.9 ns 
   4194304 :    8.6 ns          /     9.3 ns 
   8388608 :   27.6 ns          /    41.9 ns 
  16777216 :   46.5 ns          /    64.3 ns 
  33554432 :   56.1 ns          /    70.7 ns 
  67108864 :   60.7 ns          /    73.4 ns 
```
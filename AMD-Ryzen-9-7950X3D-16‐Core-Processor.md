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

 C copy backwards                                     :  42995.6 MB/s (0.5%)
 C copy backwards (32 byte blocks)                    :  41965.6 MB/s
 C copy backwards (64 byte blocks)                    :  41955.8 MB/s (0.1%)
 C copy                                               :  42819.9 MB/s (0.1%)
 C copy prefetched (32 bytes step)                    :  37836.9 MB/s
 C copy prefetched (64 bytes step)                    :  38930.2 MB/s
 C 2-pass copy                                        :  24568.1 MB/s
 C 2-pass copy prefetched (32 bytes step)             :  21764.8 MB/s
 C 2-pass copy prefetched (64 bytes step)             :  22778.4 MB/s
 C fill                                               :  77283.5 MB/s
 C fill (shuffle within 16 byte blocks)               :  77865.9 MB/s
 C fill (shuffle within 32 byte blocks)               :  77894.1 MB/s
 C fill (shuffle within 64 byte blocks)               :  62927.8 MB/s
 ---
 standard memcpy                                      :  28683.1 MB/s
 standard memset                                      :  28706.1 MB/s
 ---
 MOVSB copy                                           :  28697.0 MB/s
 MOVSD copy                                           :  28688.1 MB/s
 SSE2 copy                                            :  56324.0 MB/s (0.3%)
 SSE2 nontemporal copy                                :  28685.2 MB/s
 SSE2 copy prefetched (32 bytes step)                 :  53633.7 MB/s (0.4%)
 SSE2 copy prefetched (64 bytes step)                 :  54698.8 MB/s (0.1%)
 SSE2 nontemporal copy prefetched (32 bytes step)     :  28677.4 MB/s
 SSE2 nontemporal copy prefetched (64 bytes step)     :  28674.5 MB/s
 SSE2 2-pass copy                                     :  37341.8 MB/s (0.2%)
 SSE2 2-pass copy prefetched (32 bytes step)          :  33976.6 MB/s
 SSE2 2-pass copy prefetched (64 bytes step)          :  34506.7 MB/s
 SSE2 2-pass nontemporal copy                         :   4568.6 MB/s
 SSE2 fill                                            :  79194.6 MB/s
 SSE2 nontemporal fill                                :  28703.9 MB/s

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

 MOVSD copy (from framebuffer)                        :     16.8 MB/s
 MOVSD 2-pass copy (from framebuffer)                 :     16.8 MB/s
 SSE2 copy (from framebuffer)                         :     10.6 MB/s
 SSE2 2-pass copy (from framebuffer)                  :     10.6 MB/s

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
     65536 :    1.0 ns          /     1.4 ns 
    131072 :    1.4 ns          /     1.8 ns 
    262144 :    1.7 ns          /     1.9 ns 
    524288 :    2.5 ns          /     2.9 ns 
   1048576 :    3.6 ns          /     4.5 ns 
   2097152 :    7.1 ns          /     9.2 ns 
   4194304 :    9.1 ns          /    10.9 ns 
   8388608 :   10.1 ns          /    11.5 ns 
  16777216 :   11.6 ns          /    13.2 ns 
  33554432 :   13.6 ns          /    15.4 ns 
  67108864 :   16.1 ns          /    18.8 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    1.0 ns          /     1.4 ns 
    131072 :    1.5 ns          /     1.8 ns 
    262144 :    1.7 ns          /     1.9 ns 
    524288 :    1.8 ns          /     1.9 ns 
   1048576 :    2.0 ns          /     2.0 ns 
   2097152 :    5.8 ns          /     7.8 ns 
   4194304 :    7.7 ns          /     9.5 ns 
   8388608 :    8.7 ns          /    10.0 ns 
  16777216 :    9.1 ns          /    10.2 ns 
  33554432 :    9.4 ns          /    10.3 ns 
  67108864 :    9.6 ns          /    10.4 ns 
```
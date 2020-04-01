```
cat /proc/cpuinfo 
processor	: 0
BogoMIPS	: 48.00
Features	: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

processor	: 1
BogoMIPS	: 48.00
Features	: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

processor	: 2
BogoMIPS	: 48.00
Features	: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

processor	: 3
BogoMIPS	: 48.00
Features	: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

processor	: 4
BogoMIPS	: 48.00
Features	: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd08
CPU revision	: 2

processor	: 5
BogoMIPS	: 48.00
Features	: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd08
CPU revision	: 2
```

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

 C copy backwards                                     :   3188.3 MB/s
 C copy backwards (32 byte blocks)                    :   3189.7 MB/s (0.7%)
 C copy backwards (64 byte blocks)                    :   3191.3 MB/s
 C copy                                               :   3209.2 MB/s
 C copy prefetched (32 bytes step)                    :   3215.2 MB/s
 C copy prefetched (64 bytes step)                    :   3215.2 MB/s
 C 2-pass copy                                        :   3027.2 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   3024.2 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   3024.6 MB/s
 C fill                                               :   7495.9 MB/s (0.3%)
 C fill (shuffle within 16 byte blocks)               :   7510.3 MB/s
 C fill (shuffle within 32 byte blocks)               :   7522.8 MB/s
 C fill (shuffle within 64 byte blocks)               :   7539.6 MB/s
 ---
 standard memcpy                                      :   3209.1 MB/s
 standard memset                                      :   7501.3 MB/s (0.3%)
 ---
 NEON LDP/STP copy                                    :   3211.6 MB/s (0.8%)
 NEON LDP/STP copy pldl2strm (32 bytes step)          :   3215.4 MB/s
 NEON LDP/STP copy pldl2strm (64 bytes step)          :   3215.8 MB/s
 NEON LDP/STP copy pldl1keep (32 bytes step)          :   3214.4 MB/s
 NEON LDP/STP copy pldl1keep (64 bytes step)          :   3213.6 MB/s
 NEON LD1/ST1 copy                                    :   3211.5 MB/s
 NEON STP fill                                        :   7498.1 MB/s (0.3%)
 NEON STNP fill                                       :   7506.7 MB/s
 ARM LDP/STP copy                                     :   3211.3 MB/s
 ARM STP fill                                         :   7445.9 MB/s
 ARM STNP fill                                        :   7462.0 MB/s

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

 NEON LDP/STP copy (from framebuffer)                 :    633.7 MB/s (0.6%)
 NEON LDP/STP 2-pass copy (from framebuffer)          :    605.6 MB/s
 NEON LD1/ST1 copy (from framebuffer)                 :    722.9 MB/s
 NEON LD1/ST1 2-pass copy (from framebuffer)          :    661.2 MB/s
 ARM LDP/STP copy (from framebuffer)                  :    449.6 MB/s
 ARM LDP/STP 2-pass copy (from framebuffer)           :    465.0 MB/s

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
     65536 :    4.0 ns          /     6.4 ns 
    131072 :    6.1 ns          /     8.7 ns 
    262144 :    8.9 ns          /    11.5 ns 
    524288 :   10.3 ns          /    13.2 ns 
   1048576 :   15.2 ns          /    22.1 ns 
   2097152 :  104.3 ns          /   158.9 ns 
   4194304 :  146.6 ns          /   198.4 ns 
   8388608 :  173.5 ns          /   220.8 ns 
  16777216 :  188.2 ns          /   231.1 ns 
  33554432 :  193.6 ns          /   234.6 ns 
  67108864 :  205.7 ns          /   250.1 ns 
```
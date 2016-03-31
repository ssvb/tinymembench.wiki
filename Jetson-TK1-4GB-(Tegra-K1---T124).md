'''
processor	: 0
model name	: ARMv7 Processor rev 3 (v7l)
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x3
CPU part	: 0xc0f
CPU revision	: 3

processor	: 1
model name	: ARMv7 Processor rev 3 (v7l)
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x3
CPU part	: 0xc0f
CPU revision	: 3

processor	: 2
model name	: ARMv7 Processor rev 3 (v7l)
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x3
CPU part	: 0xc0f
CPU revision	: 3

processor	: 3
model name	: ARMv7 Processor rev 3 (v7l)
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x3
CPU part	: 0xc0f
CPU revision	: 3

Hardware	: jetson-tk1
Revision	: 0000
Serial		: 0177000003450000
Processor	: ARMv7 Processor rev 3 (v7l)
'''

'''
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

 C copy backwards                                     :   1560.8 MB/s (0.1%)
 C copy backwards (32 byte blocks)                    :   1547.7 MB/s
 C copy backwards (64 byte blocks)                    :   2782.1 MB/s
 C copy                                               :   2946.1 MB/s
 C copy prefetched (32 bytes step)                    :   3348.7 MB/s
 C copy prefetched (64 bytes step)                    :   3365.7 MB/s
 C 2-pass copy                                        :   2071.7 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   2276.5 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   2282.5 MB/s (0.1%)
 C fill                                               :  12204.9 MB/s (0.6%)
 C fill (shuffle within 16 byte blocks)               :   3179.4 MB/s (0.1%)
 C fill (shuffle within 32 byte blocks)               :   3179.8 MB/s
 C fill (shuffle within 64 byte blocks)               :   3189.1 MB/s
 ---
 standard memcpy                                      :   2276.8 MB/s
 standard memset                                      :  12126.3 MB/s (0.6%)
 ---
 NEON read                                            :   3268.0 MB/s (0.1%)
 NEON read prefetched (32 bytes step)                 :   4469.3 MB/s
 NEON read prefetched (64 bytes step)                 :   4471.1 MB/s
 NEON read 2 data streams                             :   3298.4 MB/s
 NEON read 2 data streams prefetched (32 bytes step)  :   4511.7 MB/s
 NEON read 2 data streams prefetched (64 bytes step)  :   4510.7 MB/s
 NEON copy                                            :   2941.3 MB/s
 NEON copy prefetched (32 bytes step)                 :   3382.1 MB/s
 NEON copy prefetched (64 bytes step)                 :   3385.3 MB/s
 NEON unrolled copy                                   :   2605.8 MB/s
 NEON unrolled copy prefetched (32 bytes step)        :   3431.2 MB/s
 NEON unrolled copy prefetched (64 bytes step)        :   3460.4 MB/s
 NEON copy backwards                                  :   1589.6 MB/s
 NEON copy backwards prefetched (32 bytes step)       :   1833.8 MB/s
 NEON copy backwards prefetched (64 bytes step)       :   1834.9 MB/s
 NEON 2-pass copy                                     :   2661.9 MB/s
 NEON 2-pass copy prefetched (32 bytes step)          :   3057.3 MB/s
 NEON 2-pass copy prefetched (64 bytes step)          :   3068.7 MB/s
 NEON unrolled 2-pass copy                            :   1985.5 MB/s (1.1%)
 NEON unrolled 2-pass copy prefetched (32 bytes step) :   2376.1 MB/s (0.4%)
 NEON unrolled 2-pass copy prefetched (64 bytes step) :   2328.2 MB/s (0.2%)
 NEON fill                                            :  12204.1 MB/s (0.6%)
 NEON fill backwards                                  :   3168.6 MB/s (0.1%)
 VFP copy                                             :   2600.0 MB/s
 VFP 2-pass copy                                      :   1922.4 MB/s
 ARM fill (STRD)                                      :  12203.4 MB/s (0.6%)
 ARM fill (STM with 8 registers)                      :  12200.9 MB/s
 ARM fill (STM with 4 registers)                      :  12201.6 MB/s
 ARM copy prefetched (incr pld)                       :   3369.4 MB/s
 ARM copy prefetched (wrap pld)                       :   3286.3 MB/s
 ARM 2-pass copy prefetched (incr pld)                :   2278.7 MB/s
 ARM 2-pass copy prefetched (wrap pld)                :   2246.5 MB/s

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

 NEON read (from framebuffer)                         :    453.9 MB/s
 NEON copy (from framebuffer)                         :    459.0 MB/s
 NEON 2-pass copy (from framebuffer)                  :    434.0 MB/s
 NEON unrolled copy (from framebuffer)                :    448.9 MB/s
 NEON 2-pass unrolled copy (from framebuffer)         :    411.7 MB/s (0.4%)
 VFP copy (from framebuffer)                          :    450.7 MB/s
 VFP 2-pass copy (from framebuffer)                   :    406.3 MB/s
 ARM copy (from framebuffer)                          :    418.0 MB/s
 ARM 2-pass copy (from framebuffer)                   :    384.2 MB/s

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
     32768 :    0.0 ns          /     0.1 ns 
     65536 :    4.0 ns          /     6.2 ns 
    131072 :    6.2 ns          /     8.1 ns 
    262144 :    8.7 ns          /    10.6 ns 
    524288 :    9.9 ns          /    12.1 ns 
   1048576 :   10.8 ns          /    12.9 ns 
   2097152 :   20.6 ns          /    30.2 ns 
   4194304 :   75.5 ns          /   113.2 ns 
   8388608 :  105.9 ns          /   144.9 ns 
  16777216 :  121.8 ns          /   159.2 ns 
  33554432 :  130.8 ns          /   168.2 ns 
  67108864 :  142.5 ns          /   187.9 ns 
'''
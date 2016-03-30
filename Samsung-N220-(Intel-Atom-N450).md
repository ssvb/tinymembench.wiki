<pre>
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 28
model name      : Intel(R) Atom(TM) CPU N450   @ 1.66GHz
stepping        : 10
microcode       : 0x105
cpu MHz         : 1667.000
cache size      : 512 KB
physical id     : 0
siblings        : 2
core id         : 0
cpu cores       : 1
apicid          : 0
initial apicid  : 0
fpu             : yes
fpu_exception   : yes
cpuid level     : 10
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx lm constant_tsc arch_perfmon pebs bts rep_good nopl aperfmperf pni dtes64 monitor ds_cpl est tm2 ssse3 cx16 xtpr pdcm movbe lahf_lm dts
bogomips        : 3325.12
clflush size    : 64
cache_alignment : 64
address sizes   : 32 bits physical, 48 bits virtual
power management:

processor       : 1
vendor_id       : GenuineIntel
cpu family      : 6
model           : 28
model name      : Intel(R) Atom(TM) CPU N450   @ 1.66GHz
stepping        : 10
microcode       : 0x105
cpu MHz         : 1667.000
cache size      : 512 KB
physical id     : 0
siblings        : 2
core id         : 0
cpu cores       : 1
apicid          : 1
initial apicid  : 1
fpu             : yes
fpu_exception   : yes
cpuid level     : 10
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx lm constant_tsc arch_perfmon pebs bts rep_good nopl aperfmperf pni dtes64 monitor ds_cpl est tm2 ssse3 cx16 xtpr pdcm movbe lahf_lm dts
bogomips        : 3325.12
clflush size    : 64
cache_alignment : 64
address sizes   : 32 bits physical, 48 bits virtual
power management:
</pre>

<pre>
tinymembench v0.4 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :   1197.1 MB/s
 C copy backwards (32 byte blocks)                    :   1196.3 MB/s
 C copy backwards (64 byte blocks)                    :   1196.5 MB/s
 C copy                                               :   1195.6 MB/s
 C copy prefetched (32 bytes step)                    :   1015.3 MB/s
 C copy prefetched (64 bytes step)                    :   1019.8 MB/s
 C 2-pass copy                                        :   1216.6 MB/s
 C 2-pass copy prefetched (32 bytes step)             :    881.9 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    886.0 MB/s
 C fill                                               :   1552.9 MB/s
 C fill (shuffle within 16 byte blocks)               :   1553.6 MB/s (0.1%)
 C fill (shuffle within 32 byte blocks)               :   1554.5 MB/s
 C fill (shuffle within 64 byte blocks)               :   1553.3 MB/s
 ---
 standard memcpy                                      :   1664.4 MB/s (0.2%)
 standard memset                                      :   3032.9 MB/s
 ---
 MOVSB copy                                           :   1045.0 MB/s
 MOVSD copy                                           :   1045.3 MB/s
 SSE2 copy                                            :   1193.0 MB/s
 SSE2 nontemporal copy                                :   1602.2 MB/s
 SSE2 copy prefetched (32 bytes step)                 :   1083.8 MB/s
 SSE2 copy prefetched (64 bytes step)                 :   1084.9 MB/s
 SSE2 nontemporal copy prefetched (32 bytes step)     :   1471.4 MB/s (0.3%)
 SSE2 nontemporal copy prefetched (64 bytes step)     :   1457.4 MB/s (0.5%)
 SSE2 2-pass copy                                     :   1210.9 MB/s
 SSE2 2-pass copy prefetched (32 bytes step)          :    993.7 MB/s
 SSE2 2-pass copy prefetched (64 bytes step)          :    995.6 MB/s
 SSE2 2-pass nontemporal copy                         :    802.4 MB/s (0.4%)
 SSE2 fill                                            :   1554.0 MB/s
 SSE2 nontemporal fill                                :   3033.4 MB/s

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

 MOVSD copy (from framebuffer)                        :    102.3 MB/s (0.4%)
 MOVSD 2-pass copy (from framebuffer)                 :     97.7 MB/s
 SSE2 copy (from framebuffer)                         :    102.4 MB/s (0.2%)
 SSE2 2-pass copy (from framebuffer)                  :     98.9 MB/s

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
     32768 :    1.8 ns          /     3.6 ns 
     65536 :    4.5 ns          /     9.1 ns 
    131072 :    8.0 ns          /    16.0 ns 
    262144 :    9.8 ns          /    19.5 ns 
    524288 :   16.7 ns          /    33.1 ns 
   1048576 :   72.9 ns          /   145.3 ns 
   2097152 :  101.6 ns          /   200.9 ns 
   4194304 :  117.1 ns          /   230.8 ns 
   8388608 :  125.8 ns          /   247.9 ns 
  16777216 :  131.5 ns          /   259.8 ns 
  33554432 :  140.2 ns          /   277.1 ns 
  67108864 :  169.5 ns          /   336.6 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    1.8 ns          /     3.6 ns 
     65536 :    4.5 ns          /     9.1 ns 
    131072 :    8.0 ns          /    16.0 ns 
    262144 :    9.8 ns          /    19.5 ns 
    524288 :   11.2 ns          /    22.4 ns 
   1048576 :   64.7 ns          /   130.0 ns 
   2097152 :   91.2 ns          /   182.1 ns 
   4194304 :  104.2 ns          /   207.1 ns 
   8388608 :  110.5 ns          /   219.2 ns 
  16777216 :  113.7 ns          /   225.2 ns 
  33554432 :  124.6 ns          /   250.3 ns 
  67108864 :  129.9 ns          /   263.4 ns 
</pre>
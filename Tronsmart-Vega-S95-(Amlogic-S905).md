<pre>
processor	: 0
BogoMIPS	: 2.00
Features	: fp asimd crc32
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

processor	: 1
BogoMIPS	: 2.00
Features	: fp asimd crc32
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

processor	: 2
BogoMIPS	: 2.00
Features	: fp asimd crc32
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

processor	: 3
BogoMIPS	: 2.00
Features	: fp asimd crc32
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

Hardware	: Amlogic
Revision	: 020b
</pre>

<pre>
cpufrequtils 008: cpufreq-info (C) Dominik Brodowski 2004-2009
Report errors and bugs to cpufreq@vger.kernel.org, please.
analyzing CPU 0:
  driver: meson_cpufreq
  CPUs which run at the same hardware frequency: 0 1 2 3
  CPUs which need to have their frequency coordinated by software: 0 1 2 3
  maximum transition latency: 200 us.
  hardware limits: 100.0 MHz - 1.54 GHz
  available frequency steps: 100.0 MHz, 250 MHz, 500 MHz, 1000 MHz, 1.30 GHz, 1.54 GHz
  available cpufreq governors: hotplug, interactive, conservative, ondemand, userspace, powersave, performance
  current policy: frequency should be within 100.0 MHz and 1.54 GHz.
                  The governor "performance" may decide which speed to use
                  within this range.
  current CPU frequency is 1.54 GHz (asserted by call to hardware).
  cpufreq stats: 100.0 MHz:14.88%, 250 MHz:8.11%, 500 MHz:15.17%, 1000 MHz:0.94%, 1.30 GHz:0.25%, 1.54 GHz:60.64%  (1882)
[...]
</pre>

<pre>
$ echo 1 | sudo tee /sys/devices/platform/meson-fb/graphics/fb0/blank
</pre>

AArch64:
<pre>
$ CFLAGS=-mcpu=cortex-a53 make
$ ./tinymembench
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

 C copy backwards                                     :   1669.3 MB/s (1.8%)
 C copy backwards (32 byte blocks)                    :   1724.0 MB/s (1.0%)
 C copy backwards (64 byte blocks)                    :   1749.5 MB/s (2.3%)
 C copy                                               :   1750.8 MB/s (1.8%)
 C copy prefetched (32 bytes step)                    :   1242.5 MB/s
 C copy prefetched (64 bytes step)                    :   1342.8 MB/s
 C 2-pass copy                                        :   1510.8 MB/s
 C 2-pass copy prefetched (32 bytes step)             :    988.1 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    556.0 MB/s (0.4%)
 C fill                                               :   3742.5 MB/s
 C fill (shuffle within 16 byte blocks)               :   3742.5 MB/s
 C fill (shuffle within 32 byte blocks)               :   3742.8 MB/s
 C fill (shuffle within 64 byte blocks)               :   3742.4 MB/s
 ---
 standard memcpy                                      :   1770.9 MB/s
 standard memset                                      :   3743.8 MB/s
 ---
 NEON LDP/STP copy                                    :   1761.2 MB/s (0.3%)
 NEON LDP/STP copy pldl2strm (32 bytes step)          :   1102.2 MB/s (0.5%)
 NEON LDP/STP copy pldl2strm (64 bytes step)          :   1371.1 MB/s
 NEON LDP/STP copy pldl1keep (32 bytes step)          :   2177.3 MB/s
 NEON LDP/STP copy pldl1keep (64 bytes step)          :   2179.0 MB/s
 NEON LD1/ST1 copy                                    :   1764.5 MB/s (0.2%)
 NEON STP fill                                        :   3744.1 MB/s
 NEON STNP fill                                       :   2721.3 MB/s (0.2%)
 ARM LDP/STP copy                                     :   1741.6 MB/s
 ARM STP fill                                         :   3744.1 MB/s
 ARM STNP fill                                        :   2721.9 MB/s (0.3%)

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

 NEON LDP/STP copy (from framebuffer)                 :    222.6 MB/s
 NEON LDP/STP 2-pass copy (from framebuffer)          :    212.7 MB/s
 NEON LD1/ST1 copy (from framebuffer)                 :     58.9 MB/s
 NEON LD1/ST1 2-pass copy (from framebuffer)          :     58.2 MB/s
 ARM LDP/STP copy (from framebuffer)                  :    114.4 MB/s
 ARM LDP/STP 2-pass copy (from framebuffer)           :    111.7 MB/s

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
     65536 :    4.4 ns          /     7.4 ns 
    131072 :    6.8 ns          /    10.2 ns 
    262144 :    8.0 ns          /    11.3 ns 
    524288 :   10.4 ns          /    15.1 ns 
   1048576 :   73.8 ns          /   112.7 ns 
   2097152 :  105.6 ns          /   144.6 ns 
   4194304 :  127.7 ns          /   160.4 ns 
   8388608 :  139.4 ns          /   166.7 ns 
  16777216 :  146.8 ns          /   172.2 ns 
  33554432 :  151.3 ns          /   176.8 ns 
  67108864 :  154.0 ns          /   176.5 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    4.4 ns          /     7.5 ns 
    131072 :    6.8 ns          /    10.4 ns 
    262144 :    8.0 ns          /    11.3 ns 
    524288 :   10.4 ns          /    15.1 ns 
   1048576 :   73.8 ns          /   112.7 ns 
   2097152 :  105.5 ns          /   144.5 ns 
   4194304 :  121.9 ns          /   155.8 ns 
   8388608 :  130.2 ns          /   160.2 ns 
  16777216 :  134.2 ns          /   162.1 ns 
  33554432 :  136.2 ns          /   157.0 ns 
  67108864 :  137.3 ns          /   158.2 ns 
</pre>

AArch32:
<pre>
$ CC=arm-linux-gnueabihf-gcc CFLAGS="-mcpu=cortex-a53 -mfpu=neon-fp-armv8" make
$ ./tinymembench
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

 C copy backwards                                     :   1673.9 MB/s (1.2%)
 C copy backwards (32 byte blocks)                    :   1709.7 MB/s (1.7%)
 C copy backwards (64 byte blocks)                    :   1719.7 MB/s (1.3%)
 C copy                                               :   1684.9 MB/s (1.7%)
 C copy prefetched (32 bytes step)                    :   1878.9 MB/s
 C copy prefetched (64 bytes step)                    :   1877.6 MB/s
 C 2-pass copy                                        :   1426.1 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   1520.0 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   1542.7 MB/s
 C fill                                               :   3730.4 MB/s
 C fill (shuffle within 16 byte blocks)               :   3730.2 MB/s
 C fill (shuffle within 32 byte blocks)               :   3730.3 MB/s
 C fill (shuffle within 64 byte blocks)               :   3730.4 MB/s
 ---
 standard memcpy                                      :   1763.1 MB/s (0.9%)
 standard memset                                      :   3706.2 MB/s
 ---
 ARM fill (STM with 8 registers)                      :   3728.5 MB/s
 ARM fill (STM with 4 registers)                      :   3724.7 MB/s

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
     65536 :    4.4 ns          /     7.5 ns 
    131072 :    6.8 ns          /    10.4 ns 
    262144 :    8.1 ns          /    11.7 ns 
    524288 :   10.7 ns          /    15.6 ns 
   1048576 :   74.5 ns          /   113.6 ns 
   2097152 :  106.4 ns          /   145.6 ns 
   4194304 :  128.5 ns          /   159.1 ns 
   8388608 :  140.3 ns          /   168.1 ns 
  16777216 :  147.7 ns          /   172.7 ns 
  33554432 :  152.2 ns          /   176.1 ns 
  67108864 :  154.9 ns          /   177.9 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    4.4 ns          /     7.5 ns 
    131072 :    6.8 ns          /    10.3 ns 
    262144 :    8.0 ns          /    11.4 ns 
    524288 :   10.4 ns          /    15.2 ns 
   1048576 :   73.8 ns          /   112.7 ns 
   2097152 :  105.6 ns          /   144.5 ns 
   4194304 :  122.0 ns          /   151.3 ns 
   8388608 :  130.2 ns          /   155.2 ns 
  16777216 :  134.2 ns          /   157.0 ns 
  33554432 :  136.2 ns          /   159.8 ns 
  67108864 :  137.3 ns          /   157.3 ns 
</pre>
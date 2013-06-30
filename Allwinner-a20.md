Using cb_a20_ubn_12.04_x-v1.02-dram480.img image on CubieBoard2

echo 1008000 > /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq

<pre>
Processor       : ARMv7 Processor rev 4 (v7l)
processor       : 0
BogoMIPS        : 2000.99

processor       : 1
BogoMIPS        : 2015.48

Features        : swp half thumb fastmult vfp edsp thumbee neon vfpv3 tls vfpv4 idiva idivt 
CPU implementer : 0x41
CPU architecture: 7
CPU variant     : 0x0
CPU part        : 0xc07
CPU revision    : 4

Hardware        : sun7i
Revision        : 0000
Serial          : 00000000000000000000000000000000
</pre>

a10-meminfo-static 
<pre>
dram_clk          = 480
dram_type         = 3
dram_rank_num     = 1
dram_chip_density = 4096
dram_io_width     = 16
dram_bus_width    = 32
dram_cas          = 9
dram_zq           = 0x7f
dram_odt_en       = 0
dram_tpr0         = 0x42d899b7
dram_tpr1         = 0xa090
dram_tpr2         = 0x22a00
dram_tpr3         = 0x0
dram_emr1         = 0x4
dram_emr2         = 0x10
dram_emr3         = 0x0
</pre>

<pre>
tinymembench v0.2.9 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :    824.4 MB/s
 C copy                                               :    864.2 MB/s
 C copy prefetched (32 bytes step)                    :    848.9 MB/s
 C copy prefetched (64 bytes step)                    :    849.0 MB/s (0.4%)
 C 2-pass copy                                        :    734.0 MB/s (0.4%)
 C 2-pass copy prefetched (32 bytes step)             :    760.3 MB/s (0.3%)
 C 2-pass copy prefetched (64 bytes step)             :    760.2 MB/s
 C fill                                               :   2033.0 MB/s (0.4%)
 ---
 standard memcpy                                      :    877.5 MB/s
 standard memset                                      :   2032.4 MB/s (0.4%)
 ---
 NEON read                                            :   1234.4 MB/s
 NEON read prefetched (32 bytes step)                 :   1326.5 MB/s (0.2%)
 NEON read prefetched (64 bytes step)                 :   1405.5 MB/s (0.3%)
 NEON copy                                            :    865.5 MB/s (0.3%)
 NEON copy prefetched (32 bytes step)                 :    897.4 MB/s
 NEON copy prefetched (64 bytes step)                 :    928.8 MB/s
 NEON unrolled copy                                   :    904.4 MB/s
 NEON unrolled copy prefetched (32 bytes step)        :    828.5 MB/s
 NEON unrolled copy prefetched (64 bytes step)        :    862.5 MB/s
 NEON copy backwards                                  :    825.6 MB/s (0.2%)
 NEON copy backwards prefetched (32 bytes step)       :    907.9 MB/s
 NEON copy backwards prefetched (64 bytes step)       :    912.4 MB/s
 NEON 2-pass copy                                     :    756.0 MB/s (0.4%)
 NEON 2-pass copy prefetched (32 bytes step)          :    793.6 MB/s (0.3%)
 NEON 2-pass copy prefetched (64 bytes step)          :    803.7 MB/s
 NEON unrolled 2-pass copy                            :    671.7 MB/s
 NEON unrolled 2-pass copy prefetched (32 bytes step) :    632.3 MB/s (0.3%)
 NEON unrolled 2-pass copy prefetched (64 bytes step) :    672.9 MB/s
 NEON fill                                            :   2032.9 MB/s (0.5%)
 NEON fill backwards                                  :   2033.1 MB/s (0.4%)
 ARM fill (STRD)                                      :   2013.7 MB/s
 ARM fill (STM with 8 registers)                      :   2032.6 MB/s (0.4%)
 ARM fill (STM with 4 registers)                      :   2013.8 MB/s
 ARM copy prefetched (incr pld)                       :    887.8 MB/s
 ARM copy prefetched (wrap pld)                       :    832.6 MB/s (0.3%)
 ARM 2-pass copy prefetched (incr pld)                :    764.1 MB/s (0.4%)
 ARM 2-pass copy prefetched (wrap pld)                :    734.4 MB/s (0.4%)

==========================================================================
== Memory latency test                                                  ==
==                                                                      ==
== Average time is measured for random memory accesses in the buffers   ==
== of different sizes. The larger is the buffer, the more significant   ==
== are relative contributions of TLB, L1/L2 cache misses and SDRAM      ==
== accesses. For extremely large buffer sizes we are expecting to see   ==
== page table walk with total 3 requests to SDRAM for almost every      ==
== memory access (though 64MiB is not large enough to experience this   ==
== effect to its fullest).                                              ==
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

block size : read access time (single random read / dual random read)
         2 :    0.0 ns  /     0.0 ns 
         4 :    0.0 ns  /     0.0 ns 
         8 :    0.0 ns  /     0.0 ns 
        16 :    0.0 ns  /     0.0 ns 
        32 :    0.0 ns  /     0.0 ns 
        64 :    0.0 ns  /     0.0 ns 
       128 :    0.0 ns  /     0.0 ns 
       256 :    0.0 ns  /     0.0 ns 
       512 :    0.0 ns  /     0.0 ns 
      1024 :    0.0 ns  /     0.0 ns 
      2048 :    0.0 ns  /     0.0 ns 
      4096 :    0.0 ns  /     0.0 ns 
      8192 :    0.0 ns  /     0.0 ns 
     16384 :    0.0 ns  /     0.0 ns 
     32768 :    0.0 ns  /     0.0 ns 
     65536 :    6.3 ns  /    10.8 ns 
    131072 :    9.7 ns  /    15.1 ns 
    262144 :   13.4 ns  /    19.4 ns 
    524288 :  105.5 ns  /   165.4 ns 
   1048576 :  156.4 ns  /   216.7 ns 
   2097152 :  189.8 ns  /   241.2 ns 
   4194304 :  206.7 ns  /   251.3 ns 
   8388608 :  217.8 ns  /   258.9 ns 
  16777216 :  229.3 ns  /   273.2 ns 
  33554432 :  247.3 ns  /   304.6 ns 
  67108864 :  280.2 ns  /   369.9 ns 
</pre>

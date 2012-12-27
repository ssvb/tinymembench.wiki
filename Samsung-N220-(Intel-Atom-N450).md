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
tinymembench v0.2 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :   1186.6 MB/s
 C copy                                               :   1183.7 MB/s
 C copy prefetched (32 bytes step)                    :   1015.0 MB/s
 C copy prefetched (64 bytes step)                    :   1014.8 MB/s
 C 2-pass copy                                        :   1203.6 MB/s
 C 2-pass copy prefetched (32 bytes step)             :    898.5 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    898.4 MB/s
 C fill                                               :   1520.9 MB/s (0.2%)
 ---
 standard memcpy                                      :   1670.0 MB/s (0.3%)
 standard memset                                      :   3028.3 MB/s
 ---
 SSE2 copy                                            :   1182.6 MB/s
 SSE2 nontemporal copy                                :   1601.7 MB/s
 SSE2 copy prefetched (32 bytes step)                 :   1066.6 MB/s
 SSE2 copy prefetched (64 bytes step)                 :   1067.9 MB/s
 SSE2 nontemporal copy prefetched (32 bytes step)     :   1470.3 MB/s (0.2%)
 SSE2 nontemporal copy prefetched (64 bytes step)     :   1453.5 MB/s
 SSE2 2-pass copy                                     :   1202.3 MB/s
 SSE2 2-pass copy prefetched (32 bytes step)          :    977.0 MB/s
 SSE2 2-pass copy prefetched (64 bytes step)          :    980.2 MB/s
 SSE2 2-pass nontemporal copy                         :    791.8 MB/s
 SSE2 fill                                            :   1522.4 MB/s
 SSE2 nontemporal fill                                :   3030.6 MB/s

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
== Note 1: Dual random read means that we are simultaneously performing ==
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
     32768 :    1.8 ns  /     3.7 ns 
     65536 :    4.5 ns  /     9.1 ns 
    131072 :    8.0 ns  /    16.1 ns 
    262144 :    9.8 ns  /    19.6 ns 
    524288 :   19.3 ns  /    38.8 ns 
   1048576 :   72.5 ns  /   145.7 ns 
   2097152 :  100.5 ns  /   201.1 ns 
   4194304 :  115.5 ns  /   231.0 ns 
   8388608 :  123.9 ns  /   248.6 ns 
  16777216 :  131.2 ns  /   263.5 ns 
  33554432 :  141.3 ns  /   283.6 ns 
  67108864 :  169.0 ns  /   338.6 ns 
</pre>
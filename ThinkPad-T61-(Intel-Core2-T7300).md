<pre>
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 15
model name      : Intel(R) Core(TM)2 Duo CPU     T7300  @ 2.00GHz
stepping        : 11
microcode       : 0xba
cpu MHz         : 2000.000
cache size      : 4096 KB
physical id     : 0
siblings        : 2
core id         : 0
cpu cores       : 2
apicid          : 0
initial apicid  : 0
fpu             : yes
fpu_exception   : yes
cpuid level     : 10
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx lm constant_tsc arch_perfmon pebs bts rep_good nopl aperfmperf pni dtes64 monitor ds_cpl vmx est tm2 ssse3 cx16 xtpr pdcm lahf_lm ida dts tpr_shadow vnmi flexpriority
bogomips        : 3990.01
clflush size    : 64
cache_alignment : 64
address sizes   : 36 bits physical, 48 bits virtual
power management:

processor       : 1
vendor_id       : GenuineIntel
cpu family      : 6
model           : 15
model name      : Intel(R) Core(TM)2 Duo CPU     T7300  @ 2.00GHz
stepping        : 11
microcode       : 0xba
cpu MHz         : 2000.000
cache size      : 4096 KB
physical id     : 0
siblings        : 2
core id         : 1
cpu cores       : 2
apicid          : 1
initial apicid  : 1
fpu             : yes
fpu_exception   : yes
cpuid level     : 10
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx lm constant_tsc arch_perfmon pebs bts rep_good nopl aperfmperf pni dtes64 monitor ds_cpl vmx est tm2 ssse3 cx16 xtpr pdcm lahf_lm ida dts tpr_shadow vnmi flexpriority
bogomips        : 3990.01
clflush size    : 64
cache_alignment : 64
address sizes   : 36 bits physical, 48 bits virtual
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

 C copy backwards                                     :   1347.9 MB/s
 C copy                                               :   1348.3 MB/s
 C copy prefetched (32 bytes step)                    :   1359.6 MB/s
 C copy prefetched (64 bytes step)                    :   1359.7 MB/s
 C 2-pass copy                                        :   1260.3 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   1284.3 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   1283.7 MB/s
 C fill                                               :   1495.4 MB/s
 ---
 standard memcpy                                      :   1952.4 MB/s
 standard memset                                      :   3645.7 MB/s
 ---
 SSE2 copy                                            :   1366.1 MB/s
 SSE2 nontemporal copy                                :   1957.0 MB/s
 SSE2 copy prefetched (32 bytes step)                 :   1365.9 MB/s
 SSE2 copy prefetched (64 bytes step)                 :   1365.6 MB/s
 SSE2 nontemporal copy prefetched (32 bytes step)     :   1962.4 MB/s
 SSE2 nontemporal copy prefetched (64 bytes step)     :   1958.3 MB/s
 SSE2 2-pass copy                                     :   1295.9 MB/s
 SSE2 2-pass copy prefetched (32 bytes step)          :   1311.7 MB/s
 SSE2 2-pass copy prefetched (64 bytes step)          :   1311.7 MB/s
 SSE2 2-pass nontemporal copy                         :    969.4 MB/s
 SSE2 fill                                            :   1495.6 MB/s
 SSE2 nontemporal fill                                :   3645.8 MB/s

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
     32768 :    0.0 ns  /     0.0 ns 
     65536 :    2.8 ns  /     4.3 ns 
    131072 :    4.6 ns  /     6.3 ns 
    262144 :    5.3 ns  /     6.7 ns 
    524288 :    5.4 ns  /     6.6 ns 
   1048576 :    5.5 ns  /     6.5 ns 
   2097152 :    5.5 ns  /     6.5 ns 
   4194304 :    8.1 ns  /    11.4 ns 
   8388608 :   58.2 ns  /    88.4 ns 
  16777216 :   84.8 ns  /   113.3 ns 
  33554432 :   98.1 ns  /   122.4 ns 
  67108864 :  104.9 ns  /   126.6 ns 
</pre>
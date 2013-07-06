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
tinymembench v0.3 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :   1165.2 MB/s
 C copy                                               :   1165.5 MB/s
 C copy prefetched (32 bytes step)                    :    997.7 MB/s
 C copy prefetched (64 bytes step)                    :    997.5 MB/s
 C 2-pass copy                                        :   1190.1 MB/s
 C 2-pass copy prefetched (32 bytes step)             :    879.0 MB/s
 C 2-pass copy prefetched (64 bytes step)             :    879.0 MB/s
 C fill                                               :   1522.5 MB/s
 ---
 standard memcpy                                      :   1651.0 MB/s (0.2%)
 standard memset                                      :   3029.3 MB/s
 ---
 SSE2 copy                                            :   1164.6 MB/s
 SSE2 nontemporal copy                                :   1566.1 MB/s
 SSE2 copy prefetched (32 bytes step)                 :   1068.3 MB/s
 SSE2 copy prefetched (64 bytes step)                 :   1068.8 MB/s
 SSE2 nontemporal copy prefetched (32 bytes step)     :   1456.5 MB/s (0.2%)
 SSE2 nontemporal copy prefetched (64 bytes step)     :   1454.4 MB/s (0.4%)
 SSE2 2-pass copy                                     :   1184.9 MB/s
 SSE2 2-pass copy prefetched (32 bytes step)          :    982.7 MB/s
 SSE2 2-pass copy prefetched (64 bytes step)          :    984.7 MB/s
 SSE2 2-pass nontemporal copy                         :    805.9 MB/s (0.2%)
 SSE2 fill                                            :   1523.4 MB/s
 SSE2 nontemporal fill                                :   3029.2 MB/s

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
     32768 :    1.8 ns          /     3.7 ns 
     65536 :    4.5 ns          /     9.1 ns 
    131072 :    8.0 ns          /    16.0 ns 
    262144 :    9.8 ns          /    19.5 ns 
    524288 :   17.1 ns          /    34.2 ns 
   1048576 :   73.5 ns          /   146.6 ns 
   2097152 :  102.3 ns          /   202.3 ns 
   4194304 :  117.9 ns          /   232.4 ns 
   8388608 :  126.5 ns          /   249.6 ns 
  16777216 :  132.1 ns          /   261.0 ns 
  33554432 :  142.4 ns          /   281.7 ns 
  67108864 :  170.3 ns          /   338.0 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    1.8 ns          /     3.7 ns 
     65536 :    4.5 ns          /     9.1 ns 
    131072 :    8.0 ns          /    16.0 ns 
    262144 :    9.8 ns          /    19.5 ns 
    524288 :   11.7 ns          /    23.3 ns 
   1048576 :   65.3 ns          /   131.3 ns 
   2097152 :   91.7 ns          /   183.3 ns 
   4194304 :  104.8 ns          /   208.2 ns 
   8388608 :  111.3 ns          /   220.6 ns 
  16777216 :  114.5 ns          /   226.7 ns 
  33554432 :  125.7 ns          /   251.9 ns 
  67108864 :  131.2 ns          /   264.8 ns 
</pre>
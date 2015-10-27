<pre>
processor	: 0
Features	: fp asimd evtstrm
CPU implementer	: 0x50
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0x000
CPU revision	: 0

processor	: 1
Features	: fp asimd evtstrm
CPU implementer	: 0x50
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0x000
CPU revision	: 0

processor	: 2
Features	: fp asimd evtstrm
CPU implementer	: 0x50
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0x000
CPU revision	: 0

processor	: 3
Features	: fp asimd evtstrm
CPU implementer	: 0x50
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0x000
CPU revision	: 0

processor	: 4
Features	: fp asimd evtstrm
CPU implementer	: 0x50
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0x000
CPU revision	: 0

processor	: 5
Features	: fp asimd evtstrm
CPU implementer	: 0x50
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0x000
CPU revision	: 0

processor	: 6
Features	: fp asimd evtstrm
CPU implementer	: 0x50
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0x000
CPU revision	: 0

processor	: 7
Features	: fp asimd evtstrm
CPU implementer	: 0x50
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0x000
CPU revision	: 0
</pre>

<pre>
tinymembench v0.3.9 (simple benchmark for memory throughput and latency)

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

 C copy backwards                                     :   1341.1 MB/s
 C copy                                               :   5029.3 MB/s
 C copy prefetched (32 bytes step)                    :   4642.2 MB/s
 C copy prefetched (64 bytes step)                    :   4642.5 MB/s
 C 2-pass copy                                        :   3955.3 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   3702.4 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   3692.1 MB/s
 C fill                                               :  17833.9 MB/s
 ---
 standard memcpy                                      :   5092.7 MB/s
 standard memset                                      :  17822.1 MB/s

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
     65536 :    1.7 ns          /     2.4 ns 
    131072 :    3.8 ns          /     5.2 ns 
    262144 :    5.6 ns          /     7.6 ns 
    524288 :   21.8 ns          /    31.0 ns 
   1048576 :   30.0 ns          /    37.5 ns 
   2097152 :   34.3 ns          /    39.3 ns 
   4194304 :   36.8 ns          /    40.0 ns 
   8388608 :   49.6 ns          /    59.6 ns 
  16777216 :   91.7 ns          /   127.3 ns 
  33554432 :  117.5 ns          /   154.8 ns 
  67108864 :  137.3 ns          /   178.5 ns 

block size : single random read / dual random read, [MADV_HUGEPAGE]
      1024 :    0.0 ns          /     0.0 ns 
      2048 :    0.0 ns          /     0.0 ns 
      4096 :    0.0 ns          /     0.0 ns 
      8192 :    0.0 ns          /     0.0 ns 
     16384 :    0.0 ns          /     0.0 ns 
     32768 :    0.0 ns          /     0.0 ns 
     65536 :    1.7 ns          /     2.4 ns 
    131072 :    2.5 ns          /     3.1 ns 
    262144 :    3.1 ns          /     3.5 ns 
    524288 :   18.6 ns          /    26.8 ns 
   1048576 :   26.5 ns          /    33.2 ns 
   2097152 :   30.5 ns          /    35.0 ns 
   4194304 :   32.3 ns          /    35.6 ns 
   8388608 :   37.8 ns          /    37.3 ns 
  16777216 :   74.4 ns          /   100.7 ns 
  33554432 :   96.4 ns          /   121.8 ns 
  67108864 :  108.0 ns          /   129.6 ns 
</pre>
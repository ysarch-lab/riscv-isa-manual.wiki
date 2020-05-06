**Semantics:** The current PTE, one page above, and one page below are all contiguous and aligned within a larger page.

**Type:** Authoritative information
**Target Application:** Intermediate contiguous areas, larger than few base pages, smaller than the next architecturally exposed page size.

**Example Implementation:** TLB supporting multiple page size without them being exposed on the arch level.

**Benefits:** Intermediate levels of contiguity, HW gets direct information about contiguous areas and can decide how much to exploit. Simpler to implement than transparent coalescing. Eliminates inter-PTE comparisons required for coalescing, saving roughly 270 bitwise comparisons (≈ 20% less comparisons in total including cache tag matches than base case). 

**Problems:** Requires potentially multiple memory accesses for contiguity beyond 8 (assuming 8 PTEs per cache line)

**References:** [0]

[0] J. Y. Hur, “Representing Contiguity in Page Table for Memory Management Units,” 2017 IEEE 11th International Symposium on Embedded Multicore/Many-core Systems-on-Chip (MCSoC). 2017, doi: 10.1109/mcsoc.2017.12.
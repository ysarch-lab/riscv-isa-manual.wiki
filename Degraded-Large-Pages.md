### RISC-V support for degraded large pages

**Semantics:** Degraded large page bit provides a hint that the sequence of pages in a large page mostly satisfies the contiguity and alignment requirements of a large page. This can be applied to any combination of Large/Small page sizes (2M/4K, 64K/4K, 2M/64K).

**Target application:**
* Sparse structures reusing 4KB zero page
* Memory deduplication for VMs and containers
* Statistical sampling
* Reservation approach to large pages

**Example implementation:** Use a large page TLB entry with a bit mask (of arbitrary granularity) valid translations. (If A bit needs to be strict, we need a bitmap for A bits too; otherwise, the A bit bitmask can be elided.)

**Benefits:** TLB reach, potential for prefetching, and speculation. \
**Problems:** Strict a/d bit semantics require every subpage a/d bit to be tracked separately.

The example of 2M/4K benefits was presented to RISC-V virtual memory group on 3/18/2020  \[[slides](https://lists.riscv.org/g/tech-virt-mem/files/Presentations/20200319%20RISC-V%20Degraded%20Large%20Page.pdf) -- needs risc-v ML login\]
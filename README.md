# Drag0n

I work on Android game security, reverse engineering, and binary analysis. I also contribute to the Linux kernel and explore how AI can help reviewers catch regressions in security patches.

## Linux kernel security

I reported [CVE-2026-99683](https://www.cve.org/CVERecord?id=CVE-2026-99683) and contributed the fix for VDUSE, a Linux framework for implementing virtual devices in user space. After a device was rebound, the kernel could mistake a user virtual address for a physical address and grant access to an unintended physical page.

Three of my patches landed in the mainline kernel.

| Patch | What changed |
| --- | --- |
| [Security fix](https://github.com/torvalds/linux/commit/bb2e6f166547838fd7c320b01c90918b736f76e2) | Check the origin of a mapping before treating its address as physical. |
| [Cross-domain references](https://github.com/torvalds/linux/commit/cf7ce6432cb0c48d3c86c3bf017ce4757674a38f) | Reject imports of VDUSE domain files so two domains cannot keep each other alive. |
| [`mmap()` regression](https://github.com/torvalds/linux/commit/f3e12529c8f662d5b29e82615b66fc86ed73997d) | Restore legitimate mappings while retaining the security checks. |

I used QEMU to check both sides of the fix. Imports from the same or another VDUSE domain were rejected, while ordinary `memfd` mappings still shared data correctly.

[Linux kernel CVE announcement and stable releases](https://lists.openwall.net/linux-cve-announce/2026/11/20/117) · [Patch review and QEMU results](https://lore.kernel.org/r/8c051ac47f91aa3c6583ab306b9b48f39c4a75d2.1796141756.git.longpareto@gmail.com)

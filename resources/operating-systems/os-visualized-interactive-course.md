# OS Visualized — Interactive Operating Systems Course

- **URL:** https://os-visualized.vercel.app/#/address-spaces/1
- **Type:** Interactive visual course
- **Category:** Operating systems, computer architecture, systems security
- **Level:** Beginner to intermediate
- **Format:** Browser-based lessons and visualizations
- **Source:** OS Visualized

## Overview

A visual course covering 55 lessons across ten areas: OS foundations, processes and threads, CPU scheduling, concurrency, memory management, I/O and storage, file systems, protection and security, virtualization, and end-to-end system behaviour.

The supplied link opens the address-space lesson. The memory chapter also covers paging, TLBs, page tables, page faults, page replacement, thrashing, copy-on-write and memory-mapped files.

## Why keep it

Operating-system internals underpin exploit development, malware analysis, digital forensics, virtualization security and systems programming. The visual format is useful for building a mental model before moving to Linux/Windows internals and debugging.

## Suggested learning path

1. Foundations: user mode vs kernel mode, interrupts and system calls.
2. Processes and threads: process state, context switching and IPC.
3. Concurrency: race conditions, locks, semaphores and deadlocks.
4. Memory: address spaces, paging, page tables, TLB and page faults.
5. File systems and I/O: inodes, storage, drivers and crash consistency.
6. Protection and security: access control, attacks and defenses.
7. Virtualization: hypervisors, VMs and containers.

## Practical exercises

- Draw the lifecycle of a Linux process from shell command to exit.
- Explain the difference between a virtual address, physical address, page and frame.
- Work through an address translation example and identify the page number and offset.
- Compare a process and a thread; explain which resources they share.
- Use Linux commands such as `ps`, `top`, `free`, `vmstat`, `pmap`, `strace` and `lsof` to observe related concepts on your own machine.
- Write a short note explaining how ASLR, page permissions and process isolation contribute to security.

## Prerequisites

Basic computer architecture and comfort using a terminal are helpful, but the course begins with fundamentals.

## Learning notes

Use the visual lessons as a companion, not as a replacement for an operating-systems textbook or hands-on Linux/Windows experiments. Record difficult concepts and validate them with commands or small programs.

## Related topics

Virtual memory, kernel/user boundary, process isolation, concurrency bugs, memory corruption, virtualization and endpoint security.

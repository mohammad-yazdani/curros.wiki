Abstract
--------

The paper presents *CurrOS*, a simple x86-64 kernel. CurrOS provides
basic OS functions such as interrupt handling, memory management,
processes and threads, and userspace. We tested CurrOS on QEMU.

Introduction
============

For simplicity, CurrOS is multiboot-compliant and uses GRUB as the
bootloader. External interrupts are handled using Intel's Advanced
Programmable Interrupt Controller (APIC). CurrOS also configures the
APIC timer to generate timer interrupts at a fixed rate. The memory
management consists of a physical frame allocator (PMM) and a virtual
memory manager (VMM). CurrOS also implements a simple Round-Robbin
scheduler and supplies process and thread management APIs. Userspace
programs communicate with the kernel using traditional system calls.
Lastly, we tested our system on QEMU with several user programs.\
In the next section, we describe the virtual address space layout.
Section 3 introduces the bootstrapping procedure. Section 4 provides an
overview of interrupt handling. Memory management is discussed in
Section 5. Section 6 presents process and thread management. Section 7
discusses userspace. Finally, we summarize our work in Section 8.

Virtual address space layout
============================

The 64-bit virtual address space layout is presented in Figure 1.\
Conceptually, the virtual address space is divided into kernel space and
user space. The former is where all kernel components live in. The
latter is used by user programs. The kernel space is divided into three
regions - *pmap*, *dynamic* and *kernel image*. *pmap* region is where
the kernel maps all physical memories to simplify reading and writing.
*dynamic* region contains the kernel heap. *kernel image* region is
where the kernel image is mapped. The layout of userspace depends on the
executable of each user program.\
![image](mem_layout.png)

Figure 1: Virtual address space layout

Bootstrapping
=============

CurrOS uses GRUB as the bootloader and contains a multiboot header at
the beginning of the image. The multiboot header \[GNU02\] defines how
GRUB loads the kernel and the boot-time information GRUB needs to
supply.\
After GRUB loads the kernel image, the CPU executes in 32-bit protected
mode with first 4GB physical memory identity mapped \[GNU01\]. Since the
kernel image expects 64-bit environment, a small glue code is introduced
before entering the kernel. The glue code properly initializes long mode
and correct page tables \[INTEL01\], then hands the control over to the
kernel. The kernel then initializes its components using the information
provided by GRUB.\
Note that GRUB loads the user programs used for testing as binary ELF64
blobs at boot time. They are then parsed and properly loaded into
userspace by the kernel.

Interrupt
=========

CurrOS configures the APIC to handle external interrupts and programs
the APIC timer to generate fixed-rate timer interrupts.\
Assembly stubs are first called upon interrupt firing. They are
responsible for saving context information and calling the interrupt
dispatcher. The interrupt dispatcher maintains a table of kernel
interrupt handlers and invokes the corresponding handler when an
interrupt happens. After kernel processing, the control is handed back
to assembly stubs, which restores the context and returns.\
The APIC timer is configured to run in periodic mode. The initial tick
is set to a fixed value. To get accurate timer interrupts, one could
count the number of ticks set within the desired time using the
programmable interval timer (PIT) and set the initial tick.

Memory Management
=================

CurrOS memory management consists of two units, a physical frame
allocator and the Virtual Memory Management unit. The physical frame
allocator manages free/allocated extents of memory with a simple
linked-list. The VMM subsystem divides memory into four ***Allocation
Regions*** based on allocation size. Each region allocates memory in
frame aligned ***Memory Buckets*** to limit external fragmentation and
reduce allocation complexity.

Physical Frame Allocator
------------------------

Upon entry to the kernel, CurrOS uses BIOS memory information \[GNU02\]
passed from the bootloader to discover regions of available memory. The
physical frame allocator then uses this memory to allocate its data
structures. A linked-list representing this memory is created to keep
track of physical frame allocations. Allocation via a simple linked-list
is illustrated in *figure 2.1*. The list in *figure 2.1* shows the first
six pages of memory after allocations of size three, one, and two and
freeing the size one allocation. All allocations and deallocations are
done atomically, protected with spinlocks.\
\
![image](PMM_FIG_0.jpg) Figure 2.1: Allocation of blocks of size 3, 1,
and 2, followed by freeing block 1.

Virtual Memory Management
-------------------------

Every kernel and its user-level processes allocate variable sizes of
memory. The physical frame allocator described in *section 2.1* can only
allocate multiples of a page frame (4Kb in CurrOS). If a user or kernel
process requests an allocation of 24 bytes (an integer array of size 3),
the frame allocator will return a full page (4096 bytes) of memory,
wasting 4072 bytes of memory. This requirement leads to virtual memory
management (VMM) unit of CurrOS. VMM enables kernel space and user space
to allocate variable sizes of memory while controlling external
fragmentation atomically. VMM uses a spinlock to ensure atomic
allocation of memory, and it provides memory allocation/deallocation
with the interface shown in *figure 2.2*.\

        void * kalloc(usize size)
        void kfree(void * ptr)

Figure 2.2: *kalloc* takes a parameter *size* of type *usize* with is a
64-bit unsigned integer. It will return a void pointer to allocated
memory if it succeeds or *NULL* if it fails.\
*kfree* takes a pointer to the memory region to free. *kfree* is silent,
it does not fail with double free or null-free.\
\
VMM achieves this breaking down memory to different allocation regions
(section 2.2.1) and bucket allocation (section 2.2.2). These strategies
try to limit external fragmentation in specific regions of memory and
reduce the computation complexity of finding free memory.

### Allocation Regions

The idea of dividing memory into different regions based on the size of
the allocation is a common trend in resource management. One of the
famous cases being the *Buddy Allocator* which uses regions of size
$2^n$ to allocate and reduce fragmentation \[Knowlton65\]. The virtual
memory allocator in CurrOS divides memory into four equal regions.
Starting at the first memory address, Region 1 is used to allocate
memory of size smaller than or equal to Sixty-four bytes. Region 2 for
$\leq 512$ bytes, Region 3 for $\leq 4096$ bytes or as large as one
physical frame, and finally Region 4 is used to allocate memory larger
than a physical frame.\
Using the allocation regions, a memory of size 400 bytes will not reside
near a block of size 12 bytes. This approach reduces external
fragmentation across four regions since its allocations threshold binds
the amount of fragmentation in every region.

### Memory Buckets

The first three regions of memory, R1, R2, and R3 each use two buckets
of page frames to provide memory. Each bucket consists of 32 pages of
memory. One of the buckets is the *active* bucket, and the other is the
*reserve* bucket. The active bucket is used to provide memory, and the
reserve bucket is immediately swapped with the active bucket when the
active bucket fails to allocate memory. Memory buckets or *Magazines*
are an integral part of the *Sun Microsystem's Slab Allocator*
\[Bonwick94\]. They are also used in *FreeBSD's Zone Allocator*
\[FreeBSD01\].\
\
To find out if an active bucket can supply a certain amount of memory, a
variable *largestFree* is associated with each active bucket. This value
represents the most extensive free chunk of memory within a page in this
bucket. *largestFree* is updated on every allocation from the active
bucket. An active bucket fails to supply memory if the requested memory
is bigger than its *largestFree*. In this scenario, the active bucket
spaws with the reserve bucket, and tries the allocation again. After the
allocation, the reserve bucket (old active bucket) fills its entries
with 32 free pages of memory. If the active bucket does not fail, then
the memory is allocated from the bucket entry with the smallest free
memory that can fit the request. If that entry was the *largestFree*,
then the variable is updated.\
\
Memory Buckets allow the allocator to find memory without a full scan of
a region or the entire memory. It also allows for managing fragmentation
in a small subset of a region at a given time. *Figure 2.3* shows the
virtual memory layout of CurrOS with a magnified active bucket from
region 1. Notice that in this bucket the *largestFree* is a full 4096
bytes or a free page.\
\
![image](VMM_FIG_1.jpg) Figure 2.3: Four memory regions with an active
bucket from Region 1. Note that each region beside Region 4 has buckets
allocated and the *largestFree* is a full page in the illustrated
bucket.\
\
For allocations of size bigger than 4096 (a full page), VMM tries a
\"best fit\" allocation of contiguous frames from Region 4. If the size
of the allocation is not a multiple of a page frame, then the last page
would have internal fragmentation. The VMM then measures this internal
fragmentation or \"leftover\" memory to share this page with one of the
other three regions. If this leftover memory is less than the threshold
of Region X, then the active bucket of Region X swaps this page with its
most allocated entry if it has less free memory than the left over.
Otherwise, another memory regions with thresholds bigger than left over
are tried.

Processes and threads
=====================

In the following subsections, we discuss process and thread management
in CurrOS.

Processes
---------

In CurrOS, processes are simply fodders for address spaces. Processes
are described by structure pcb, which maintains information about the
page table pointer and threads belonging to the process. Processes are
always created with an executable file. During creation, all kernel
virtual memory mappings are copied to the new page table, then the
corresponding segments of the executable file are mapped properly.
Finally, a thread is created in the process to execute the executable.
Note that a null process is introduced to execute while the CPU is idle.

Threads
-------

Threads serve as smallest units of execution in CurrOS. The threading
library provides functions to create, block, resume, and yield threads.\
Threads are described by structure tcb. The most important fields are
processed state and kernel stack pointer. The process field contains a
pointer to the belonging process. Threading APIs that alter the
execution state of threads simply change the state field. The scheduler
then handles the change upon next invocation. Each thread also maintains
its private kernel stack and kernel stack pointer, which constitute the
context information. Yielding results in an inter-processor interrupt
(IPI) to the current processor to trigger a timer interrupt, effectively
running the scheduler.

Scheduling
----------

The scheduler is invoked in the timer interrupt handler. CurrOS uses a
simple 3-state threading model. Threads can be *ready*, *blocked* or
*zombie*. *ready* and *blocked* states are self-explanatory. *zombie*
state is used for preserving thread information such as the exit code
after termination.\
The scheduler goes through the list and finds a *ready* thread. Then it
sets *current thread* variable to point to the selected thread then
returns.

Context switching
-----------------

After the scheduler has updated *current thread* variable, the context
switch takes place in the interrupt handler's assembly stub. It saves
the current stack pointer to the old thread's tcb, switches address
space and loads the new stack pointer from the *current thread*'s tcb.
It then returns from interrupt as normal.

Userspace
=========

The userspace is fairly simple. Currently, the kernel only provides a
print system call that outputs strings supplied by user applications to
screen. More system calls such as threading APIs can be easily added in
the same manner.\
The system call is implemented as an old-school software interrupt. In
the system call interrupt handler, the kernel calls the corresponding
kernel routine with the supplied user parameter and returns. For
security reasons, copying the user parameter into kernel space is
preferred.

Conclusion
==========

CurrOS tries to build a simple yet functional prototype of a
micro-kernel, with support for interrupt handling, memory management,
processes and threads, and userspace. Since the project is at early
stages sometimes, we trade simplicity for optimization. Going forward,
advanced algorithms and data structures can be used such as slab
allocator, JEmalloc, BVT scheduling, scheduler activation, etc.
Furthermore, IPCs and filesystems can be added to CurrOS to enhance
practicality. It can also inspire radical design ideas in how resources
such as CPU and memory can be managed through an operating system.\
\
Code available at: https://github.com/mohammad-yazdani/curros

10 **\[INTEL01\]** Intel Corporation *Intel® 64 and IA-32 Architectures
Developer's Manual*. https://www.intel.com, 2018.\
**\[GNU01\]** Free Software Foundation, Inc. *GNU GRUB Manual 2.02*.
https://www.gnu.org, 2017.\
**\[Knowlton65\]** Kenneth C. Knowlton *A Fast Storage Allocator*.
Communications of the ACM, Volume 8, Number 10, October, 1965.\
**\[Bonwick94\]** Jeff Bonwick, Jonathan Adams. *Magazines and Vmem:
Extending the Slab Allocator to Many CPUs and Arbitray Resources*. June
25-30, 2001 Usenix Conference, pp. 15-34. Available at
http://www.usenix.org\
**\[FreeBSD01\]** McKusick, Neville-Neil, Watson. *The Design and
Implementation of the FreeBSD Operationg System*. Chapter 6, p. 239-241.
Pearson Education Inc., 2015.\
**\[GNU02\]** Free Software Foundation, Inc. *Multiboot2 Specification
version 2.0*. https://www.gnu.org, 2016.\
